# The Variable Description Vocabulary (VVD)

This repository contains the activity of the *Variable Description Vocabulary* (VVD) task force of the *Dataset Exchange Working Group* (DXWG).

- **Current VVD editor's draft**: https://w3c.github.io/dx-vvd/spec/
- [DXWG's home page](https://www.w3.org/groups/wg/dx/): includes information on how to participate
- [Charter](https://w3c.github.io/dx-wg-charter/): provides the scope of the Working Group, including for this deliverable
- [Background materials](resources/README.md)

  
## Specification

The specification of the *Variable Description Vocabulary* (VVD) uses [ReSpec](https://respec.org/docs/).

[ReSpec's support of markdown]((https://respec.org/docs/#markdown)) is used for writing the specification content.
The specification is split into **per-section markdown documents** in [`spec/sections`](spec/sections). Content should be written in these documents only.

**Do NOT edit the index.html FILE**, changes will be lost every time ReSpec regenerates the page from the markdown files.

`spec/dev.html` contains the ReSpec configuration, from which the specification is generated.

### Contribution process

**Requirement**: python or node.js (to run a web server for ReSpec rendering).

#### Contributor: how to render the document locally
- Write contributions in the per-section markdown documents in [`spec/sections`](spec/sections).
- Store local assets (images, js, css) in the [`spec/resources`](spec/resources) folder, 
  use relative paths to link to them from the markdown documents.
- Run an HTTP server (from the repository root directory): `python3 -m http.server` or `npx server`
- Open `dev.html` with a web browser, e.g. http://localhost:8000/spec/dev.html.

#### Editor: how to publish a new snapshot

- [Export the rendered web page](https://respec.org/docs/#static-snapshots) (button ReSpec/Export/HTML) to `index-[date].html`
- Copy it to `index.html` to publish it as the last editor's draft.

Once you commit the generated `index.html`, it will shortly be visible from the Github pages: https://w3c.github.io/dx-vvd/spec/.
