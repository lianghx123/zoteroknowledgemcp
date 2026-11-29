# Zotero Knowledge MCP

Read structured papers in Zotero and let your AI agent work with the same literature. Zotero Knowledge MCP organizes selected PDFs into a local knowledge base with sections, tables, figures and text blocks.

[Structured reading](#structured-reading) · [Connect an agent](#connect-agent) · [Installation and APIs](#install-and-api)

**Current release: 0.2.0-preview.1.** Requires Zotero **10.0.x**. Native acceptance
has used Windows with Zotero 10.0.6–10.0.8; equivalent macOS and Linux acceptance
is pending. This is a preview with manual installation and upgrades.

[Download XPI](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi){ .md-button .md-button--primary }
[SHA-256 checksum](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/SHA256SUMS){ .md-button }

[Release notes and all versions](https://github.com/lianghx123/zoteroknowledgemcp/releases)

## Read a structured paper alongside the original PDF { #structured-reading }

Click **M** in Zotero’s PDF reader to open the Markdown pane. Use the outline to jump to a section, inspect the figures and tables, and compare the extracted text with the source PDF. Edit and save corrections when needed.

The left pane shows the extracted Markdown, and the right pane shows the original PDF. [ReAct (Yao et al., arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

[![Title, abstract and section outline beside page 1 of the original PDF](assets/showcase/react-overview.png)](assets/showcase/react-overview.png)

*Title, abstract and section outline beside page 1 of the original PDF.*

[![Figure 1 and its caption beside the same figure on PDF page 2](assets/showcase/react-reader.png)](assets/showcase/react-reader.png)

*Figure 1 and its caption beside the same figure on PDF page 2.*

[![A continuous Markdown paragraph beside the break between PDF pages 3 and 4](assets/showcase/react-cross-page.png)](assets/showcase/react-cross-page.png)

*A continuous Markdown paragraph beside the break between PDF pages 3 and 4.*

[![ALFWorld and WebShop results rendered as Markdown tables beside Tables 3 and 4 on PDF page 8](assets/showcase/react-results.png)](assets/showcase/react-results.png)

*ALFWorld and WebShop results rendered as Markdown tables beside Tables 3 and 4 on PDF page 8.*

[![The WebGPT citation matched to its bibliography entry beside the source passage on PDF page 9](assets/showcase/react-citation.png)](assets/showcase/react-citation.png)

*The WebGPT citation matched to its bibliography entry beside the source passage on PDF page 9.*

[Reader guide](reader.md)

## Let an AI agent read the knowledge base over MCP { #connect-agent }

A compatible agent on the same computer can search the libraries you authorize, find the paper it needs and read a specific section or block. The tool results include Markdown and source identifiers, so the agent can trace a passage to its paper.

[![MCP connects Zotero and an AI agent](assets/showcase/mcp-overview.png)](assets/showcase/mcp-overview.png)

[MCP connection](mcp.md) · [Knowledge libraries](knowledge-libraries.md) · [Search](search.md)

## Install and read your first paper { #install-and-api }

1. [Install the plugin](installation.md) — Install the XPI in Zotero and check that **Knowledge MCP** appears in Settings.
2. [Get API credentials](api-credentials.md) — Get a parsing key or token for either PaddleOCR or MinerU. Get a Bailian embedding key as well if you plan to use semantic search.
3. [Process your first document](quick-start.md) — Set up one parser, add a PDF and open its Markdown companion with **M**.
4. [MCP connection](mcp.md) — Enable MCP and connect an agent to the knowledge library when you are ready.

[Configure semantic search](configuration.md) · [Data and privacy](privacy.md) · [Troubleshooting](troubleshooting.md)

Plugin author: [lianghx123](https://github.com/lianghx123). [Source and releases](https://github.com/lianghx123/zoteroknowledgemcp) are publicly accessible.
