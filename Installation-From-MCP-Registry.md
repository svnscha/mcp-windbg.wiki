# Installation from MCP Registry

For MCP clients that support registry installation.

## Supported Clients

- Claude Desktop 
- Check your client's documentation for MCP registry support

## Installation 

Add to your client configuration:

```json
{
    "mcpServers": {
        "mcp-windbg": {
            "registry": "mcp-windbg"
        }
    }
}
```

Or use your client's UI for registry installation.

## Configuration

You may need to configure symbol paths:

```json
{
    "env": {
        "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
    }
}
```

## Verification

1. Restart your MCP client
2. Verify server appears in available servers  
3. Test with a simple command

## Troubleshooting

**Installation fails:** Check internet connection, verify package name `mcp-windbg`

**Server not appearing:** Restart client, check logs, try manual installation

## Next Steps

- [Configuration](Installation-Configuration)
- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)