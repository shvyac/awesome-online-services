# awesome-online-services（日本語）

[English README](README.md)

ブラウザ IDE、言語プレイグラウンド、コンバータ、正規表現、画像ツール、TTS など、開発者向けの便利なオンラインサービス集。

⭐ バッジは GitHub のスター数をリアルタイム表示します(shields.io)。release バッジは GitHub の最新リリース日(YYYY/MM/DD、最終更新時点)を示します。last commit バッジは最新コミット日をリアルタイム表示します(shields.io)。

## 目次

- [ブラウザ IDE・サンドボックス](#ブラウザ-ideサンドボックス)
- [言語プレイグラウンド](#言語プレイグラウンド)
- [コンバータ・データツール](#コンバータデータツール)
- [正規表現](#正規表現)
- [数式・ダイアグラム](#数式ダイアグラム)
- [画像ツール](#画像ツール)
- [TTS／音声](#tts音声)
- [参考](#参考)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

---

## ブラウザ IDE・サンドボックス

### Replit
共同編集可能なブラウザベースの IDE で、現在は AI アプリビルダー（Replit Agent）としても展開。ローカル環境のセットアップなしで多くの言語を扱える。無料の Starter プランあり。

- https://replit.com/

### StackBlitz
ブラウザ上の即時フルスタック Web 環境（WebContainers）。フロントエンド／Node の試作に便利。同じチームが AI アプリビルダー Bolt.new も運営。

- https://stackblitz.com/
- https://bolt.new/

### CodeSandbox
ライブプレビュー、テンプレート、共同編集付きのオンラインコードサンドボックス — React や Web アプリに強い。現在は Together AI 傘下で、AI エージェント向けサンドボックスを動かす CodeSandbox SDK も提供。

- https://codesandbox.io/

### CodePen
HTML、CSS、JavaScript のフロントエンド向けプレイグラウンド。デモや UI 実験向き。CodePen 2.0（2026 年 7 月公開）では複数ファイル対応の新エディタ、npm パッケージ、組み込みコンパイラ、ワンクリックデプロイが追加された。

- https://codepen.io/

### JS Bin
ライブな HTML/CSS/JS 出力付きの共同 JavaScript デバッグ環境。オープンソースだがメンテナンスは最小限（最終コードプッシュは 2025 年半ば）で、ホスト版サイトは一時的につながらないことがある。

- https://jsbin.com/?html,output
- https://github.com/jsbin/jsbin ![GitHub stars](https://img.shields.io/github/stars/jsbin/jsbin?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/jsbin/jsbin?style=flat)

### LiveCodes
90 以上の言語・フレームワーク（React、Vue、Svelte、Pyodide による Python、Go、Ruby など）に対応した、クライアントサイドで動くオープンソースのコードプレイグラウンド。サーバーもサインアップも不要で、SDK による埋め込みや静的ファイルとしてのセルフホストも可能。

- https://livecodes.io/
- https://github.com/live-codes/livecodes ![GitHub stars](https://img.shields.io/github/stars/live-codes/livecodes?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F05%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/live-codes/livecodes?style=flat)

## 言語プレイグラウンド

### SharpLab
.NET 言語プレイグラウンド — C# / IL / JIT / 逆コンパイルを並べて確認できる。

- https://sharplab.io/
- https://github.com/ashmind/SharpLab ![GitHub stars](https://img.shields.io/github/stars/ashmind/SharpLab?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F11%2F18-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ashmind/SharpLab?style=flat)

### Rust Playground
公式の Rust プレイグラウンド — ブラウザで Rust をコンパイル・実行。

- https://play.rust-lang.org/
- https://github.com/rust-lang/rust-playground ![GitHub stars](https://img.shields.io/github/stars/rust-lang/rust-playground?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/rust-lang/rust-playground?style=flat)

### Go Playground
公式の Go プレイグラウンド（正規 URL は現在 go.dev 上）。

- https://go.dev/play/

### TypeScript Playground
公式の TypeScript プレイグラウンド — 型、コンパイラオプション、出力 JS を探索できる。

- https://www.typescriptlang.org/play/

### Kotlin Playground
公式の Kotlin プレイグラウンド — Kotlin のスニペットをオンラインで試せる。

- https://play.kotlinlang.org/

### Compiler Explorer (Godbolt)
多数の言語・コンパイラにわたるコンパイラ出力（asm、IR、最適化）を探索できる。

- https://godbolt.org/
- https://github.com/compiler-explorer/compiler-explorer ![GitHub stars](https://img.shields.io/github/stars/compiler-explorer/compiler-explorer?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/compiler-explorer/compiler-explorer?style=flat)

### 3v4l
オンライン PHP エディタ — 500 以上の PHP バージョンでコードを試せる。

- https://3v4l.org/

### Google Colab
Colaboratory — ブラウザ上の Python ノートブック（ML／データ作業に便利）。

- https://colab.research.google.com/

### JupyterLite
WebAssembly で動く、ブラウザ内で完結する Jupyter — サーバーもサインインも不要（Project Jupyter）。

- https://jupyter.org/try-jupyter/lab/
- https://github.com/jupyterlite/jupyterlite ![GitHub stars](https://img.shields.io/github/stars/jupyterlite/jupyterlite?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F14-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/jupyterlite/jupyterlite?style=flat)

### marimo
通常の .py ファイルとして保存されるリアクティブな Python ノートブック。marimo.app は WebAssembly（Pyodide）でブラウザ内だけでノートブックを実行でき、molab は無料のクラウドノートブックサービス。marimo は 2025 年 10 月に CoreWeave が買収。

- https://marimo.app/
- https://molab.marimo.io/
- https://github.com/marimo-team/marimo ![GitHub stars](https://img.shields.io/github/stars/marimo-team/marimo?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F03-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/marimo-team/marimo?style=flat)

## コンバータ・データツール

### JSON to C#
Json2CSharp Toolkit — JSON サンプルから C# クラスをオンラインで生成（Java、Python、Dart にも対応）。

- https://json2csharp.com/

### quicktype
JSON から型とシリアライザを生成（TypeScript、Go、Rust、Python、C# など）。AI エージェント向けの MCP サーバーも提供。

- https://quicktype.io/
- https://github.com/glideapps/quicktype ![GitHub stars](https://img.shields.io/github/stars/glideapps/quicktype?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F07%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/glideapps/quicktype?style=flat)

### transform.tools
コード変換ツール — JSON → TypeScript、SVG → JSX、CSS → Tailwind など。

- https://transform.tools/
- https://github.com/ritz078/transform ![GitHub stars](https://img.shields.io/github/stars/ritz078/transform?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ritz078/transform?style=flat)

### CyberChef
「サイバー・スイスアーミーナイフ」— エンコード／デコード、ハッシュ、圧縮、パース、操作の連鎖をクライアント側で実行。

- https://gchq.github.io/CyberChef/
- https://github.com/gchq/CyberChef ![GitHub stars](https://img.shields.io/github/stars/gchq/CyberChef?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/gchq/CyberChef?style=flat)

### IT Tools
開発者向けの便利ツールを集めたオープンソースのコレクション（UUID／ハッシュ生成、各種変換、エンコーダ、ネットワーク計算など）。Docker でセルフホストも可能。

- https://it-tools.tech/
- https://github.com/CorentinTh/it-tools ![GitHub stars](https://img.shields.io/github/stars/CorentinTh/it-tools?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F10%2F22-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/CorentinTh/it-tools?style=flat)

### OmniTools
画像、動画、PDF、JSON、CSV、テキスト、時刻などを扱う 100 以上のブラウザ上ユーティリティを集めた、セルフホスト可能なオープンソースのツールボックス。ファイルはクライアント側で処理され、広告やトラッキングなし。

- https://omnitools.app/
- https://github.com/iib0011/omni-tools ![GitHub stars](https://img.shields.io/github/stars/iib0011/omni-tools?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/iib0011/omni-tools?style=flat)

### Stirling-PDF
50 以上の PDF ツール（結合、分割、圧縮、OCR、変換、署名、墨消し）を備えた、セルフホスト可能な Web アプリ。デスクトップ版もあり（Docker でデプロイ可能。オープンソースのコア機能は無料で利用できる）。

- https://github.com/Stirling-Tools/Stirling-PDF ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/Stirling-Tools/Stirling-PDF?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Stirling-Tools/Stirling-PDF?style=flat)

### ConvertX
1000 以上の形式（文書、画像、音声、動画など）に対応した、セルフホスト型のオンラインファイル変換ツール。Docker で動かせ、ファイルを自分のサーバー上に留められる。

- https://github.com/C4illin/ConvertX ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/C4illin/ConvertX?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/C4illin/ConvertX?style=flat)

### jwt.io
JSON Web Token をデコードして検査（ヘッダ／ペイロード／署名）。Auth0（Okta）が運営。

- https://jwt.io/

### Hoppscotch
ブラウザ上のオープンソース API クライアント — REST、GraphQL、WebSocket など（Postman の代替）。

- https://hoppscotch.io/
- https://github.com/hoppscotch/hoppscotch ![GitHub stars](https://img.shields.io/github/stars/hoppscotch/hoppscotch?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/hoppscotch/hoppscotch?style=flat)

### Swagger Editor
OpenAPI 定義を編集し、Swagger UI でライブプレビューできる公式のオープンソース・ブラウザエディタ。Swagger Editor 5 は OpenAPI 3.1 や AsyncAPI にも対応。

- https://editor.swagger.io/
- https://github.com/swagger-api/swagger-editor ![GitHub stars](https://img.shields.io/github/stars/swagger-api/swagger-editor?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F23-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/swagger-api/swagger-editor?style=flat)

### JSON Crack
JSON、YAML、XML、CSV をブラウザ上でインタラクティブなグラフとして可視化（オープンソース。有料機能は ToDiagram に移行）。

- https://jsoncrack.com/
- https://github.com/AykutSarac/jsoncrack.com ![GitHub stars](https://img.shields.io/github/stars/AykutSarac/jsoncrack.com?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F03%2F11-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/AykutSarac/jsoncrack.com?style=flat)

### DuckDB Shell
WebAssembly 版 DuckDB — ローカルの CSV、Parquet、JSON ファイル（またはリモート URL）に対する分析 SQL をブラウザ内だけで実行できる。

- https://shell.duckdb.org/
- https://github.com/duckdb/duckdb-wasm ![GitHub stars](https://img.shields.io/github/stars/duckdb/duckdb-wasm?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F12%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/duckdb/duckdb-wasm?style=flat)

### crontab.guru
cron のスケジュール式を手軽に編集し、意味を英語で解説してくれるエディタ（Cronitor 提供）。

- https://crontab.guru/

## 正規表現

### regex101
正規表現の作成、テスト、デバッグ。QUICK REFERENCE が便利。無料で使えるほか、Pro／Enterprise プランもある。

- https://regex101.com/

### RegExr
ライブハイライトとコミュニティパターン付きで RegEx を学び、作り、テストできる。

- https://regexr.com/
- https://github.com/gskinner/regexr ![GitHub stars](https://img.shields.io/github/stars/gskinner/regexr?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2019%2F03%2F19-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/gskinner/regexr?style=flat)

## 数式・ダイアグラム

### HostMath
オンライン LaTeX 数式エディタ／ブラウザベースの数式エディタ（利用可能だが更新は止まっている）。

- https://www.hostmath.com/
- https://www.hostmath.com/Demo

### Mermaid Live Editor
Mermaid ダイアグラム（フローチャート、シーケンス、ER など）をブラウザで編集・プレビュー。

- https://mermaid.live/
- https://github.com/mermaid-js/mermaid-live-editor ![GitHub stars](https://img.shields.io/github/stars/mermaid-js/mermaid-live-editor?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/mermaid-js/mermaid-live-editor?style=flat)

### Excalidraw
手書き風のホワイトボード。ダイアグラムやスケッチ用で、共有リンクあり。

- https://excalidraw.com/
- https://github.com/excalidraw/excalidraw ![GitHub stars](https://img.shields.io/github/stars/excalidraw/excalidraw?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F04%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/excalidraw/excalidraw?style=flat)

### draw.io (diagrams.net)
無料のダイアグラムエディタ — フローチャート、UML、ER、ネットワーク図、BPMN など。Visio（.vsdx）、Gliffy、Lucidchart のファイルも読み込める。

- https://app.diagrams.net/
- https://github.com/jgraph/drawio ![GitHub stars](https://img.shields.io/github/stars/jgraph/drawio?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F14-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/jgraph/drawio?style=flat)

### drawDB
ブラウザで動く無料・オープンソースのデータベース図（ER 図）エディタ — スキーマを視覚的に設計し、MySQL、PostgreSQL、SQLite、SQL Server などの SQL をエクスポート。v1.9 では読み取り専用クエリの結果を貼り付けて既存データベースのスキーマを取り込める（接続文字列は不要）。サインアップ不要。

- https://www.drawdb.app/
- https://github.com/drawdb-io/drawdb ![GitHub stars](https://img.shields.io/github/stars/drawdb-io/drawdb?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F01-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/drawdb-io/drawdb?style=flat)

### tldraw
スケッチやダイアグラム向けの無限キャンバス型ホワイトボード。キャンバスアプリを作るための SDK としても提供。

- https://www.tldraw.com/
- https://github.com/tldraw/tldraw ![GitHub stars](https://img.shields.io/github/stars/tldraw/tldraw?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/tldraw/tldraw?style=flat)

### Typst
マークアップベースのモダンな組版システム（LaTeX の代替）。typst.app で共同編集できる Web エディタを提供し、数式の多い文書に便利。

- https://typst.app/
- https://github.com/typst/typst ![GitHub stars](https://img.shields.io/github/stars/typst/typst?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F07%2F17-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/typst/typst?style=flat)

### Carbon
ドキュメントや SNS 向けに、ソースコードのきれいなスクリーンショットを作成。

- https://carbon.now.sh/
- https://github.com/carbon-app/carbon ![GitHub stars](https://img.shields.io/github/stars/carbon-app/carbon?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2022%2F06%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/carbon-app/carbon?style=flat)

### ray.so
Raycast 製のコードスクリーンショット生成ツール — テーマや背景を選び、PNG／SVG で書き出し。

- https://ray.so/
- https://github.com/raycast/ray-so ![GitHub stars](https://img.shields.io/github/stars/raycast/ray-so?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/raycast/ray-so?style=flat)

## 画像ツール

### Squoosh
画像圧縮 Web アプリ — ブラウザ内でローカルにリサイズ／エンコード（プライバシーに配慮）。

- https://squoosh.app/
- https://github.com/GoogleChromeLabs/squoosh ![GitHub stars](https://img.shields.io/github/stars/GoogleChromeLabs/squoosh?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/GoogleChromeLabs/squoosh?style=flat)

### SVGOMG
SVGO の Web GUI — ブラウザ上で SVG ファイルを最小化・整理。

- https://jakearchibald.github.io/svgomg/
- https://github.com/jakearchibald/svgomg ![GitHub stars](https://img.shields.io/github/stars/jakearchibald/svgomg?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/jakearchibald/svgomg?style=flat)

### Photopea
ブラウザで動く高機能オンライン写真エディタ（PSD 対応）。

- https://www.photopea.com/

## TTS／音声

### 音読さん
日本語 音声読み上げソフト — テキストを読み上げ、MP3 としてダウンロード可能。新しい AI 音声をベータ提供中（従来版も引き続き利用可）。

- https://ondoku3.com/ja/

## 参考

関連する awesome リスト:

- https://github.com/styfle/awesome-online-ide ![GitHub stars](https://img.shields.io/github/stars/styfle/awesome-online-ide?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/styfle/awesome-online-ide?style=flat)
- https://github.com/hql287/awesome-free-services ![GitHub stars](https://img.shields.io/github/stars/hql287/awesome-free-services?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/hql287/awesome-free-services?style=flat)

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-dev-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-dev-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%F0%9F%8D%B4)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%F0%9F%8D%B4)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-audio-softwares?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-audio-softwares?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-todo-mcp?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-todo-mcp?style=flat&label=%F0%9F%8D%B4)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%F0%9F%8D%B4)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ballroom-dance?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ballroom-dance?style=flat&label=%F0%9F%8D%B4)
- [awesome-cad-cae](https://github.com/shvyac/awesome-cad-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cad-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cad-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cms-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cms-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-dashboards-visualization?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-dashboards-visualization?style=flat&label=%F0%9F%8D%B4)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ghost-artists?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ghost-artists?style=flat&label=%F0%9F%8D%B4)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hamradio?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hamradio?style=flat&label=%F0%9F%8D%B4)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hpc?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hpc?style=flat&label=%F0%9F%8D%B4)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-iso27001-isms-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-iso27001-isms-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-local-llm?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-local-llm?style=flat&label=%F0%9F%8D%B4)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-m5stack-arduino?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-m5stack-arduino?style=flat&label=%F0%9F%8D%B4)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-map-gis?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-map-gis?style=flat&label=%F0%9F%8D%B4)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-mcp-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-mcp-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-meshless-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-meshless-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-online-services?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-online-services?style=flat&label=%F0%9F%8D%B4)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-open-source-solvers?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-open-source-solvers?style=flat&label=%F0%9F%8D%B4)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-osint-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-osint-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-physical-ai-kaizen?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-physical-ai-kaizen?style=flat&label=%F0%9F%8D%B4)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-quantum?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-quantum?style=flat&label=%F0%9F%8D%B4)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-redmine-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-redmine-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-requirements-system-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-requirements-system-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-trading-stock?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-trading-stock?style=flat&label=%F0%9F%8D%B4)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-web-app-design?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-web-app-design?style=flat&label=%F0%9F%8D%B4)
