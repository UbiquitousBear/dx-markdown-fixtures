# dx-markdown-fixtures

Test inputs for DX's Markdown parity tests (FEAT-0009, "Markdown that renders as GitHub renders it").
This repository holds **only test inputs**: Markdown files written for those tests, and nothing
else. DX renders each file with its repository profile and compares the result with GitHub's own
rendering of the same file, read once from the contents API at a pinned commit.

The files are copied from DX's source tree (`frontend/app/src/markdown/__fixtures__/github/files/`),
which is where they change; this repository is their published copy, so that GitHub can render
them as files.

## The fixtures

- [Relative links and images](docs/links.md)
- [Heading anchors](docs/anchors.md)
- [Front matter](docs/front-matter.md)
- [Math](docs/math.md)
- [Diagrams and maps](docs/diagrams.md)
- [Raw HTML](docs/html.md)
- [GitHub Flavored Markdown in a file](docs/gfm.md)
- [The page the links reach](docs/guide.md#a-section)

![A small square](images/square.svg)
