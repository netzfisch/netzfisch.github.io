---
layout:    post
category:  ruby
tags:      rails redcarpet markdown security
title:     Redcarpet ignores filter_html in the wrong argument - 13 years of stored XSS
---
An audit of one of my Rails apps flagged the Markdown helper as **stored
XSS**. The code argued against it: the helper has said **`filter_html: true`**
since April 2013, **Brakeman** reported 0 warnings and the specs were green.
Then I fed it a comment with a `<script>` tag and got the tag back untouched.
The options sat in the second argument of **`Redcarpet::Markdown.new`**,
which takes parser extensions only and drops everything else without a word.

### The symptom

Nothing was broken. The helper looked like every Redcarpet snippet from that
time:

{% highlight ruby %}
def markdown_parser(text)
  options = {
    filter_html: true,
    safe_links_only: true,
    autolink: true,
    hard_wrap: true
  }
  markdown = Redcarpet::Markdown.new(Redcarpet::Render::HTML, options)
  mention_link(markdown.render(text)).html_safe unless text.nil?
end
{% endhighlight %}

Three specs covered it: bold, a link, an autolinked URL. All green. The
scanner agreed:

    $ bundle exec brakeman -q | grep 'Security Warnings'
    Security Warnings: 0

### The evidence

I wrote the specs the helper never had, with real payloads, and ran them
against the code above:

    $ bundle exec rspec spec/helpers/application_helper_spec.rb -e markdown_parser
    expected "<p>Hi <script>alert(2)</script></p>\n" not to include "<script"
    expected "<p>Hi <img src=x onerror=alert(1)></p>\n" not to include "onerror"
    expected "<p><a href=\"javascript:alert(3)\">click</a></p>\n" not to include "href=\"javascript:"
    expected "<p>first line\nsecond line</p>\n" to include "<br>"
    9 examples, 4 failures

Three payloads went through **unescaped**. The fourth failure was the hint:
`hard_wrap` had no effect either. Of four options exactly one worked.

### The culprit

`Redcarpet::Markdown.new(renderer, extensions)` takes **parser extensions** as
its second argument: `autolink`, `tables`, `fenced_code_blocks`. The other
three, `filter_html`, `safe_links_only` and `hard_wrap`, are **render
options**. They belong to `Redcarpet::Render::HTML.new`. Hand `Markdown.new`
the class and the renderer runs with its defaults.

Redcarpet 3.6.0 does not complain about a key it does not know:

{% highlight ruby %}
Redcarpet::Markdown.new(Redcarpet::Render::HTML, bogus_option: true)
# no error
{% endhighlight %}

So `autolink` worked, its spec was green, and the rest of the hash was
decoration. **`.html_safe`** then switched off the escaping Rails would have
done. Every member of a group could store a script in a comment, and the app
served it to all the others.

### The fix

Put the render options on a renderer instance and the extensions on the
parser. Pass the result through **`sanitize`**:

{% highlight ruby %}
def markdown_parser(text)
  return if text.nil?

  renderer = Redcarpet::Render::HTML.new(filter_html: true, hard_wrap: true,
                                         safe_links_only: true)
  markdown = Redcarpet::Markdown.new(renderer, autolink: true)
  sanitize(mention_link(markdown.render(text)))
end
{% endhighlight %}

The same input, before and after:

{% highlight ruby %}
text = "Hi <img src=x onerror=alert(1)> and <script>alert(2)</script> " \
       "and [click](javascript:alert(3))"

# before
# <p>Hi <img src=x onerror=alert(1)> and <script>alert(2)</script>
#   and <a href="javascript:alert(3)">click</a></p>

# after, Redcarpet alone
# <p>Hi  and alert(2) and [click](javascript:alert(3))</p>
{% endhighlight %}

`sanitize` is the allowlist scrubber of Rails and returns a safe string, so
`.html_safe` is gone. One side effect: `hard_wrap` works for the first time
since 2013, and a single line break in a comment now renders as `<br>`.

### Check

Find the pattern in your own app. A class name as first argument next to a
render option is the bug:

    $ grep -rn 'Redcarpet::Markdown.new' app lib
    app/helpers/application_helper.rb:28:    markdown = Redcarpet::Markdown.new(renderer, autolink: true)

Then pin it with a spec that carries a payload:

{% highlight ruby %}
it 'removes script tags' do
  html = helper.markdown_parser('Hi <script>alert(2)</script>')

  expect(html).not_to include('<script')
end
{% endhighlight %}

    $ bundle exec rspec spec/helpers/application_helper_spec.rb -e markdown_parser
    9 examples, 0 failures

Rows stored before the fix still hold their payloads. `sanitize` defuses them
at render time; search the tables anyway.

### What did *not* work

* **Brakeman** - 0 warnings before the fix and 0 after. It flagged neither
  the `.html_safe` nor the misplaced options.
* The **existing specs** - bold, link, autolink. They tested what Markdown
  produces and never what it has to refuse.
* Waiting for an **error** - Redcarpet accepts `bogus_option: true` in the
  extensions hash as silently as `filter_html: true`.
* **`filter_html` as the only defence** - it removes the tags and keeps
  their content, see `alert(2)` above. My helper also adds mention links
  after rendering, so the scrubber has to run over the final string.

The Redcarpet [README][1] lists the two option sets in separate sections.
Rails documents the scrubber under [SanitizeHelper][2], and [Brakeman][3]
stays in my pipeline as a floor.

[1]: https://github.com/vmg/redcarpet
[2]: https://api.rubyonrails.org/classes/ActionView/Helpers/SanitizeHelper.html
[3]: https://brakemanscanner.org/
