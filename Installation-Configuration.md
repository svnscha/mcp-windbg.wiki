# Configuration

Configure VS Code to use the MCP server.

## Basic Setup

Create `.vscode/mcp.json` in your workspace:

```json
{
    "servers": {
        "mcp_windbg": {
            "type": "stdio",
            "command": "python",
            "args": ["-m", "mcp_windbg"],
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
            }
        }
    }
}
```

## Symbol Paths

**Multiple locations:**
```json
"env": {
    "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols;C:\\MyProject\\Symbols"
}
```

**Via command line:**
```json
"args": ["-m", "mcp_windbg", "--symbols-path", "SRV*C:\\Symbols*..."]
```

## Enable MCP in VS Code

1. Open VS Code settings (`Ctrl+,`)
2. Search "MCP"
3. Enable "Model Context Protocol in Chat"

## Verification

1. Restart VS Code
2. Open workspace with `mcp.json`
3. Test in Copilot Chat: "List available crash dumps"

## Next Steps

- [Advanced Configuration](Installation-Advanced-Configuration) 
- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)