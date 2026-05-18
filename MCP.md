## 配置

插件中打开 【AI 数据引擎】-【启用 MCP 服务】，记下服务端口。

### Cloud Code CLI

`.claude/mcp.json` 中写入如下字段，假设服务端口为 3000：

```json
"mcpServers": {
    "sync-vault-mcp": {
      "type": "sse",
        "url": "http://127.0.0.1:3000/sse"
      }
  }
```

### Claude Desktop

1. `npm install -g @mcpwizard/sse-bridge`
2. 在 Claude Desktop 【设置】-【开发者】中点击编辑配置按钮，复制粘贴以下代码。
	```json
	{
	  "mcpServers": {
	    "sync-vault-mcp": {
	      "command": "npx",
	      "args": [
	        "@mcpwizard/sse-bridge",
	        "http://127.0.0.1:3000/sse"
	      ]
	    }
	  }
	}
	```

### Cursor/Trae

在 Cursor/Trae 的MCP设置中，选择手动添加 MCP Server（Sync Vault MCP 默认 `http://127.0.0.1:3000/sse`）。

```json
{
  "mcpServers": {
    "sync-vault-mcp": {
      "type": "sse",
        "url": "http://127.0.0.1:3000/sse"
      }
  }
}
```

如您使用的 Agent 未列举在此处，请参考 Agent 厂商配置说明，或向我 [提Issue](https://github.com/abcamus/obsidian-sync-vault-ce/issues/new/choose)。