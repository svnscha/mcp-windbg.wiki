# Advanced Configuration

## Custom CDB Path

```json
{
    "servers": {
        "mcp_windbg": {
            "args": [
                "-m", "mcp_windbg",
                "--cdb-path", "C:\\Program Files (x86)\\Windows Kits\\10\\Debuggers\\x64\\cdb.exe"
            ]
        }
    }
}
```

## Options

**Timeout (default 30s):**
```json
"args": ["-m", "mcp_windbg", "--timeout", "60"]
```

**Verbose logging:**
```json
"args": ["-m", "mcp_windbg", "--verbose"]
```

## Example Configurations

**Full setup:**
```json
{
    "servers": {
        "mcp_windbg": {
            "type": "stdio",
            "command": "python",
            "args": [
                "-m", "mcp_windbg",
                "--cdb-path", "C:\\Program Files (x86)\\Windows Kits\\10\\Debuggers\\x64\\cdb.exe",
                "--timeout", "60",
                "--verbose"
            ],
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols;C:\\MyProject\\Symbols"
            }
        }
    }
}
```

**Enterprise with proxy:**
```json
"env": {
    "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*http://internal-server;SRV*C:\\PublicSymbols*https://msdl.microsoft.com/download/symbols",
    "HTTP_PROXY": "http://proxy.company.com:8080"
}
```

**Multiple servers:**
```json
{
    "servers": {
        "mcp_windbg_dev": {
            "command": "${workspaceFolder}/.venv/Scripts/python",
            "args": ["-m", "mcp_windbg", "--verbose"]
        },
        "mcp_windbg_prod": {
            "command": "python", 
            "args": ["-m", "mcp_windbg", "--timeout", "120"]
        }
    }
}
```

## Troubleshooting

- **Timeout errors:** Increase `--timeout`
- **Symbol loading fails:** Check `_NT_SYMBOL_PATH` format
- **CDB not found:** Verify `--cdb-path`

## Next Steps

- [Getting Started](Getting-Started)
- [Usage Examples](Usage)
- [Troubleshooting](Troubleshooting)