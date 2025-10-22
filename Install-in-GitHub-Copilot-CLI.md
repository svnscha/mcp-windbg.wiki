# Install in GitHub Copilot CLI

Install and configure mcp-windbg for GitHub Copilot CLI, which supports MCP servers for enhanced debugging capabilities.

![Copilot CLI Integration](images/copilot-cli-integration.png)

## Prerequisites

**[See Prerequisites Guide](Installation-Prerequisites)** for complete setup including:
- Windows Debugging Tools (WinDbg/CDB)
- Python and uv installation
- Symbol server setup
- GitHub Copilot CLI installed

## Configuration

GitHub Copilot CLI uses a configuration file located at: `C:\Users\{username}\.copilot\mcp-config.json`

Create or edit this file with the following configuration:

```json
{
  "mcpServers": {
    "mcp-windbg": {
      "type": "local",
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/svnscha/mcp-windbg",
        "mcp-windbg"
      ],
      "tools": ["*"]
    }
  }
}
```

## Important Notes

- **Use uvx, not pip**: As of October 2024, GitHub Copilot CLI has issues with pip-installed MCP servers. Use uvx for reliable installation.
- **Reference**: See [GitHub Copilot CLI Issue #191](https://github.com/github/copilot-cli/issues/191) for details on pip compatibility issues.
- The `"tools": ["*"]` configuration enables all available mcp-windbg tools in Copilot CLI.

## Advanced Configuration

### Adding Symbol Path Environment Variables

If you need custom symbol paths, you can add environment variables to the configuration:

```json
{
  "mcpServers": {
    "mcp-windbg": {
      "type": "local",
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/svnscha/mcp-windbg",
        "mcp-windbg"
      ],
      "tools": ["*"],
      "env": {
        "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols;C:\\MyProject\\Symbols"
      }
    }
  }
}
```

## Verification

1. Restart GitHub Copilot CLI or your terminal session
2. Test the integration by asking Copilot CLI: "List available crash dumps"
3. Try analyzing a dump: "Analyze crash dump at C:\\dumps\\crash.dmp"
4. Verify tools are loaded: "What WinDbg tools are available?"

## Troubleshooting

**uvx command not found:**
- Install uv: Follow [Prerequisites Guide](Installation-Prerequisites)
- Ensure uv/uvx is in your PATH
- Test: `uvx --version`

**MCP server not loading in Copilot CLI:**
- Verify the configuration file location: `C:\Users\{username}\.copilot\mcp-config.json`
- Check JSON syntax is valid
- Restart your terminal/PowerShell session
- Test manual installation: `uvx --from git+https://github.com/svnscha/mcp-windbg mcp-windbg --help`

**"pip not working" error:**
- Don't use pip installation with GitHub Copilot CLI - use uvx only
- See [GitHub Issue #191](https://github.com/github/copilot-cli/issues/191) for background

**Symbol loading fails:**
- Add `_NT_SYMBOL_PATH` to your environment configuration as shown above
- Ensure network access to Microsoft symbol servers
- Test manually: `$env:_NT_SYMBOL_PATH="SRV*C:\Symbols*https://msdl.microsoft.com/download/symbols"`

## Next Steps

- [Getting Started](Getting-Started)
- [Usage Examples](Usage)
- [Troubleshooting](Troubleshooting)