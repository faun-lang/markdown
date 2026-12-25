# Markdown

Follow [Faun's style guide](https://github.com/faun-lang/faun/blob/main/docs/STYLE.md)
for the API, its documentation and its `expect` examples.

Before a commit:

```sh
faun test src/markdown.fn
for example in examples/*.fn; do faun test "$example"; done
faun docs src/markdown.fn -o site --deny-warnings
faun build -o commonmark tests/commonmark.fn
# In a checkout of commonmark/commonmark-spec at 0.31.2:
python3 test/spec_tests.py --program /path/to/commonmark
```
