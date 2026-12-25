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

- **Parsing cannot fail.** Every text is Markdown, so `of_str` returns a
  document and not a `Result`.
- **Safe HTML has the short name.** Most Markdown on a website was written by
  someone else. `dangerously_to_html` keeps raw HTML and every URL. To add
  HTML of your own to text you don't trust, call `sanitize`, then add it, then
  call `dangerously_to_html`.
- **There are no options.** The three additions from GitHub change none of the
  specification's examples, so one dialect serves both. GitHub also makes links
  of bare addresses such as `www.example.org`. That does change an example, so
  they stay text here.
- **The tree says what the document means, not how it was typed.** `*a*` and
  `_a_` are the same, a link by reference has its URL, and escapes are
  replaced. So the source cannot be rebuilt from the tree.
- **Types rule out what HTML cannot show.** A heading has one of six levels,
  and a table's alignments and headers are its columns.
- **To write another format, match on the tree.** A record of functions for
  each kind of block, as in Elm, is not possible, since a Faun value contains
  no function.
- **No input runs out of stack.** Markers more than 500 lists and quotes deep
  are text, and so is emphasis past a similar depth.
- **HTML can be much longer than its Markdown.** A long URL defined once can be
  used by many links. Limit the size of a document from someone else.
- **CI runs the specification's own tests,** all of its examples, from its
  repository.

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
