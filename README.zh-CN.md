# 思源笔记 Antigravity 插件

通过[思源笔记](https://b3log.org/siyuan/)内置的 MCP 服务，在 Google Antigravity App 和 CLI 中搜索、阅读和编辑本机工作空间里的笔记。

[English](README.md)

## 安装与连接

1. 启动思源，打开要连接的工作空间。在「设置 - 鉴权」中复制 API token。
2. 在终端中安装插件：

   ```sh
   agy plugin install https://github.com/siyuan-note/siyuan-antigravity-plugin
   ```

   同一台电脑上的 App 和 CLI 共享已安装的插件。仅使用 App 时，可以下载并解压本仓库，把插件目录放到 `~/.gemini/config/plugins/`，或放到 Antigravity 项目中的 `.agents/plugins/`。详见 [Google 插件安装指南](https://antigravity.google/docs/plugins/#manual-plugin-installation)。
3. 在 App 中打开「Customizations - Installed」并启用 SiYuan。在 CLI 中运行 `/plugin`，在「Installed」中启用插件。在配置提示中填写思源 MCP 地址（通常为 `http://127.0.0.1:6806/mcp`）和 API token。如果思源监听在其他本机端口，请填写实际端口。
4. 请 Antigravity 列出思源笔记本或搜索笔记。需要断开时，在 Antigravity 中停用或卸载插件。

## 访问权限与隐私

请填写自己控制的思源地址。HTTP 仅用于回环地址，端点无需对外开放。API token 拥有工作空间管理员权限，请在 Antigravity 的配置提示中输入，避免放进对话或源文件。

思源的 MCP 工具暴露策略和加密笔记本访问规则仍然适用。写入操作会更改工作空间。Agent 使用的搜索词和笔记内容可能作为对话上下文发送给 Google。

## 本地校验

```sh
agy plugin validate --strict .
```

本项目采用 [GNU Affero General Public License v3.0 或后续版本](LICENSE)。
