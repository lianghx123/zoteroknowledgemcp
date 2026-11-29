# Process your first document

Install the plugin and pick a paper whose PDF you can open locally in Zotero. For structured reading and keyword search, prepare one parsing credential from PaddleOCR or MinerU. For semantic search, also prepare a Bailian embedding API key. The parser receives the selected PDF. [Install the plugin](installation.md) · [Get API credentials](api-credentials.md)

![Illustrated path from a local PDF through import and extraction to the Markdown reader](assets/showcase/first-paper-route.png)

## 1. Configure and save a parser

Open **Zotero Settings → Knowledge MCP → Document parsing**. In **Parser**, choose **PaddleOCR (PaddleOCR VL-1.6)** or **MinerU (VLM)**. Paste that provider's credential into **API key**, keep the default endpoint, select **Enable parsing**, and click **Save**.

Wait for the saved confirmation. See [service configuration](configuration.md) for endpoint and credential details.

## 2. Add the paper from your Zotero library

In Zotero's regular item list, right-click the paper and choose **Add to Knowledge Base**. This adds it to the default knowledge library and queues the eligible PDF. To choose a different library or folder, use **Add to Knowledge Base…**.

## 3. Wait for extraction to finish

Expand **My Knowledge Base** in Zotero's left sidebar and select **Import Tasks**. Select the task for your paper and check **Extract document content**. Once the content is saved, you can read it and search its text. Semantic indexing is optional.

If no task appears, check that the PDF is available locally and that parsing was enabled and saved. If extraction fails, open the task details, fix the reported problem and retry it. See [troubleshooting](troubleshooting.md).

## 4. Open the PDF and click M

Open the same PDF in Zotero and click **M** next to the sidebar button in the reader toolbar. If the PDF was already open, close and reopen it. The Markdown pane should show the paper's headings and extracted text.

[![Title, abstract and section outline beside page 1 of the original PDF](assets/showcase/react-overview.png)](assets/showcase/react-overview.png)

The left pane shows the extracted Markdown, and the right pane shows the original PDF. [ReAct (Yao et al., arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Try a heading in the outline, or open the search sidebar and look for a term you can see in the text. See [reading and editing](reader.md).

## 5. Search across papers or connect a client

Use [text search](search.md) to find passages in your knowledge libraries. For meaning-based search, [configure an embedding service](configuration.md) and wait for indexing. To use the library in a local AI application, [set up an MCP connection](mcp.md).
