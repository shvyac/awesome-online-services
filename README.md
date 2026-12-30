# awesome-online-services

[日本語版はこちら / Japanese](README.ja.md)

Useful online developer services — browser IDEs, language playgrounds, converters, regex, image tools, TTS, and more.

Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## Browser IDEs & sandboxes

### Replit
Collaborative browser-based IDE that has evolved into an AI app builder (Replit Agent). Code in many languages without local setup; free Starter plan available.

- https://replit.com/

### StackBlitz
Instant full-stack web environments in the browser (WebContainers). Great for frontend/Node prototypes. The same team also runs the AI app builder Bolt.new.

- https://stackblitz.com/
- https://bolt.new/

### CodeSandbox
Online code sandbox with live preview, templates, and collaboration — strong for React and web apps. Now part of Together AI and also offers the CodeSandbox SDK for running AI-agent sandboxes.

- https://codesandbox.io/

### CodePen
HTML, CSS, and JavaScript front-end playground for demos and UI experiments. CodePen 2.0 (launched July 2026) adds a new editor with multiple files, npm packages, a built-in compiler, and one-click deployment.

- https://codepen.io/

### JS Bin
Collaborative JavaScript debugging with live HTML/CSS/JS output. Open source but minimally maintained (last code push mid-2025); the hosted site can be intermittently unavailable.

- https://jsbin.com/?html,output
- https://github.com/jsbin/jsbin ![](https://shvyac.github.io/b/jsbin/jsbin.svg)

### LiveCodes
Open-source, client-side code playground supporting 90+ languages and frameworks (React, Vue, Svelte, Python via Pyodide, Go, Ruby, and more) — no server or sign-up needed; embeddable via an SDK and self-hostable as static files.

- https://livecodes.io/
- https://github.com/live-codes/livecodes ![](https://shvyac.github.io/b/live-codes/livecodes.svg)

## Language playgrounds

### SharpLab
.NET language playground — see C# / IL / JIT / decompilation side by side.

- https://sharplab.io/
- https://github.com/ashmind/SharpLab ![](https://shvyac.github.io/b/ashmind/SharpLab.svg)

### Rust Playground
Official Rust playground — compile and run Rust in the browser.

- https://play.rust-lang.org/
- https://github.com/rust-lang/rust-playground ![](https://shvyac.github.io/b/rust-lang/rust-playground.svg)

### Go Playground
Official Go playground (canonical URL is now on go.dev).

- https://go.dev/play/

### TypeScript Playground
Official TypeScript playground — explore types, compiler options, and emitted JS.

- https://www.typescriptlang.org/play/

### Kotlin Playground
Official Kotlin playground — try Kotlin snippets online.

- https://play.kotlinlang.org/

### Compiler Explorer (Godbolt)
Explore compiler output (asm, IR, optimizations) across many languages and compilers.

- https://godbolt.org/
- https://github.com/compiler-explorer/compiler-explorer ![](https://shvyac.github.io/b/compiler-explorer/compiler-explorer.svg)

### 3v4l
Online PHP editor — test code across 500+ PHP versions.

- https://3v4l.org/

### Google Colab
Colaboratory — Python notebooks in the browser (great for ML / data work).

- https://colab.research.google.com/

### JupyterLite
WebAssembly-powered Jupyter that runs entirely in the browser — no server or sign-in needed (Project Jupyter).

- https://jupyter.org/try-jupyter/lab/
- https://github.com/jupyterlite/jupyterlite ![](https://shvyac.github.io/b/jupyterlite/jupyterlite.svg)

### marimo
Reactive Python notebooks stored as plain .py files. marimo.app runs notebooks entirely in the browser via WebAssembly (Pyodide), and molab is the free cloud notebook service. marimo was acquired by CoreWeave in October 2025.

- https://marimo.app/
- https://molab.marimo.io/
- https://github.com/marimo-team/marimo ![](https://shvyac.github.io/b/marimo-team/marimo.svg)

## Converters & data tools

### JSON to C#
Json2CSharp Toolkit — convert JSON samples to C# classes online (also Java, Python, Dart).

- https://json2csharp.com/

### quicktype
Generate types and serializers from JSON (TypeScript, Go, Rust, Python, C#, and more). Also offers an MCP server for AI agents.

- https://quicktype.io/
- https://github.com/glideapps/quicktype ![](https://shvyac.github.io/b/glideapps/quicktype.svg)

### transform.tools
Code transformers — JSON → TypeScript, SVG → JSX, CSS → Tailwind, and more.

- https://transform.tools/
- https://github.com/ritz078/transform ![](https://shvyac.github.io/b/ritz078/transform.svg)

### CyberChef
“Cyber Swiss Army Knife” — encode/decode, hash, compress, parse, and chain operations client-side.

- https://gchq.github.io/CyberChef/
- https://github.com/gchq/CyberChef ![](https://shvyac.github.io/b/gchq/CyberChef.svg)

### IT Tools
Open-source collection of handy developer utilities (UUID/hash generators, converters, encoders, network calculators, and more); self-hostable via Docker.

- https://it-tools.tech/
- https://github.com/CorentinTh/it-tools ![](https://shvyac.github.io/b/CorentinTh/it-tools.svg)

### OmniTools
Open-source, self-hostable toolbox of 100+ browser-based utilities for images, video, PDF, JSON, CSV, text, and time — files are processed client-side, with no ads or tracking.

- https://omnitools.app/
- https://github.com/iib0011/omni-tools ![](https://shvyac.github.io/b/iib0011/omni-tools.svg)

### Stirling-PDF
Self-hostable web app with 50+ PDF tools — merge, split, compress, OCR, convert, sign, and redact — also available as a desktop app (Docker deployment; the open-source core is free to use).

- https://github.com/Stirling-Tools/Stirling-PDF ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/Stirling-Tools/Stirling-PDF.svg)

### ConvertX
Self-hosted online file converter supporting 1000+ formats (documents, images, audio, video, and more); runs in Docker and keeps files on your own server.

- https://github.com/C4illin/ConvertX ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/C4illin/ConvertX.svg)

### jwt.io
Decode and inspect JSON Web Tokens (header / payload / signature). Run by Auth0 (Okta).

- https://jwt.io/

### Hoppscotch
Open-source API client in the browser — REST, GraphQL, WebSocket, and more (Postman alternative).

- https://hoppscotch.io/
- https://github.com/hoppscotch/hoppscotch ![](https://shvyac.github.io/b/hoppscotch/hoppscotch.svg)

### Swagger Editor
Official open-source browser editor for OpenAPI definitions with a live Swagger UI preview; Swagger Editor 5 also supports OpenAPI 3.1 and AsyncAPI.

- https://editor.swagger.io/
- https://github.com/swagger-api/swagger-editor ![](https://shvyac.github.io/b/swagger-api/swagger-editor.svg)

### JSON Crack
Visualize JSON, YAML, XML, and CSV as interactive graphs in the browser (open source; premium features moved to ToDiagram).

- https://jsoncrack.com/
- https://github.com/AykutSarac/jsoncrack.com ![](https://shvyac.github.io/b/AykutSarac/jsoncrack.com.svg)

### DuckDB Shell
DuckDB compiled to WebAssembly — run analytical SQL on local CSV, Parquet, and JSON files (or remote URLs) entirely in the browser.

- https://shell.duckdb.org/
- https://github.com/duckdb/duckdb-wasm ![](https://shvyac.github.io/b/duckdb/duckdb-wasm.svg)

### crontab.guru
Quick and simple editor for cron schedule expressions, with a plain-English explanation (by Cronitor).

- https://crontab.guru/

## Regex

### regex101
Build, test, and debug regular expressions; the Quick Reference panel is handy. Free to use; Pro and Enterprise tiers are also offered.

- https://regex101.com/

### RegExr
Learn, build, and test RegEx with live highlighting and community patterns.

- https://regexr.com/
- https://github.com/gskinner/regexr ![](https://shvyac.github.io/b/gskinner/regexr.svg)

## Math & diagrams

### HostMath
Online LaTeX formula editor and browser-based math equation editor (works, but no longer actively updated).

- https://www.hostmath.com/
- https://www.hostmath.com/Demo

### Mermaid Live Editor
Edit and preview Mermaid diagrams (flowcharts, sequence, ER, etc.) in the browser.

- https://mermaid.live/
- https://github.com/mermaid-js/mermaid-live-editor ![](https://shvyac.github.io/b/mermaid-js/mermaid-live-editor.svg)

### Excalidraw
Hand-drawn style whiteboard for diagrams and sketches — shareable links.

- https://excalidraw.com/
- https://github.com/excalidraw/excalidraw ![](https://shvyac.github.io/b/excalidraw/excalidraw.svg)

### draw.io (diagrams.net)
Free diagram editor — flowcharts, UML, ER, network, and BPMN; imports Visio (.vsdx), Gliffy, and Lucidchart files.

- https://app.diagrams.net/
- https://github.com/jgraph/drawio ![](https://shvyac.github.io/b/jgraph/drawio.svg)

### drawDB
Free, open-source database diagram (ER) editor that runs in the browser — design schemas visually and export SQL for MySQL, PostgreSQL, SQLite, SQL Server, and more; v1.9 can also import an existing database schema via a read-only query (no connection string needed). No sign-up needed.

- https://www.drawdb.app/
- https://github.com/drawdb-io/drawdb ![](https://shvyac.github.io/b/drawdb-io/drawdb.svg)

### tldraw
Infinite-canvas whiteboard for sketches and diagrams; also available as an SDK for building canvas apps.

- https://www.tldraw.com/
- https://github.com/tldraw/tldraw ![](https://shvyac.github.io/b/tldraw/tldraw.svg)

### Kite
Browser-based design canvas (also Mac and Windows apps) with frames, components and auto layout; AI agents such as Claude, ChatGPT, Cursor or Codex can draw editable layers in the same file through a hosted MCP server, and any frame copies out as HTML, React or Tailwind. Free plan. *(closed source)*

- https://kite.new/

### Typst
Modern markup-based typesetting system (LaTeX alternative) with a collaborative web editor at typst.app; great for math-heavy documents.

- https://typst.app/
- https://github.com/typst/typst ![](https://shvyac.github.io/b/typst/typst.svg)

### Carbon
Create pretty screenshots of source code for docs and social posts.

- https://carbon.now.sh/
- https://github.com/carbon-app/carbon ![](https://shvyac.github.io/b/carbon-app/carbon.svg)

### ray.so
Code screenshot generator by Raycast — themes, backgrounds, and export as PNG/SVG.

- https://ray.so/
- https://github.com/raycast/ray-so ![](https://shvyac.github.io/b/raycast/ray-so.svg)

## Image tools

### Squoosh
Image compression web app — resize/encode locally in the browser (privacy-friendly).

- https://squoosh.app/
- https://github.com/GoogleChromeLabs/squoosh ![](https://shvyac.github.io/b/GoogleChromeLabs/squoosh.svg)

### SVGOMG
Web GUI for SVGO — minify and clean up SVG files in the browser.

- https://jakearchibald.github.io/svgomg/
- https://github.com/jakearchibald/svgomg ![](https://shvyac.github.io/b/jakearchibald/svgomg.svg)

### Photopea
Full-featured online photo editor (PSD-friendly) that runs in the browser.

- https://www.photopea.com/

## TTS / voice

### 音読さん
日本語 音声読み上げソフト — テキストを読み上げ、MP3 としてダウンロード可能。新しい AI 音声をベータ提供中(従来版も引き続き利用可)。

- https://ondoku3.com/ja/

## References

Related awesome lists:

- https://github.com/styfle/awesome-online-ide ![](https://shvyac.github.io/b/styfle/awesome-online-ide.svg)
- https://github.com/hql287/awesome-free-services ![](https://shvyac.github.io/b/hql287/awesome-free-services.svg)

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
