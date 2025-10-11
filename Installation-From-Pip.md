# Installation from pip

## Install

```bash
pip install mcp-windbg
```

## Verify

```bash
python -m mcp_windbg --help
```

## VS Code Setup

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

## Troubleshooting

**pip install fails:** Upgrade pip with `python -m pip install --upgrade pip`

**Command not found:** Ensure Python is in PATH

## Next Steps

- [Configuration Guide](Installation-Configuration)
- [Getting Started](Getting-Started)  
- [Troubleshooting](Troubleshooting)