# Use in Other MCP Clients

For other MCP-compatible clients and tools that support the Model Context Protocol (excluding Claude Desktop and VS Code, which have their own dedicated pages).

![Copilot CLI Integration](images/copilot-cli-integration.png)

### Prerequisites

**[See Prerequisites Guide](Installation-Prerequisites)** for complete setup including:
- Windows Debugging Tools (WinDbg/CDB)
- Python and uv installation
- Symbol server setup

## Installation with uvx

The recommended way to install mcp-windbg for most MCP clients.

### Supported Clients

- Custom MCP client implementations
- Other MCP-compatible frameworks and tools
- Command-line MCP clients

**Note:** For specific clients, see [Use in Claude Desktop](Use-in-Claude-Desktop) or [Use in VS Code](Use-in-VS-Code).

### Configuration 

Add to your client configuration (exact format depends on your client):

```json
{
    "mcpServers": {
        "mcp-windbg": {
            "command": "uvx",
            "args": [
                "--from",
                "git+https://github.com/svnscha/mcp-windbg",
                "mcp-windbg"
            ],
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
            }
        }
    }
}
```

### Alternative: Direct Python Installation

If your client doesn't support uvx, install directly:

```bash
pip install git+https://github.com/svnscha/mcp-windbg
```

Then configure:

```json
{
    "mcpServers": {
        "mcp-windbg": {
            "command": "python",
            "args": ["-m", "mcp_windbg"],
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
            }
        }
    }
}
```

### Configuration Options

**Custom symbol paths:**
```json
{
    "env": {
        "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols;C:\\MyProject\\Symbols"
    }
}
```

**Enterprise with proxy:**
```json
{
    "env": {
        "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*http://internal-server;SRV*C:\\PublicSymbols*https://msdl.microsoft.com/download/symbols",
        "HTTP_PROXY": "http://proxy.company.com:8080"
    }
}
```

### Verification

1. Restart your MCP client
2. Test with: "List available crash dumps"
3. Try: "Analyze crash dump at C:\\dumps\\crash.dmp"

### Troubleshooting

**uvx command not found:**
- Install uv: Follow [Prerequisites Guide](Installation-Prerequisites)
- Use direct Python installation as alternative

**Server not starting:** 
- Check client logs for errors
- Verify JSON configuration syntax
- Test manual installation: `uvx --from git+https://github.com/svnscha/mcp-windbg mcp-windbg --help`

**Symbol loading fails:**
- Check `_NT_SYMBOL_PATH` format
- Ensure network access to Microsoft symbol servers
- Test with: `set _NT_SYMBOL_PATH=SRV*C:\Symbols*https://msdl.microsoft.com/download/symbols`

## Next Steps

- [Getting Started](Getting-Started)
- [Usage Examples](Usage)
- [Troubleshooting](Troubleshooting)
- [Installation Overview](Installation)