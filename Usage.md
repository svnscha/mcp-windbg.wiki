# Usage

This guide covers how to use the MCP Server for WinDBG with various clients and scenarios.

## Overview

The MCP Server for WinDBG can be used with any MCP-compatible client. The most common and recommended setup is VS Code with GitHub Copilot.

## VS Code Integration

### Prerequisites
- VS Code installed
- GitHub Copilot extension installed and active
- Model Context Protocol in Chat feature enabled

### Setup

1. **Configure the server** in your workspace by creating `.vscode/mcp.json`:

```json
{
    "servers": {
        "mcp_server_windbg": {
            "type": "stdio",
            "command": "python",
            "args": ["-m", "mcp_server_windbg"],
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
            }
        }
    }
}
```

2. **Enable MCP in Copilot**:
   - Open VS Code settings (Ctrl+,)
   - Search for "Model Context Protocol"
   - Enable "Model Context Protocol in Chat"

3. **Restart VS Code** to load the configuration

### Verification

Once configured, you should see the MCP server available in Copilot's interface:

![VS Code Integration](../images/vscode-integration.png)

The WinDBG analysis tools will appear in Copilot's available tools.

## Basic Usage Patterns

### Starting a Session

#### For Crash Dump Analysis
```
@copilot Analyze the crash dump at C:\dumps\app.dmp
```

#### For Remote Debugging
```
@copilot Connect to the remote debugging session at tcp:Port=5005,Server=192.168.0.100
```

#### For Directory Analysis
```
@copilot List and analyze all crash dumps in C:\dumps\
```

### Natural Language Queries

The power of this tool comes from natural language interaction:

#### Crash Dump Examples
- "Show me the call stack and explain what might be causing this access violation"
- "Execute `!peb` and tell me if there are any environment variables that might affect this crash"
- "Examine frame 3 and analyze the parameters passed to this function"
- "Use `dx -r2` on this object and explain its state"
- "Analyze this heap address with `!heap -p -a 0xABCD1234` and check for buffer overflow"
- "Run `.ecxr` followed by `k` and explain the exception's root cause"

#### Remote Debugging Examples
- "Show me the current thread state and check for deadlocks"
- "Set a breakpoint on function XYZ and continue execution"
- "Check for timing issues in the thread pool with `!runaway` and `!threads`"
- "Examine memory around this address with `db/dw/dd` to identify corruption patterns"
- "Show me all threads with `~*k` and identify which one is causing the hang"

## Command Line Usage

### Starting the Server Manually

If you need to run the server outside of VS Code integration:

```bash
python -m mcp_server_windbg
```

### Command Line Options

```bash
python -m mcp_server_windbg [options]
```

Available options:

| Option | Description | Example |
|--------|-------------|---------|
| `--cdb-path` | Custom path to cdb.exe | `--cdb-path "C:\Tools\cdb.exe"` |
| `--symbols-path` | Custom symbols path | `--symbols-path "SRV*C:\Symbols*https://..."` |
| `--timeout` | Command timeout in seconds | `--timeout 60` |
| `--verbose` | Enable verbose output | `--verbose` |

### Example with Options

```bash
python -m mcp_server_windbg --cdb-path "C:\WinDbg\cdb.exe" --timeout 60 --verbose
```

## Integration with Other MCP Clients

### Claude Desktop

If using Claude Desktop with MCP support:

1. Add the server configuration to Claude's MCP settings
2. The exact configuration depends on Claude Desktop's MCP implementation

### Custom MCP Clients

For custom implementations, connect via stdio to:

```bash
python -m mcp_server_windbg
```

The server implements the standard MCP protocol.

## Workflow Examples

### Crash Dump Triage Workflow

1. **List available dumps**:
   ```
   List all crash dumps in C:\Dumps\ and give me a summary
   ```

2. **Initial analysis**:
   ```
   Analyze dump C:\Dumps\app_crash_001.dmp and tell me the crash type
   ```

3. **Deep dive**:
   ```
   Show me the stack trace and examine the top 3 stack frames in detail
   ```

4. **Root cause investigation**:
   ```
   Check the heap state around the crashing address and look for corruption
   ```

### Remote Debugging Workflow

1. **Connect to target**:
   ```
   Connect to tcp:Port=5005,Server=192.168.0.100
   ```

2. **Initial assessment**:
   ```
   Show me the current state - registers, stack, and thread information
   ```

3. **Thread analysis**:
   ```
   List all threads and their current state, identify any that look suspicious
   ```

4. **Memory investigation**:
   ```
   Examine the heap and look for any corruption or unusual patterns
   ```

### Automated Analysis Workflow

For batch processing multiple dumps:

1. **Directory scan**:
   ```
   Scan C:\CrashDumps\ and categorize all dumps by crash type
   ```

2. **Pattern analysis**:
   ```
   Look for common patterns across these crashes - same modules, similar stack traces, etc.
   ```

3. **Prioritization**:
   ```
   Rank these crashes by severity and likelihood of being the same root cause
   ```

## Best Practices

### Symbol Configuration

- **Always configure symbols** for meaningful analysis
- **Use Microsoft's symbol server** as a minimum: `SRV*C:\Symbols*https://msdl.microsoft.com/download/symbols`
- **Add private symbols** if analyzing your own applications

### Performance Tips

- **Set appropriate timeouts** for complex analysis operations
- **Close sessions** when done to free resources
- **Use specific commands** rather than broad analysis when you know what you're looking for

### Security Considerations

- **Be careful with remote debugging** - ensure secure network connections
- **Limit access** to crash dumps containing sensitive information
- **Use appropriate authentication** for remote debugging sessions

## Troubleshooting Usage Issues

Common issues during usage:

| Issue | Solution |
|-------|----------|
| Tools not appearing in Copilot | Verify MCP is enabled, restart VS Code |
| CDB not found | Check installation, set `--cdb-path` |
| Symbol loading fails | Verify symbol path configuration |
| Timeouts on complex operations | Increase `--timeout` value |

For detailed troubleshooting, see the [Troubleshooting Guide](Troubleshooting).

## Advanced Usage

### Custom Debugger Commands

You can execute any WinDBG command:

```
Execute the command "!address -summary" and explain the memory layout
```

### Script Integration

The server can be integrated into larger debugging workflows and scripts by connecting to it programmatically via the MCP protocol.

### Multi-Session Management

- Each crash dump or remote session is managed independently
- You can have multiple sessions open simultaneously
- Remember to close sessions when finished to free resources

## Next Steps

- **Learn about all available tools**: [Tools Reference](Tools-Reference)
- **Troubleshoot issues**: [Troubleshooting Guide](Troubleshooting)
- **Advanced configuration**: [Installation Guide](Installation)