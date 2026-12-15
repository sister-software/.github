<h1 align="center">Sister Software</h1>

<p align="center"><strong>Developer tools, geospatial data infrastructure, and contract engineering for hard technical problems.</strong></p>

<p align="center">
  <a href="https://sister.software"><strong>Website</strong></a> ·
  <a href="https://sister.software/projects">Projects</a> ·
  <a href="https://sister.software/blog">Blog & talks</a> ·
  <a href="https://sister.software/design-system">Design system</a> ·
  <a href="https://www.npmjs.com/org/sister.software">npm</a> ·
  <a href="https://huggingface.co/sister-software">Hugging Face</a>
</p>

Sister Software (Nirrius, LLC) builds open-source developer tools and geospatial infrastructure in TypeScript, Rust, WebAssembly, and WebGL. Alongside our own products, we take on contract engagements for teams solving greenfield engineering, systems, and front-end challenges. We've worked with Cloudflare, Google, Microsoft, startups, non-profits, and independent clients, including contributions to Coder's `code-server` and Cloudflare Apps.

## Flagship product

### [Mailwoman](https://github.com/sister-software/mailwoman)

An open-source, calibrated, retrieval-augmented postal-address parser, geocoder, and spatial toolkit that runs inside your own process in Node.js and the browser.

- **No third-party API required:** Parses free-text addresses with a small non-generative sequence labeler (ONNX Runtime and Rust `wasm32-simd128`) and resolves coordinates against local, provenance-tracked SQLite gazetteers.
- **Drop-in compatibility:** Ships wire-compatible HTTP servers for Nominatim, Photon, libpostal, and OGC API Features/Location, plus an MCP server (`@mailwoman/mcp`) for AI agents and a geocode-first entity-resolution suite.
- **Architecture:** A Yarn 4 monorepo with 92 workspaces (69 published npm packages under `mailwoman` and `@mailwoman/*`) alongside Rust crates for model training, tokenization, vector tiling, and WASM inference.
- **Links:** [Source (`sister-software/mailwoman`)](https://github.com/sister-software/mailwoman) · [Website & docs (`mailwoman.post`)](https://mailwoman.post) · [Earth demo](https://earth.mailwoman.post) · [npm](https://www.npmjs.com/package/mailwoman) · [Hugging Face weights](https://huggingface.co/sister-software) · [EU mirror (openCode)](https://gitlab.opencode.de/sister-software/mailwoman)

## Open-source libraries and tools

### Geospatial and data infrastructure

| Repository | Package | What it does |
| --- | --- | --- |
| [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman) | [`mailwoman`](https://www.npmjs.com/package/mailwoman) | Calibrated neural postal-address parser, local SQLite geocoder, drop-in APIs, and record matcher |
| [`sister-software/h3`](https://github.com/sister-software/h3) | [`@sister.software/h3`](https://www.npmjs.com/package/@sister.software/h3) | Independent Rust implementation of Uber's H3 hexagonal geospatial index (`sister-h3` crate + WebAssembly npm package for Node.js, browsers, and Cloudflare Workers) |
| [`sister-software/spliterator`](https://github.com/sister-software/spliterator) | [`spliterator`](https://www.npmjs.com/package/spliterator) | Async iterators that stream CSV, TSV, NDJSON, and XLSX without loading files into memory |
| [`sister-software/path-ts`](https://github.com/sister-software/path-ts) | [`path-ts`](https://www.npmjs.com/package/path-ts) | Isomorphic, zero-dependency, type-safe path utilities across POSIX, Windows, and URL rules |
| [`sister-software/async-init`](https://github.com/sister-software/async-init) | [`async-init`](https://www.npmjs.com/package/async-init) | Shared symbol and lifecycle primitives for asynchronous object setup and disposal in JavaScript and TypeScript |

### Graphics, terminal, and agent tooling

| Repository | Package or link | What it does |
| --- | --- | --- |
| [`sister-software/asciify`](https://github.com/sister-software/asciify) | [`@sister.software/asciify`](https://www.npmjs.com/package/@sister.software/asciify) · [Demos](https://asciify.sister.software) | GPU-accelerated library that renders images, videos, and Three.js / WebGL scenes into ASCII art, with Canvas2D and ANSI terminal renderers |
| [`sister-software/asciiquarium`](https://github.com/sister-software/asciiquarium) | [`@sister.software/asciiquarium`](https://www.npmjs.com/package/@sister.software/asciiquarium) | TypeScript and Node.js port of Asciiquarium with braille depth of field, subpixel lighting, and a drifting parallax camera (`npx @sister.software/asciiquarium`) |
| [`sister-software/agent-marketplace`](https://github.com/sister-software/agent-marketplace) | Agent Skills | Shared Agent Skills collection for Claude Code, Codex, and other Agent Skills clients |

### Shared tooling and design system on npm

Sister Software publishes its shared TypeScript, Oxc linter/formatter, typography, and documentation-theme packages under [`@sister.software/*`](https://www.npmjs.com/org/sister.software):

- **Configuration packages:** `@sister.software/tsconfig`, `@sister.software/oxlint-config` (runtime-boundary import rules and SPDX header enforcement), and `@sister.software/oxfmt-config`.
- **Brand and UI:** `@sister.software/fonts`, `@sister.software/theme` (Styleframe design tokens), and `@sister.software/docusaurus-theme` ([design system documentation](https://sister.software/design-system)).

### Additional and archived projects

- [`sister-software/sussudio`](https://github.com/sister-software/sussudio) — Unofficial port of Visual Studio Code's internal API for embedding editor modules outside VS Code.
- [`sister-software/openisp`](https://github.com/sister-software/openisp) — Open-source compliance resources for municipal telecom providers.
- [`sister-software/keywork`](https://github.com/sister-software/keywork) *(archived)* — Serverless web framework for V8 isolates on Cloudflare Workers, Deno, and Node.js ([docs](https://keywork.sister.software)).

## How our GitHub organizations are organized

| Organization | Scope |
| --- | --- |
| [`github.com/sister-software`](https://github.com/sister-software) | Core engineering repositories: the [`mailwoman`](https://github.com/sister-software/mailwoman) monorepo, standalone TypeScript and Rust libraries, creative graphics tools, and agent tooling |
| [`github.com/mailwoman`](https://github.com/mailwoman) | Mailwoman ecosystem repositories outside the monorepo: the [QGIS plugin](https://github.com/mailwoman/qgis), 479 pinned Who's On First data forks (`whosonfirst-data-admin-*`, `whosonfirst-data-postalcode-*`), and upstream geospatial data forks (`openaddresses`, `basemaps`) |

## Work with us

We take on contract engineering, prototypes, custom component libraries, data-infrastructure builds, and technical feasibility engagements across TypeScript, Rust, Node.js, React, WebGL, WebAssembly, SQLite, PyTorch/ONNX, and Cloudflare Workers.

- **Email:** [hello@sister.software](mailto:hello@sister.software)
- **Website:** [sister.software](https://sister.software)
- **Talks and writing:** [sister.software/blog](https://sister.software/blog)
- **Open-source mirrors and models:** [Hugging Face](https://huggingface.co/sister-software) · [openCode (EU mirror)](https://gitlab.opencode.de/sister-software) · [npm (`@sister.software`)](https://www.npmjs.com/org/sister.software)
