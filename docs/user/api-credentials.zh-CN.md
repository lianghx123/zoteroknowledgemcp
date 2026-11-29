# 申请 API 凭据

| 你要做什么 | 需要准备什么 |
| --- | --- |
| 安装插件 | Zotero 和 XPI 安装包 |
| 提取 PDF 正文，用于结构化阅读和关键词检索 | PaddleOCR 或 MinerU 的解析 API 凭据，任选一种 |
| 按含义检索文献 | 另准备一个阿里云百炼 API Key，用于向量化（文本嵌入） |

解析服务会收到选中的 PDF。嵌入服务会收到提取后的文本和语义查询。批量处理前请在服务商的控制台查看额度和计费。[数据与隐私](privacy.md)

## PDF 解析 API

以下两家选一家即可。在 Zotero 中打开**设置 → Knowledge MCP → 文档解析**，先选对应解析器，再把凭据填入 **API 密钥**。

### PaddleOCR

1. 登录[https://aistudio.baidu.com/paddleocr](https://aistudio.baidu.com/paddleocr)。
2. 打开 [https://aistudio.baidu.com/account/accessToken](https://aistudio.baidu.com/account/accessToken)，创建访问令牌并复制。
3. 在 Zotero 选择 **PaddleOCR (PaddleOCR VL-1.6)**，粘贴令牌，保留默认接口 `https://paddleocr.aistudio-app.com/api/v2/ocr/jobs`。

### MinerU

1. 登录 MinerU，打开 [Token 管理](https://mineru.net/apiManage/token)。
2. 创建并复制标准解析 API 的 Token。[MinerU 官方 API 文档](https://mineru.net/apiManage/docs)
3. 在 Zotero 选择 **MinerU (VLM)**，粘贴 Token，保留默认接口地址 `https://mineru.net/api/v4`。

勾选**启用解析**并保存。右键点击 Zotero 中带有本地 PDF 的文献，选择**添加到知识库**。打开**导入任务**，确认**提取文献内容**完成。[第一篇文献指南](quick-start.md)

## 语义检索用的向量化 API

1. 登录阿里云。首次使用时按页面提示开通百炼。
2. 按官方指引选择地域和业务空间，创建并复制 API Key。插件默认使用中国内地（北京）接口。模型和接口地址都要与密钥所在地域匹配。[国际站申请指引](https://www.alibabacloud.com/help/en/model-studio/get-api-key) · [中国站申请指引](https://help.aliyun.com/zh/model-studio/get-api-key)
3. 打开 **Zotero 设置 → Knowledge MCP → 模型与检索**，在嵌入设置中填入 API Key。插件默认模型为 `qwen3.7-text-embedding`，维度为 768，接口为 `https://dashscope.aliyuncs.com/compatible-mode/v1/embeddings`。请核对所在地域的模型可用性。[百炼文本嵌入文档](https://www.alibabacloud.com/help/en/model-studio/embedding)
4. 在嵌入设置中点**测试连接**。通过后勾选**启用模型服务**，点**保存并应用**。已有解析结果可点**向量化已有文献**，等待索引完成。[服务配置](configuration.md)

如果还要连接 AI Agent，请在 Zotero 里另行创建 MCP 访问令牌。[MCP 连接](mcp.md)
