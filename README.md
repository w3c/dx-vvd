# The Variable Description Vocabulary (VVD)

This repository contains the *Variable Description Vocabulary* (VVD) work of the *Dataset Exchange Working Group* (DXWG).

- [DXWG's home page](https://www.w3.org/groups/wg/dx/): includes information on how to participate
- [Charter](https://w3c.github.io/dx-wg-charter/): provides the scope of the Working Group, including for this deliverable
- [Background materials](resources/README.md)

  
## Specification

The vocabulary specification webpage is generated from directory [spec](spec).

Document formatting uses [ReSpec](https://respec.org/docs/). 

### Edition process

[ReSpec's support of markdown]((https://respec.org/docs/#markdown)) is used for writing the specification content.

The document is split into per-section markdown documents in `spec/sections`. Only edit these documents.

**DO NOT EDIT THE HTML CODE**, changes will be lost every time ReSpec regenerates the page from the markdown files.

### Edition quickstart

**Requirement**: either python or node.js to run a web server.

**How to render the document locally:**
- cd to [spec](spec).
- Make sure all your local assets (images, js, css) are in the [`spec/resources`](spec/resources) folder, 
  and the links in your `dev.html` file with relative paths.
- Run an HTTP server in this directory: `python3 -m http.server` or `npx server`
- Open `dev.html` with a browser, e.g. http://localhost:8000/dev.html.
- [Export the rendered web page](https://respec.org/docs/#static-snapshots) (button ReSpec/Export/HTML).
to `index-[date].html`
- Copy it to `index.html`to make it the last published version.
