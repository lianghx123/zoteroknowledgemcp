<img src="docs/assets/knowledge.png" alt="Zotero Knowledge MCP icon" width="72" height="72" align="right">

# Zotero Knowledge MCP

**Read structured papers in Zotero. Give your AI agent access to the same literature.**

Zotero Knowledge MCP extracts selected PDFs into a local knowledge base with sections, tables, figures and text blocks. Read that structure alongside the PDF in Zotero, or let an authorized AI agent search and read it over MCP.

[Structured reading](#structured-reading) · [Connect an agent](#connect-agent) · [Installation and APIs](#install-and-api)

**[Download the XPI](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi)** · **[User guide](https://lianghx123.github.io/zoteroknowledgemcp/)** · **[简体中文手册](https://lianghx123.github.io/zoteroknowledgemcp/zh-CN/)** · [Release notes](https://github.com/lianghx123/zoteroknowledgemcp/releases/tag/v0.2.0-preview.1)

Preview **0.2.0-preview.1** requires **Zotero 10.0.x**. Native development verification has used Windows. [Platform compatibility](https://lianghx123.github.io/zoteroknowledgemcp/support/)

<a name="structured-reading"></a>

## Read a structured paper beside the original PDF

After extraction, open the PDF in Zotero and click **M**. Use the Markdown outline to jump to a method or result, compare figures and tables with the PDF, and preview recognized references from their in-text citations. If extraction gets a paragraph wrong, edit the block, preview the correction and select **Save document**. [Read and edit extracted text](https://lianghx123.github.io/zoteroknowledgemcp/reader/)

Use knowledge libraries and folders to group papers by project, and search for a passage within the current paper or across the library. Keyword search works once the text is extracted. Semantic search also needs embeddings. [Organize your papers](https://lianghx123.github.io/zoteroknowledgemcp/knowledge-libraries/) · [Search papers and passages](https://lianghx123.github.io/zoteroknowledgemcp/search/)

The left pane shows the extracted Markdown, and the right pane shows the original PDF.

[ReAct (Yao et al., arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

[![Title, abstract and section outline beside page 1 of the original PDF](docs/theme/assets/showcase/react-overview.png)](docs/theme/assets/showcase/react-overview.png)

*Title, abstract and section outline beside page of the original PDF.*

[![Figure 1 and its caption beside the same figure on PDF page](docs/theme/assets/showcase/react-reader.png)](docs/theme/assets/showcase/react-reader.png)

*Figure 1 and its caption beside the same figure on PDF page.*

[![A continuous Markdown paragraph beside the break between PDF pages](docs/theme/assets/showcase/react-cross-page.png)](docs/theme/assets/showcase/react-cross-page.png)

*A continuous Markdown paragraph beside the break between PDF pages.*

[![ALFWorld and WebShop results rendered as Markdown tables beside Tables on PDF](docs/theme/assets/showcase/react-results.png)](docs/theme/assets/showcase/react-results.png)

*ALFWorld and WebShop results rendered as Markdown tables beside Tables on PDF.*

[![The WebGPT citation matched to its bibliography entry beside the source passage on PDF page](docs/theme/assets/showcase/react-citation.png)](docs/theme/assets/showcase/react-citation.png)

*The citation matched to its bibliography entry beside the source passage on PDF page.*

<a name="connect-agent"></a>

## Let an AI agent read the knowledge base over MCP

An AI agent can search your Zotero knowledge library, locate the relevant section or table, and retrieve the text with source identifiers. Run a compatible MCP client on the same computer and keep Zotero open. [MCP setup and Codex example](https://lianghx123.github.io/zoteroknowledgemcp/mcp/)

![MCP connects Zotero and an AI agent](docs/theme/assets/showcase/mcp-overview.png)

1. In **Settings → Knowledge MCP → MCP connection**, select **Enable local MCP**, click **Apply connection settings**, and copy the displayed address. The default is `http://127.0.0.1:23126/mcp/knowledge`.
2. Create a token for the knowledge library the agent should read. For the example below, select **Discover and search** and **Read literature**.
3. Use that address and Bearer token to configure a **Streamable HTTP** MCP connection in your client. After ReAct has finished processing in the authorized library, try the following prompt.

> Find ReAct by Yao et al. in Zotero. Read section 4 and compare ReAct with Act on ALFWorld and WebShop. Cite the table for each result.

[Check the example against the paper](https://lianghx123.github.io/zoteroknowledgemcp/mcp/#try-react-with-an-agent)

<a name="install-and-api"></a>

## Install and read your first paper

You need Zotero and the XPI to install. To process a PDF, prepare a local attachment and an API key or token for **one** parser (PaddleOCR or MinerU). For semantic search, also get an **Alibaba Cloud Model Studio (Bailian) API key**. [Get API credentials](https://lianghx123.github.io/zoteroknowledgemcp/api-credentials/)

![Installation route from the XPI download through Zotero's plugin manager to Knowledge MCP in Settings](docs/theme/assets/showcase/install-route.png)

1. **Install the XPI.** Download [`zotero-knowledge-mcp.xpi`](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi). In Zotero, open **Tools → Plugins → ⚙ → Install Plugin From File…**, select the XPI and restart if prompted. Confirm that **Knowledge MCP** appears in Zotero Settings. [Installation and upgrades](https://lianghx123.github.io/zoteroknowledgemcp/installation/)
2. **Enable PDF parsing.** Open **Knowledge MCP → Document parsing**, choose **PaddleOCR (PaddleOCR VL-1.6)** or **MinerU (VLM)**, paste the matching credential, select **Enable parsing** and click **Save**. [Parser settings](https://lianghx123.github.io/zoteroknowledgemcp/configuration/#document-parsing)
3. **Process your first paper.** Right-click a Zotero item with a local PDF and choose **Add to Knowledge Base**. Open **My Knowledge Base → Import Tasks** in the left sidebar. When **Extract document content** finishes, open that PDF and click **M** to see the extracted text. [First-paper walkthrough](https://lianghx123.github.io/zoteroknowledgemcp/quick-start/)
4. **Set up semantic search when needed.** Under **Models and retrieval**, enter your Bailian key in **Embedding service**, test the connection, enable model services and save. For already parsed papers, choose **Vectorize existing documents** and wait for indexing. [Embedding settings](https://lianghx123.github.io/zoteroknowledgemcp/configuration/#models-and-retrieval)

The knowledge database and extracted content are stored on your computer. Parsing sends the selected PDF to the parser, and embeddings send extracted text or search queries to the model provider. [Data and privacy](https://lianghx123.github.io/zoteroknowledgemcp/privacy/)

## User guide

[English](https://lianghx123.github.io/zoteroknowledgemcp/) · [简体中文](https://lianghx123.github.io/zoteroknowledgemcp/zh-CN/) · [繁體中文](https://lianghx123.github.io/zoteroknowledgemcp/zh-TW/) · [Deutsch](https://lianghx123.github.io/zoteroknowledgemcp/de/) · [Français](https://lianghx123.github.io/zoteroknowledgemcp/fr-FR/) · [Español](https://lianghx123.github.io/zoteroknowledgemcp/es-ES/) · [日本語](https://lianghx123.github.io/zoteroknowledgemcp/ja-JP/)

[Troubleshooting](https://lianghx123.github.io/zoteroknowledgemcp/troubleshooting/) · [Report a problem](https://github.com/lianghx123/zoteroknowledgemcp/issues)

## Development

Use **Node.js 22.23.1** and an isolated Zotero 10 profile. See the [development guide](docs/development/getting-started.md) and [current implementation and acceptance status](docs/development/project-status.md).

Maintained by [lianghx123](https://github.com/lianghx123). [MIT license](LICENSE).
