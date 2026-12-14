<p align="center">
  <a href="https://pdfluent.com/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=logo">
    <img src="https://pdfluent.com/favicon.svg" width="72" alt="PDFluent logo"/>
  </a>
</p>

<h1 align="center">PDFluent</h1>

<p align="center"><strong>A PDF SDK, PDF extraction for AI, and a free PDF editor, on one Rust engine.</strong></p>

<p align="center">
  <a href="https://crates.io/crates/pdfluent"><img src="https://img.shields.io/crates/v/pdfluent?label=crates.io&color=111111" alt="crates.io"/></a>
  <a href="https://pypi.org/project/pdfluent/"><img src="https://img.shields.io/pypi/v/pdfluent?label=PyPI&color=111111" alt="PyPI"/></a>
  <a href="https://www.npmjs.com/package/@pdfluent/node"><img src="https://img.shields.io/npm/v/%40pdfluent%2Fnode?label=npm&color=111111" alt="npm"/></a>
  <a href="https://www.nuget.org/packages/PDFluent"><img src="https://img.shields.io/nuget/v/PDFluent?label=NuGet&color=111111" alt="NuGet"/></a>
  <a href="https://maven.pdfluent.com"><img src="https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.pdfluent.com%2Fcom%2Fpdfluent%2Fpdfluent%2Fmaven-metadata.xml&label=Maven&color=111111" alt="Maven (maven.pdfluent.com)"/></a>
  <a href="https://pdfluent.com/sdk/pricing/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=badge_license"><img src="https://img.shields.io/badge/SDK-MIT-111111" alt="SDK licence: MIT"/></a>
  <a href="https://pdfluent.com/download/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=badge_download"><img src="https://img.shields.io/badge/editor-free%20download-111111" alt="Editor: free download"/></a>
</p>

<table>
<tr>
<td width="33%" valign="top"><b><a href="#pdf-sdk">PDF SDK</a></b><br/>Render, extract, edit, fill, sign, redact and validate PDF/A from Rust, Python, Node.js, .NET, Java, C or the browser. MIT licensed.<br/><br/><code>pip install pdfluent</code><br/><br/><a href="https://github.com/pdfluent/pdfluent-sdk">Source</a> · <a href="https://pdfluent.com/docs/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=nav_sdk_docs">Docs</a> · <a href="https://pdfluent.com/sdk/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=nav_sdk">Website</a></td>
<td width="33%" valign="top"><b><a href="#extraction">Extraction</a></b><br/>PDFs and scans to Markdown, tables, chunks and JSON for AI and RAG: hosted as the Extract API, or in your own code.<br/><br/><code>pip install pdfluent-extract</code><br/><br/><a href="https://pdfluent.com/extract/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=nav_extract">Extract API</a> · <a href="https://pdfluent.com/docs/api/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=nav_api_docs">API docs</a> · <a href="https://github.com/pdfluent/pdfluent-mcp">MCP</a> · <a href="https://github.com/pdfluent/pdfluent-bench">Bench</a></td>
<td width="33%" valign="top"><b><a href="#editor">Editor</a></b><br/>Edit, redact, sign, merge, split and compress PDFs on macOS and Windows. Free, also for commercial use; no account, works offline.<br/><br/><a href="https://pdfluent.com/download/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=nav_editor_download">Download</a><br/><br/><a href="https://github.com/pdfluent/pdfluent">Source</a> · <a href="https://pdfluent.com/guides/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=nav_editor_guides">Guides</a> · <a href="https://pdfluent.com/editor/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=nav_editor">Website</a></td>
</tr>
</table>

The engine is written in Rust with no C or C++ dependencies. Everything local runs on your machine; only the hosted API sends documents to PDFluent.

---

## PDF SDK

One PDF library for your own code: Rust, Python, Node.js, .NET, Java, C and the browser, all from the same engine. The current release is [1.6.0](https://github.com/pdfluent/pdfluent-sdk/releases/tag/v1.6.0).

```bash
cargo add pdfluent                  # Rust
pip install pdfluent                # Python
npm install @pdfluent/node          # Node.js
npm install @pdfluent/sdk-wasm      # Browser (WebAssembly)
dotnet add package PDFluent         # .NET
```

Java is `com.pdfluent:pdfluent:1.6.0` from the PDFluent Maven repository at <https://maven.pdfluent.com>; C and C++ link against the C API.

| Capability | Status |
|---|---|
| Text extraction with positions | Production |
| Structured extraction: Markdown, blocks, chunks | Preview |
| Rendering to PNG and JPEG (native bindings, not WebAssembly) | Production |
| AcroForm fill and flatten | Production |
| Digital signatures (PAdES B-B / B-T / B-LT) | Production |
| PDF/A validation and conversion (PDF/A-1b, 2b, 3b) | Production |
| Redaction that removes the content | Production |
| Merge, split, encryption | Production |
| XFA form flattening | Experimental |

From 1.6.0 the SDK is MIT licensed: every feature, no licence key, closed-source and SaaS use allowed. Releases up to and including 1.5.x keep the terms they were published under, AGPL-3.0 or the PDFluent Commercial Licence.

→ [Source](https://github.com/pdfluent/pdfluent-sdk) · [Documentation](https://pdfluent.com/docs/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=sdk_docs) · [Cookbook](https://pdfluent.com/cookbook/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=sdk_cookbook) · [Examples](https://github.com/pdfluent/examples) · [Release notes](https://github.com/pdfluent/pdfluent-sdk/releases) · [Licence](https://pdfluent.com/sdk/pricing/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=sdk_license) · [Website](https://pdfluent.com/sdk/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=sdk_page)

---

## Extraction

Text in reading order, tables as cells, headings, figures and chunks a model can use, from PDFs and scans.

| | What it is | Start |
|---|---|---|
| **Extract API** | Hosted REST API: Markdown, tables, chunks and JSON fields, one call each. EU or US hosting. From USD 1 per 1,000 pages. | [Try it](https://console.pdfluent.com/signup) · [Quickstart](https://pdfluent.com/docs/api/quickstart/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=extract_quickstart) · [Prices](https://pdfluent.com/extract/pricing/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=extract_pricing) |
| **Extract SDK** | The same extraction in your own code, on your own machine, through the PDF SDK (structured extraction is in Preview). | `pip install pdfluent` · [Guide](https://pdfluent.com/how-to/extraction/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=extract_guide) · [Website](https://pdfluent.com/extract/sdk/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=extract_sdk) |
| **pdfluent-extract** | Python package and command: PDF and Office files to Markdown, Docling JSON and RAG chunks in three calls, on top of `pdfluent`. | `pip install pdfluent-extract` · [Source](https://github.com/pdfluent/pdfluent-sdk/tree/main/integrations/pdfluent-extract) |
| **pdfluent-mcp** | MCP server for Claude, Cursor, VS Code and other clients: read, search and fill local PDFs without uploading them. A hosted MCP server for the hosted API is also available. | `uvx pdfluent-mcp setup --root ~/Documents` · [Source](https://github.com/pdfluent/pdfluent-mcp) |
| **pdfluent-bench** | Open benchmark harness for structured extraction: headings, lists, tables, reading order, speed and memory. | [Source](https://github.com/pdfluent/pdfluent-bench) · [Results](https://pdfluent.com/benchmarks/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=extract_benchmarks) |

<b>Public benchmarks.</b> The harness, scorers and per-run results are open: <a href="https://github.com/pdfluent/pdfluent-bench"><code>pdfluent-bench</code></a>.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pdfluent/.github/main/profile/assets/odl-overall-dark.svg">
    <img src="https://raw.githubusercontent.com/pdfluent/.github/main/profile/assets/odl-overall-light.svg" alt="opendataloader-bench overall score: PDFluent 1.6.0 auto 0.9288, opendataloader hybrid 0.907, nutrient 0.885, docling 0.882, marker 0.861, unstructured hi_res 0.841, and seven more engines as published on the leaderboard" width="760"/>
  </picture>
</p>

PDFluent 1.6.0 with `quality="auto"` scores 0.9288 overall on opendataloader-bench (all 200 documents, `keep_furniture=True`, one run, no confidence interval, Apple M1 Pro, macOS, 27 November 2026). The table structure score depends on the platform, so compare Mac against Mac. The other engines are the scores published on the benchmark's leaderboard, not re-run by us. → [Benchmark results on pdfluent.com](https://pdfluent.com/benchmarks/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=extract_benchmarks_chart) · [Full tables and how to reproduce](https://pdfluent.com/benchmarks/opendataloader-bench/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=extract_odl) · [How we measure](https://pdfluent.com/benchmarks/how-we-measure/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=extract_method)

---

## Editor

The editor is free for everyone, including commercial use, with no account and no subscription. Documents are processed entirely on your device, and the only automatic network request is an update check you can switch off in Settings.

**[Download for macOS and Windows](https://pdfluent.com/download/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=editor_download)** · [Microsoft Store](https://apps.microsoft.com/detail/xpdbxj6xrlfqk2) · `brew install --cask pdfluent-editor` (after `brew tap pdfluent/tap`) · [Source](https://github.com/pdfluent/pdfluent) · [Licence](https://pdfluent.com/license/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=editor_license)

Step-by-step guides for editing, filling, signing and checking PDFs in the editor: [pdfluent.com/guides](https://pdfluent.com/guides/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=editor_guides).

| Platform | Build |
|---|---|
| macOS | Universal binary (Apple Silicon and Intel), notarized |
| Windows | Installer, or the Microsoft Store |

---

## Other tools

| Repository | What is in it |
|---|---|
| [`pdfluent-mcp`](https://github.com/pdfluent/pdfluent-mcp) | MCP server for local PDFs: read as Markdown, text, tables or blocks, search, fill forms. |
| [`pdfluent-bench`](https://github.com/pdfluent/pdfluent-bench) | Benchmark harness for structured extraction: datasets by manifest, results per run. |
| [`examples`](https://github.com/pdfluent/examples) | Runnable SDK examples in Rust and the browser (WebAssembly). |
| [`validate-pdf-action`](https://github.com/pdfluent/validate-pdf-action) | GitHub Action that fails a workflow when a PDF is not PDF/A conformant. |
| [`gemini-cli-pdfluent`](https://github.com/pdfluent/gemini-cli-pdfluent) | Gemini CLI extension: read, extract and validate PDFs from Gemini CLI. |
| [`homebrew-tap`](https://github.com/pdfluent/homebrew-tap) | Homebrew tap: the `pdfluent` command-line tool and the editor cask. |
| [`hayro`](https://github.com/pdfluent/hayro) | Mirror of Laurenz Stampfl's PDF interpreter in Rust, which the rendering path builds on. |
| [`.github`](https://github.com/pdfluent/.github) | This page, and the default issue forms, contributing guide and security policy. |

---

## Community

Ask questions in [GitHub Discussions](https://github.com/pdfluent/pdfluent-sdk/discussions), in the Q&A category. Report bugs in the issue tracker of the repository the problem is in. Report security problems by email to [hello@pdfluent.com](mailto:hello@pdfluent.com), never in a public issue.

| You want to | Go to |
|---|---|
| Ask about the SDK or extraction | [SDK Discussions → Q&A](https://github.com/pdfluent/pdfluent-sdk/discussions/categories/q-a) |
| Ask about the editor | [Editor Discussions](https://github.com/pdfluent/pdfluent/discussions) |
| Show what you built | [Discussions → Show and tell](https://github.com/pdfluent/pdfluent-sdk/discussions/categories/show-and-tell) |
| Suggest a feature | [Discussions → Ideas](https://github.com/pdfluent/pdfluent-sdk/discussions/categories/ideas) |
| Report an SDK bug | [`pdfluent-sdk` issues](https://github.com/pdfluent/pdfluent-sdk/issues/new/choose) |
| Report an MCP server bug | [`pdfluent-mcp` issues](https://github.com/pdfluent/pdfluent-mcp/issues) |
| Report an editor bug | [`pdfluent` issues](https://github.com/pdfluent/pdfluent/issues/new/choose) |
| Report a vulnerability | [hello@pdfluent.com](mailto:hello@pdfluent.com), see [SECURITY.md](https://github.com/pdfluent/.github/blob/main/SECURITY.md) |

---

<p align="center">Built by Innovation Trigger B.V. · <a href="https://pdfluent.com/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=footer">pdfluent.com</a></p>
