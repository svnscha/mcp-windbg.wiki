# Use in Claude Desktop

For Claude Desktop application with Model Context Protocol support.

![Claude Desktop Integration](images/claude-desktop-integration.png)

## Install with uvx (Recommended)

The easiest way to use mcp-windbg with Claude Desktop is using `uvx` which handles installation automatically.

### Prerequisites

**📋 [See Prerequisites Guide](Installation-Prerequisites)** for complete setup including:
- uv installation 
- Windows Debugging Tools (WinDbg/CDB)
- Symbol server configuration

### Configuration

Add to your `claude_desktop_config.json`:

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

### Configuration File Location

The `claude_desktop_config.json` file is located at:

```
C:\Users\{YourUsername}\AppData\Roaming\Claude\claude_desktop_config.json
```

Example:
```
C:\Users\SvenScharmentke\AppData\Roaming\Claude\claude_desktop_config.json
```

Or use the environment variable:
```
%APPDATA%\Claude\claude_desktop_config.json
```

### Advanced Configuration

**Custom symbol paths:**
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
				"_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols;C:\\MyProject\\Symbols"
			}
		}
	}
}
```

**With custom CDB path:**
```json
{
	"mcpServers": {
		"mcp-windbg": {
			"command": "uvx",
			"args": [
				"--from",
				"git+https://github.com/svnscha/mcp-windbg",
				"mcp-windbg",
				"--cdb-path",
				"C:\\Program Files (x86)\\Windows Kits\\10\\Debuggers\\x64\\cdb.exe"
			],
			"env": {
				"_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
			}
		}
	}
}
```

**Enterprise configuration with proxy:**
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
				"_NT_SYMBOL_PATH": "SRV*C:\\LocalSymbols*http://internal-server;SRV*C:\\PublicSymbols*https://msdl.microsoft.com/download/symbols",
				"HTTP_PROXY": "http://proxy.company.com:8080"
			}
		}
	}
}
```

## Alternative: Install from MCP Registry

Some versions of Claude Desktop may support registry installation:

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

## Verification

1. Save your `claude_desktop_config.json` file
2. Restart Claude Desktop completely
3. Look for the mcp-windbg server in the server list (if visible)
4. Test with: "List available crash dumps"
5. Try: "Analyze crash dump at C:\\dumps\\crash.dmp"

## Troubleshooting

**uvx command not found:**
- Install uv: `pip install uv` or follow [installation guide](https://docs.astral.sh/uv/getting-started/installation/)
- Ensure uv is in your PATH

**Server not appearing:**
- Restart Claude Desktop completely
- Check Claude Desktop logs for errors
- Verify JSON syntax in `claude_desktop_config.json`
- Try manual installation: `uvx --from git+https://github.com/svnscha/mcp-windbg mcp-windbg --help`

**Symbol loading fails:**
- Check `_NT_SYMBOL_PATH` format
- Ensure network access to Microsoft symbol servers
- Test symbol path manually: `set _NT_SYMBOL_PATH=...` then run `cdb.exe`

**Connection errors:**
- Verify WinDbg/CDB is installed and accessible
- Check Windows permissions for debugging tools
- Try custom `--cdb-path` if using non-standard installation

## Reference

For more information about connecting local MCP servers to Claude Desktop, see:
[Model Context Protocol - Connect Local Servers](https://modelcontextprotocol.io/docs/develop/connect-local-servers)

## Next Steps

- [Getting Started](Getting-Started)
- [Usage Examples](Usage)
- [Troubleshooting](Troubleshooting)
- [Installation Overview](Installation)