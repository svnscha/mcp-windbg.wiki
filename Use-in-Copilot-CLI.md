# Use in Copilot CLI

For MCP-compatible clients that support the Model Context Protocol (excluding Claude Desktop, which has its own [dedicated page](Use-in-Claude-Desktop)).

![Copilot CLI Integration](images/copilot-cli-integration.png)

### Prerequisites

**📋 [See Prerequisites Guide](Installation-Prerequisites)** for complete setup including:
- Windows Debugging Tools (WinDbg/CDB)
- MCP client installation and configuration
- Symbol server setup

## Install from MCP Registry

The easiest way to install mcp-windbg in MCP clients that support registry installation.

### Supported Clients

- Other MCP-compatible clients and frameworks
- Custom MCP client implementations
- Check your client's documentation for MCP registry support

**Note:** For Claude Desktop specifically, see [Use in Claude Desktop](Use-in-Claude-Desktop) for uvx-based installation.

### Installation 

Add to your client configuration:

```json
{
    "mcpServers": {
        "mcp-windbg": {
            "registry": "mcp-windbg",
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
            }
        }
    }
}
```

Or use your client's UI for registry installation if available.

### Configuration Options

**Custom symbol paths:**
```json
{
    "mcpServers": {
        "mcp-windbg": {
            "registry": "mcp-windbg",
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols;C:\\MyProject\\Symbols"
            }
        }
    }
}
```

**Multiple symbol servers:**
```json
{
    "env": {
        "_NT_SYMBOL_PATH": "SRV*C:\\LocalSymbols*http://internal-server;SRV*C:\\PublicSymbols*https://msdl.microsoft.com/download/symbols"
    }
}
```

**Enterprise with proxy:**
```json
{
    "mcpServers": {
        "mcp-windbg": {
            "registry": "mcp-windbg",
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*http://internal-server;SRV*C:\\PublicSymbols*https://msdl.microsoft.com/download/symbols",
                "HTTP_PROXY": "http://proxy.company.com:8080"
            }
        }
    }
}
```

### Verification

1. Restart your MCP client
2. Verify server appears in available servers  
3. Test with: "List available crash dumps"
4. Try: "Analyze crash dump at C:\\dumps\\crash.dmp"

### Troubleshooting

**Installation fails:** 
- Check internet connection
- Verify package name is exactly `mcp-windbg`
- Try manual pip installation: `pip install mcp-windbg`

**Server not appearing:** 
- Restart client completely
- Check client logs for errors
- Verify JSON configuration syntax

**Symbol loading fails:**
- Check `_NT_SYMBOL_PATH` format
- Ensure network access to Microsoft symbol servers
- Test with: `set _NT_SYMBOL_PATH=SRV*C:\Symbols*https://msdl.microsoft.com/download/symbols`

## Next Steps

- [Getting Started](Getting-Started)
- [Usage Examples](Usage)
- [Troubleshooting](Troubleshooting)
- [Installation Overview](Installation)