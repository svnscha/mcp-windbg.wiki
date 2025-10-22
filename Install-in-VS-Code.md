# Install in VS Code

Install and configure mcp-windbg for GitHub Copilot in Visual Studio Code with MCP support.

## Prerequisites

**[See Prerequisites Guide](Installation-Prerequisites)** for complete setup including:
- uv installation (recommended) or Python + pip
- Windows Debugging Tools (WinDbg/CDB) 
- VS Code with GitHub Copilot and MCP enabled

## Installation with uvx (Recommended)

The fastest and most reliable way to install mcp-windbg with VS Code.

### Configuration

Create `.vscode/mcp.json` in your workspace:

```json
{
    "servers": {
        "mcp_windbg": {
            "type": "stdio",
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

### Enable MCP in VS Code

1. Open VS Code settings (`Ctrl+,`)
2. Search "MCP"
3. Enable "Model Context Protocol in Chat"
4. Restart VS Code

## Advanced Configuration

### Custom Symbol Paths
```json
{
    "servers": {
        "mcp_windbg": {
            "type": "stdio",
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

### Custom CDB Path
```json
{
    "servers": {
        "mcp_windbg": {
            "type": "stdio",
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

## Alternative Installation Methods

### Install with Pip
```bash
pip install git+https://github.com/svnscha/mcp-windbg
```

**Configuration:**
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

### Install from Source (Development)
```bash
git clone https://github.com/svnscha/mcp-windbg.git
cd mcp-windbg
python -m venv .venv
.\.venv\Scripts\activate
pip install -e .
```

**Configuration:**
```json
{
    "servers": {
        "mcp_windbg": {
            "type": "stdio",
            "command": "${workspaceFolder}/.venv/Scripts/python",
            "args": ["-m", "mcp_windbg"],
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
            }
        }
    }
}
```

## Verification

1. Restart VS Code
2. Open workspace with `mcp.json`
3. Test in Copilot Chat: "List available crash dumps"
4. Try: "Analyze crash dump at C:\\dumps\\crash.dmp"

## Troubleshooting

**uvx command not found:**
- Install uv: Follow [Prerequisites Guide](Installation-Prerequisites)
- Use pip installation as alternative

**Server not starting:**
- Check command path in `mcp.json`
- Verify installation: `uvx --from git+https://github.com/svnscha/mcp-windbg mcp-windbg --help`
- Check VS Code output panel for MCP errors

**Symbol loading fails:**
- Verify `_NT_SYMBOL_PATH` format
- Test symbol path: `set _NT_SYMBOL_PATH=...` then `cdb.exe`
- Check network access to symbol servers

**Timeout errors:**
- Add `--timeout 60` to args in `mcp.json`
- Check if crash dumps are very large
- Verify CDB is responsive

## Next Steps

- [Getting Started](Getting-Started)
- [Usage Examples](Usage)
- [Troubleshooting](Troubleshooting)