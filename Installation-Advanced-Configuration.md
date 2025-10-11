# Advanced Installation Configuration

This guide covers advanced configuration options for power users and specific environments.

## Custom CDB Path

If CDB is not in your PATH or you want to use a specific version:

```json
{
    "servers": {
        "mcp_windbg": {
            "type": "stdio",
            "command": "python",
            "args": [
                "-m", "mcp_windbg",
                "--cdb-path", "C:\\Program Files (x86)\\Windows Kits\\10\\Debuggers\\x64\\cdb.exe"
            ],
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
            }
        }
    }
}
```

## Command Timeout

Adjust the timeout for long-running commands (default: 30 seconds):

```json
"args": [
    "-m", "mcp_windbg",
    "--timeout", "60"
]
```

**When to increase timeout:**
- Large crash dumps
- Complex symbol loading
- Slow network symbol downloads

## Verbose Logging

Enable detailed logging for troubleshooting:

```json
"args": [
    "-m", "mcp_windbg",
    "--verbose"
]
```

**Useful for:**
- Debugging configuration issues
- Understanding command execution
- Reporting bugs

## Complete Configuration Examples

### Advanced Configuration with Custom Paths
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

### Development Environment Configuration
```json
{
    "servers": {
        "mcp_windbg": {
            "type": "stdio",
            "command": "${workspaceFolder}/.venv/Scripts/python",
            "args": [
                "-m", "mcp_windbg",
                "--verbose"
            ],
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
            }
        }
    }
}
```

### Enterprise Environment Configuration
```json
{
    "servers": {
        "mcp_windbg": {
            "type": "stdio",
            "command": "python",
            "args": [
                "-m", "mcp_windbg",
                "--cdb-path", "C:\\Tools\\WinDbg\\cdb.exe",
                "--timeout", "120"
            ],
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*http://internal-symbol-server;SRV*C:\\PublicSymbols*https://msdl.microsoft.com/download/symbols"
            }
        }
    }
}
```

## Environment Variables

### Symbol Server Configuration

For enterprise environments with internal symbol servers:

```json
"env": {
    "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*http://your-symbol-server.company.com;SRV*C:\\PublicSymbols*https://msdl.microsoft.com/download/symbols",
    "_NT_SYMCACHE_PATH": "C:\\SymCache"
}
```

### Proxy Configuration

If behind a corporate proxy:

```json
"env": {
    "HTTP_PROXY": "http://proxy.company.com:8080",
    "HTTPS_PROXY": "http://proxy.company.com:8080"
}
```

## Multiple Server Configurations

You can configure multiple instances for different purposes:

```json
{
    "servers": {
        "mcp_windbg_dev": {
            "type": "stdio",
            "command": "${workspaceFolder}/.venv/Scripts/python",
            "args": ["-m", "mcp_windbg", "--verbose"],
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
            }
        },
        "mcp_windbg_production": {
            "type": "stdio",
            "command": "python",
            "args": [
                "-m", "mcp_windbg",
                "--timeout", "120"
            ],
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\ProdSymbols*http://prod-symbols.company.com"
            }
        }
    }
}
```

## Performance Tuning

### Symbol Cache Optimization

```json
"env": {
    "_NT_SYMBOL_PATH": "CACHE*C:\\FastSymCache;SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols",
    "_NT_SYMCACHE_PATH": "C:\\SymCache"
}
```

### Memory Settings

For large crash dumps, you might need to adjust Python memory settings:

```json
"args": [
    "-Xmx2g",
    "-m", "mcp_windbg",
    "--timeout", "180"
]
```

## Security Considerations

### Network Symbol Servers

When using network symbol servers:
- Use HTTPS when possible
- Validate SSL certificates
- Consider VPN requirements

### Local Symbol Storage

- Ensure adequate disk space for symbol cache
- Consider backup strategies for symbol collections
- Set appropriate file permissions

## Troubleshooting Advanced Configurations

### Debugging Configuration Issues

1. **Enable verbose logging** with `--verbose`
2. **Test CDB path** manually: `"C:\path\to\cdb.exe" -version`
3. **Verify symbol path** with WinDbg preview
4. **Check environment variables** in VS Code terminal

### Common Issues

**Timeout errors**: Increase `--timeout` value
**Symbol loading fails**: Check `_NT_SYMBOL_PATH` format
**CDB not found**: Verify `--cdb-path` points to correct executable
**Permission errors**: Run VS Code as administrator (if required)

## Next Steps

- [Getting Started](Getting-Started) for your first analysis
- [Troubleshooting](Troubleshooting) for common issues
- [Usage](Usage) for detailed usage examples