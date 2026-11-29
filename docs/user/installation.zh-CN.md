# 安装与升级

[下载 XPI 插件](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi){ .md-button .md-button--primary }
[SHA-256 校验文件](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/SHA256SUMS){ .md-button }

[发行说明与全部版本](https://github.com/lianghx123/zoteroknowledgemcp/releases)

## 使用要求

先安装 Zotero 10.0.x。安装插件只需要 Zotero 和 XPI。准备开始处理文献时，再准备一篇本地 PDF 和解析服务的 API 凭据。 [申请 API 凭据](api-credentials.md)

## 在 Zotero 中安装 XPI

![安装示意图，从 XPI 文件经由插件管理页进入 Zotero 设置中的 Knowledge MCP](assets/showcase/install-route.png)

1. **下载文件。** 把 [`zotero-knowledge-mcp.xpi`](https://github.com/lianghx123/zoteroknowledgemcp/releases/download/v0.2.0-preview.1/zotero-knowledge-mcp.xpi) 保存到容易找到的位置，例如“下载”文件夹。在 GitHub 发布页的附件列表里，选择以 `.xpi` 结尾的文件。
2. **打开插件管理。** 在 Zotero 桌面应用中选择**工具 → 插件**，点击管理页上方的齿轮图标。
3. **选择安装文件。** 点击**从文件安装插件…**，选中刚下载的 XPI，按提示确认。如果 Zotero 要求重启，请重启。
4. **确认安装成功。** 插件列表里应出现 **Zotero Knowledge MCP**。Windows 和 Linux 从**编辑 → 设置**进入，macOS 从 **Zotero → 设置**进入，再选择 **Knowledge MCP**。

能打开设置页就表示安装完成。新安装默认关闭解析、语义检索和 MCP。接下来先[申请 API 凭据](api-credentials.md)，再[处理第一篇文献](quick-start.md)。

如果 Zotero 拒绝安装，检查文件是否以 `.xpi` 结尾、Zotero 版本是否符合要求，并用下文的方法校验文件。更多问题见[故障排查](troubleshooting.md)。

## 校验下载文件

从同一发布页下载 `SHA256SUMS`，将其中的 XPI 哈希与以下命令的输出比较：

```powershell
Get-FileHash .\zotero-knowledge-mcp.xpi -Algorithm SHA256
```

macOS 使用 `shasum -a 256 zotero-knowledge-mcp.xpi`；Linux 使用 `sha256sum zotero-knowledge-mcp.xpi`。

## 安全升级

1. 关闭 Zotero，在外部位置备份完整数据目录，包括 `knowledgemcp/` 子目录。
2. 阅读目标版本的发行说明，再按照相同步骤安装其 XPI。
3. 检查知识库和已处理文献后，再决定何时清理备份。

预览版始终手动安装与升级。自动更新渠道仅提供已验证的正式版；Zotero 自身的自动更新设置控制是否安装可用的正式更新。尚无正式发布时，更新源保持为空。安装旧 XPI 不会降级插件数据库；旧版本可能拒绝较新的结构，恢复需要兼容的外部备份。

禁用或卸载插件会保留已存数据。重置或切换 Zotero 数据目录前，请阅读[数据与隐私](privacy.md)。
