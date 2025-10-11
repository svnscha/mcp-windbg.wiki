# Installation from MCP Registry

> **Note**: This method depends on your MCP client supporting registry installation.

Some MCP-compatible tools can install servers directly from registries. This is a convenient method if your client supports it.

## Supported Clients

Check if your MCP client supports registry installation:

- **Claude Desktop**: Supports MCP registry installation
- **Other MCP clients**: Check your client's documentation

## Installation Steps

The exact steps depend on your MCP client. Common patterns include:

### Via Client Configuration

Some clients allow you to specify registry packages in their configuration:

```json
{
    "mcpServers": {
        "mcp-windbg": {
            "registry": "mcp-windbg"
        }
    }
}
```

### Via Client UI

Some clients provide a graphical interface for installing MCP servers from registries.

## Registry Information

- **Package Name**: `mcp-windbg`
- **Registry**: Standard MCP registry
- **Latest Version**: Check the [releases page](https://github.com/svnscha/mcp-windbg/releases)

## Verification

After installation through the registry:

1. Restart your MCP client
2. Check that the server appears in available servers
3. Test basic functionality with a simple command

## Troubleshooting

### Registry installation fails
- Ensure your client supports MCP registry installation
- Check your internet connection
- Verify the package name is correct: `mcp-windbg`

### Server not appearing
- Restart your MCP client completely
- Check client logs for error messages
- Try manual installation as fallback

## Manual Configuration

Even when installed via registry, you may need to configure:

### Symbol Path

Most registry installations will need symbol path configuration:

```json
{
    "env": {
        "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
    }
}
```

## Next Steps

- [Configure your setup](Installation-Configuration)
- [Test your installation](Getting-Started)
- [Troubleshooting](Troubleshooting)