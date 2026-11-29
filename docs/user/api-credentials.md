# Get API credentials

| What you want to do | What to prepare |
| --- | --- |
| Install the plugin | Zotero and the XPI |
| Extract a PDF for structured reading and keyword search | One parsing credential, from PaddleOCR or MinerU |
| Search by meaning | A separate Alibaba Cloud Model Studio (Bailian) embedding API key |

The parser receives the selected PDF. The embedding provider receives extracted text and semantic queries. Check your provider's quota and pricing before submitting a batch. [Data and privacy](privacy.md)

## PDF parsing

Choose either provider. In Zotero, both credentials go in **Settings → Knowledge MCP → Document parsing → API key**. Select the matching parser before pasting the credential.

### PaddleOCR

1. Sign in to the [https://aistudio.baidu.com/paddleocr](https://aistudio.baidu.com/paddleocr).
2. Open [https://aistudio.baidu.com/account/accessToken](https://aistudio.baidu.com/account/accessToken), create an access token and copy it.
3. In Zotero, select **PaddleOCR (PaddleOCR VL-1.6)** and paste the token. Keep the default endpoint `https://paddleocr.aistudio-app.com/api/v2/ocr/jobs`.

### MinerU

1. Sign in to MinerU and open [Token management](https://mineru.net/apiManage/token).
2. Create and copy an API token for the standard parsing API. [MinerU API documentation](https://mineru.net/apiManage/docs)
3. In Zotero, select **MinerU (VLM)** and paste the token. Keep the default API base `https://mineru.net/api/v4`.

Enable parsing and save. In Zotero, right-click a paper with a local PDF attachment and choose **Add to Knowledge Base**. Open **Import Tasks** and check that **Extract document content** finishes. [First-document walkthrough](quick-start.md)

## Embeddings for semantic search

1. Sign in to Alibaba Cloud and activate Model Studio (Bailian) if prompted.
2. Follow the official instructions to choose a region and workspace, create an API key and copy it. The plugin's default endpoint is for China (Beijing). Choose a supported model and endpoint for the same region as your key. [International API key guide](https://www.alibabacloud.com/help/en/model-studio/get-api-key) · [Mainland China API key guide](https://help.aliyun.com/zh/model-studio/get-api-key)
3. In **Settings → Knowledge MCP → Models and retrieval**, enter the key in the embedding section. Zotero Knowledge MCP defaults to `qwen3.7-text-embedding`, 768 dimensions and `https://dashscope.aliyuncs.com/compatible-mode/v1/embeddings`. Confirm model availability for your region. [Alibaba Cloud embedding documentation](https://www.alibabacloud.com/help/en/model-studio/embedding)
4. Test the embedding connection, then enable model services and choose **Save and apply**. For papers already parsed, choose **Vectorize existing documents** and wait for indexing. [Service settings](configuration.md)

An MCP access token is created separately inside Zotero if you want to connect an AI agent. [MCP setup](mcp.md)
