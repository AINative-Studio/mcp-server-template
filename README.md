# mcp-server-template

TypeScript starter template for building [Model Context Protocol (MCP)](https://modelcontextprotocol.io) servers. Powered by ZeroDB for persistent memory.

## Quick Start

```bash
# Clone and install
git clone https://github.com/AINative-Studio/mcp-server-template
cd mcp-server-template
npm install

# Build
npm run build

# Add to Claude Code / Claude Desktop
# In claude_desktop_config.json:
# {
#   "mcpServers": {
#     "my-server": {
#       "command": "node",
#       "args": ["/path/to/mcp-server-template/dist/index.js"]
#     }
#   }
# }
```

## Add Your Tools

Edit `src/index.ts` — add your tools to the `ListToolsRequestSchema` handler and implement them in the `CallToolRequestSchema` switch.

## Resources

- [MCP Documentation](https://modelcontextprotocol.io)
- [ZeroDB](https://ainative.studio/products/zerodb)
- [AINative Studio](https://ainative.studio)
