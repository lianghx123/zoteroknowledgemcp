# 连接 AI 客户端

MCP 允许授权客户端发现文献、检索片段、读取结构化内容，并执行明确授权的批注或摘要写入。插件通过带认证的 Streamable HTTP 提供 16 个工具，响应仅使用 SSE，不提供旧式独立 HTTP+SSE 端点。

## 启用访问

1. 打开 **Zotero 设置 → Knowledge MCP → MCP 连接**。
2. 启用本地 MCP 并应用设置。默认地址为 `http://127.0.0.1:23126/mcp/knowledge`，以设置中实际地址为准。
3. 点击**新建令牌**，输入名称并选中客户端可以访问的知识库。要运行下面的示例，勾选**发现与检索**和**阅读文献**。批注和摘要写入有各自的权限。
4. 立即复制令牌密钥；它仅显示一次，无法找回。
5. 在客户端的远程或 HTTP MCP 设置中填入地址和 Bearer 令牌。保持 Zotero 运行且电脑唤醒。

令牌有效期可选 30、90、180 或 365 天。编辑名称、知识库或权限不会改变密钥和到期时间；不再需要时撤销。撤销适用于后续请求，也包括已有连接。

## Codex 示例

在启动客户端的环境中设置 `ZOTERO_KNOWLEDGE_MCP_TOKEN`，然后运行：

```sh
codex mcp add zotero-knowledge --url http://127.0.0.1:23126/mcp/knowledge --bearer-token-env-var ZOTERO_KNOWLEDGE_MCP_TOKEN
```

插件设置中也提供地址和匹配命令的复制按钮。修改端口后请同步调整 URL。环境变量的配置方式以客户端文档为准，不要把令牌放进截图、源码仓库或问题报告。

## 用《ReAct》试一次检索和阅读

把 [Yao 等人的《ReAct》](https://arxiv.org/abs/2210.03629v3) 加入已授权的知识库，等待提取完成。保持 Zotero 运行，在已连接的客户端中提问：

> 请在 Zotero 中找到 Yao 等人的《ReAct》。读取第 4 节，比较 ReAct 与 Act 在 ALFWorld 和 WebShop 上的表现，并注明每项数据来自哪张表。

表 3 中，ALFWorld 六次试验的最好成绩为 ReAct 71%、Act 45%。表 4 中，WebShop 的成功率分别为 40.0% 和 30.1%。两张表都在 arXiv v3 PDF 第 8 页。

[![ALFWorld 和 WebShop 的实验结果以 Markdown 表格呈现，右侧对应原 PDF 第 8 页的表 3 和表 4](assets/showcase/react-results.png)](assets/showcase/react-results.png)

左侧是提取后的 Markdown，右侧是原 PDF。 [ReAct (Yao 等，arXiv v3)](https://arxiv.org/abs/2210.03629v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## 连接范围

监听器仅在 Zotero 运行时接受同机回环访问。目前不支持公网 HTTPS、账号远程访问或中继、云连接。远程云客户端不能直接访问本机回环地址。授权客户端可读取令牌范围内的数据，也可能将取回内容发送给自己的模型服务。

工具结构及应用兼容性详见[开发者 MCP 参考](https://github.com/lianghx123/zoteroknowledgemcp/blob/main/docs/development/mcp.md)。
