# Use in VS Code

For GitHub Copilot in Visual Studio Code with MCP support.

### Prerequisites

**📋 [See Prerequisites Guide](Installation-Prerequisites)** for complete setup including:
- uv installation (recommended) or Python + pip
- Windows Debugging Tools (WinDbg/CDB) 
- VS Code with GitHub Copilot and MCP enabled

## Install with uvx (Recommended)

The fastest and most reliable way to use mcp-windbg with VS Code.

### VS Code Setup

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

### Advanced Configuration

**Custom symbol paths:**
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

**With custom CDB path:**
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

## Alternative: Install from Pip

Traditional installation method using pip.

### Installation

```bash
pip install mcp-windbg
```

### Verify Installation

```bash
python -m mcp_windbg --help
```

### VS Code Setup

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

### Troubleshooting

**pip install fails:** Upgrade pip with `python -m pip install --upgrade pip`

**Command not found:** Ensure Python is in PATH

## Alternative: Install from Source

For developers or access to latest features.

### Installation

```bash
git clone https://github.com/svnscha/mcp-windbg.git
cd mcp-windbg
python -m venv .venv
.\.venv\Scripts\activate
pip install -e .
```

### VS Code Setup

Create `.vscode/mcp.json`:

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

### Development Setup

**Install with test dependencies:**
```bash
pip install -e ".[test]"
```

**Run tests:**
```bash
python -m pytest src/mcp_windbg/tests/ -v
```

**Build distribution:**
```bash
python -m build
```

**Enable verbose logging:**
Add `--verbose` to args in `mcp.json`

## Verification

1. Restart VS Code
2. Open workspace with `mcp.json`
3. Test in Copilot Chat: "List available crash dumps"
4. Try: "Analyze crash dump at C:\\dumps\\crash.dmp"

## Troubleshooting

**Server not starting:**
- Check Python path in `mcp.json`
- Verify `mcp-windbg` is installed: `pip list | findstr mcp-windbg`
- Check VS Code output panel for MCP errors

**Symbol loading fails:**
- Verify `_NT_SYMBOL_PATH` format
- Test symbol path: `set _NT_SYMBOL_PATH=...` then `cdb.exe`
- Check network access to symbol servers

**Timeout errors:**
- Increase `--timeout` value
- Check if crash dumps are very large
- Verify CDB is responsive

## Next Steps

- [Configuration Guide](Installation-Configuration)
- [Advanced Configuration](Installation-Advanced-Configuration)
- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)
- [Installation Overview](Installation)