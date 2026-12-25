# markdown

Markdown for [Faun](https://github.com/faun-lang/faun): parse
[CommonMark](https://spec.commonmark.org/0.31.2/) with GitHub's tables,
strikethrough and task lists into a tree, and write the tree as HTML.

```ruby
import markdown {Markdown}

expect Markdown.of_str("Hi, *Ada*").to_html() == "<p>Hi, <em>Ada</em></p>\n"
```

`to_html` is safe for text from anyone. It shows raw HTML as text and drops
the URL of a link that could run a script:

```ruby
expect Markdown.of_str("<script>").to_html() == "<p>&lt;script&gt;</p>\n"
expect Markdown.of_str("[Hi](javascript:alert)").to_html() == "<p><a href=\"\">Hi</a></p>\n"
```

A document is plain data. Change it, or read what you need from it:

```ruby
import markdown {Markdown, Block.*, Inline.*}

absolute : Inline -> Inline
absolute(Link({url, title, content})) -> Link({url: "https://example.org${url}", title, content})
absolute(inline) -> inline

expect Markdown.of_str("[Pets](/pets)").map_inlines(absolute) ==
  Markdown.of_str("[Pets](https://example.org/pets)")

titles : Markdown -> List(Str)
titles(document) -> document.fold_blocks([], |found, block| block is (
  Heading(_, content) then found.append(Inline.to_text(content))
  _ then found
))

expect titles(Markdown.of_str("# Pets\n\n## *My* cats")) == ["Pets", "My cats"]
```

The [documentation](https://faun-lang.github.io/markdown/) lists the API, with
examples. [`examples/to_html.fn`](examples/to_html.fn) is a whole program, and
[`examples/table_of_contents.fn`](examples/table_of_contents.fn) links to a
document's headings.

## Decisions

Any text is valid Markdown, so `of_str` always returns a document.

`to_html` is the safe version, because most Markdown on a website was written by
someone else. `dangerously_to_html` keeps raw HTML and every URL. To add your
own HTML to text you don't trust, call `sanitize` first, then add your HTML,
then call `dangerously_to_html`.

There are no options. The three additions from GitHub don't change any of the
examples in the specification, so they are always on. GitHub also turns bare
addresses such as `www.example.org` into links. That does change an example, so
here they stay text.

The tree contains the document's meaning. `*a*` and `_a_` give the same tree, a
link by reference has its URL, and escapes are replaced, so you can't rebuild
the exact source from the tree.

A heading's level is one of six values, `H1` to `H6`, and each column of a table
has one alignment and one header. You can't build a heading or a table header
that HTML can't show.

To write another format, match on the tree. Elm's library takes a record with a
function for each kind of block, but Faun can't store functions in a record.

Lists and quotes can be nested about 500 levels deep, where each list counts as
two levels. Markers past that are treated as text. Emphasis has a limit too.
This way, no input can use up the stack.

The HTML can be much longer than the Markdown, because many links can use one
long URL that is defined once. Limit the size of a document that comes from
someone else.

CI runs every example in the specification, from the specification's repository.

## Beside Rust's crates

The time this library takes as a multiple of the time
[comrak](https://docs.rs/comrak) and
[pulldown-cmark](https://docs.rs/pulldown-cmark) take to write a document as
HTML, so below 1 is faster. The
[benchmarks](https://github.com/faun-lang/benchmarks) repository has the
programs, in `libraries/markdown`. Rust is built with link-time
optimization.

| Case                                 | Faun / Rust |
| ------------------------------------ | ----------- |
| Markup in every line, comrak         | 0.93x       |
| Long paragraphs, comrak              | 1.2x        |
| Long paragraphs, pulldown-cmark      | 2.2x        |
| Markup in every line, pulldown-cmark | 2.4x        |

comrak builds a tree of the document, as this library does. pulldown-cmark
gives a stream of events instead.

## How to add to your project

Each [release](https://github.com/faun-lang/markdown/releases)'s notes give
the line to add to your package's `uses`.

## Releasing

Push a version tag. The release workflow tests the library, bundles it,
publishes the bundle on the tag's release, and publishes the documentation
to GitHub Pages. A breaking change raises the minor version, and anything
else the patch version.

## License

[Zero-Clause BSD](LICENSE), as Faun is.
