# Installation from Source

For developers or latest features.

## Install

```bash
git clone https://github.com/svnscha/mcp-windbg.git
cd mcp-windbg
python -m venv .venv
.\.venv\Scripts\activate
pip install -e .
```

## VS Code Setup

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

## Development

**Tests:** `pip install -e ".[test]"` then `python -m pytest src/mcp_windbg/tests/ -v`

**Build:** `python -m build`

**Verbose logging:** Add `--verbose` to args in `mcp.json`

## Next Steps

- [Configuration](Installation-Configuration)
- [Getting Started](Getting-Started)