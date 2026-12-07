# Site build

Blog articles live at `blogs/YYYY/MM/slug/index.md`. The first level-one heading
is used as the HTML title; the existing URL remains `/blogs/YYYY/MM/slug/`.
Update `feed.xml` when adding or changing published articles: the build uses it
to generate the article lists.

Install [cmrak](https://github.com/jay-waves/cmrak) and Python 3, then run:

```text
python .github/scripts/build.py
python .github/scripts/preview.py
```

The generated site is in `dist/preview`. Pass `--all` to either command to
include articles marked with `PAGES_IGNORE`. Images and other local resources
are resolved relative to the article and must be inside the repository.

For Mermaid diagrams, use cmrak's chart block syntax:

```text
<mermaid>
flowchart LR
    A[Start] --> B[Finish]
</mermaid>
```

cmrak renders diagrams as SVG during the build. It also currently accepts
`mermaid` fenced code blocks, though that syntax is deprecated by cmrak.
