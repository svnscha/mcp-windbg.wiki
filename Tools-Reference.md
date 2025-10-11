# Tools Reference

Complete reference for all tools provided by the MCP Server for WinDBG.

## Overview

The server provides six main tools for crash dump analysis and remote debugging:

| Tool | Purpose | Use Case |
|------|---------|----------|
| [`list_windbg_dumps`](#list_windbg_dumps) | List crash dump files | Discovery and batch analysis |
| [`open_windbg_dump`](#open_windbg_dump) | Analyze crash dumps | Initial crash dump analysis |
| [`close_windbg_dump`](#close_windbg_dump) | Cleanup dump sessions | Resource management |
| [`open_windbg_remote`](#open_windbg_remote) | Connect to remote debugging | Live debugging sessions |
| [`close_windbg_remote`](#close_windbg_remote) | Cleanup remote sessions | Resource management |
| [`run_windbg_cmd`](#run_windbg_cmd) | Execute WinDBG commands | Custom analysis and investigation |

---

## list_windbg_dumps

Lists Windows crash dump files in a specified directory.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `directory_path` | string | No | Directory path to search. If not specified, uses configured dump path from registry |
| `recursive` | boolean | No | Whether to search recursively in subdirectories (default: false) |

### Examples

#### Basic directory listing
```
List all crash dumps in C:\Dumps\
```

#### Recursive search
```
Find all crash dumps in C:\Projects\ including subdirectories
```

### Output

Returns a list of .dmp files with their paths and basic file information.

---

## open_windbg_dump

Analyzes a Windows crash dump file using common WinDBG commands.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `dump_path` | string | Yes | Path to the Windows crash dump file |
| `include_stack_trace` | boolean | Yes | Whether to include stack traces in the analysis |
| `include_modules` | boolean | Yes | Whether to include loaded module information |
| `include_threads` | boolean | Yes | Whether to include thread information |

### Examples

#### Full analysis
```
Analyze the crash dump at C:\dumps\app.dmp with full details including stack trace, modules, and threads
```

#### Quick triage
```
Do a quick analysis of C:\dumps\app.dmp without detailed module and thread information
```

### Output

Automatically executes `!analyze -v` and includes:
- Exception information
- Faulting instruction
- Stack trace (if requested)
- Module information (if requested)
- Thread information (if requested)

### Notes

- The tool automatically runs comprehensive analysis commands
- Symbol information is used if properly configured
- Large dumps may take longer to analyze

---

## close_windbg_dump

Unloads a crash dump and releases resources.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `dump_path` | string | Yes | Path to the Windows crash dump file to unload |

### Examples

#### Close specific dump session
```
Close the crash dump session for C:\dumps\app.dmp
```

### Notes

- Always close dump sessions when finished to free memory
- Required for proper resource management
- Safe to call even if session is already closed

---

## open_windbg_remote

Connects to a remote debugging session using WinDBG/CDB.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `connection_string` | string | Yes | Remote connection string (e.g., 'tcp:Port=5005,Server=192.168.0.100') |
| `include_stack_trace` | boolean | No | Whether to include stack traces in the analysis (default: false) |
| `include_modules` | boolean | No | Whether to include loaded module information (default: false) |
| `include_threads` | boolean | No | Whether to include thread information (default: false) |

### Connection String Formats

| Format | Example | Description |
|--------|---------|-------------|
| TCP | `tcp:Port=5005,Server=192.168.0.100` | Connect via TCP |
| Named Pipe | `npipe:Pipe=MyPipe,Server=MyServer` | Connect via named pipe |
| COM Port | `com:Port=COM1,Baud=115200` | Connect via serial port |

### Examples

#### Basic TCP connection
```
Connect to remote debugging session at tcp:Port=5005,Server=192.168.0.100
```

#### Full analysis connection
```
Connect to tcp:Port=5005,Server=192.168.0.100 and include stack traces, modules, and thread information
```

### Output

Provides initial connection status and optionally includes:
- Current register state
- Stack trace
- Module information
- Thread listing

---

## close_windbg_remote

Closes a remote debugging connection and releases resources.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `connection_string` | string | Yes | Remote connection string to close |

### Examples

#### Close TCP connection
```
Close the remote debugging connection to tcp:Port=5005,Server=192.168.0.100
```

### Notes

- Always close remote sessions when finished
- Properly disconnects from the target
- Safe to call even if connection is already closed

---

## run_windbg_cmd

Executes a specific WinDBG command on either a loaded crash dump or active remote session.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `command` | string | Yes | WinDBG command to execute |
| `dump_path` | string | No | Path to crash dump (use OR connection_string) |
| `connection_string` | string | No | Remote connection string (use OR dump_path) |

### Examples

#### Stack trace analysis
```
Execute the command "k" on crash dump C:\dumps\app.dmp
```

#### Memory examination
```
Run "db 0x12345678 L100" on the remote session tcp:Port=5005,Server=192.168.0.100
```

#### Advanced analysis
```
Execute "!heap -p -a 0xABCD1234" to analyze heap corruption
```

### Common Commands

#### Stack and Execution Context
| Command | Description |
|---------|-------------|
| `k` | Display stack trace |
| `kv` | Display stack trace with FPO info |
| `kb` | Display stack trace with first 3 parameters |
| `~*k` | Display stack traces for all threads |
| `.ecxr` | Set context to exception record |

#### Memory Analysis
| Command | Description |
|---------|-------------|
| `db <address>` | Display bytes at address |
| `dw <address>` | Display words at address |
| `dd <address>` | Display dwords at address |
| `dp <address>` | Display pointers at address |
| `!address <address>` | Show memory region info |

#### Heap Analysis
| Command | Description |
|---------|-------------|
| `!heap -p -a <address>` | Analyze heap address |
| `!heap -stat` | Heap statistics |
| `!heap -flt s <size>` | Find heap blocks of size |

#### Thread Analysis
| Command | Description |
|---------|-------------|
| `~` | List all threads |
| `~*k` | Stack trace for all threads |
| `!runaway` | Thread CPU usage |
| `!locks` | Display lock information |

#### Module Analysis
| Command | Description |
|---------|-------------|
| `lm` | List loaded modules |
| `lmv` | List modules with version info |
| `!lmi <module>` | Detailed module info |

---

## Analysis Examples

### Crash Dump Analysis Examples

#### Initial Triage
```
# Get basic crash information
Analyze C:\dumps\app.dmp and tell me what type of crash this is

# Follow up with stack analysis
Execute "k" and explain the call sequence that led to the crash

# Examine the faulting instruction
Run ".ecxr" followed by "u" to see the disassembly around the crash
```

#### Memory Corruption Investigation
```
# Check heap state
Execute "!heap -p -a 0x12345678" and analyze for corruption

# Examine surrounding memory
Run "db 0x12345678-0x100 L200" to see memory around the address

# Look for patterns
Execute "!address 0x12345678" to understand the memory region
```

#### Parameter Analysis
```
# Examine stack frame parameters
Execute "kv" to see parameters passed to functions

# Analyze specific parameters
Run "dt MyStruct 0x12345678" to examine structure contents

# Check for null pointers
Execute "dp esp L10" to examine stack values
```

### Remote Debugging Examples

#### Performance Analysis
```
# Check thread timing
Execute "!runaway" to see thread CPU usage

# Analyze all threads
Run "~*k" to see what all threads are doing

# Look for deadlocks
Execute "!locks" to check synchronization objects
```

#### Live Memory Analysis
```
# Set breakpoint and continue
Execute "bp MyFunction" followed by "g"

# Examine live state when hit
Run "r" to see current registers

# Single step through code
Execute "t" to trace execution step by step
```

#### Hang Investigation
```
# Check all thread states
Execute "~*k" to see where all threads are blocked

# Look for waits
Run "!handle 0 f" to see all handles and their states

# Analyze synchronization
Execute "!cs -l" to check critical sections
```

## Error Handling

### Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| "CDB executable not found" | CDB not in PATH | Set `--cdb-path` or install Debugging Tools |
| "Dump file not found" | Invalid path | Verify file path and permissions |
| "Symbol loading failed" | Missing symbols | Configure `_NT_SYMBOL_PATH` |
| "Connection failed" | Network/target issues | Check connection string and target status |
| "Command timeout" | Long-running operation | Increase `--timeout` value |

### Best Practices

1. **Always close sessions** when finished
2. **Configure symbols** for meaningful analysis
3. **Use appropriate timeouts** for complex operations
4. **Verify paths and connections** before starting analysis
5. **Check tool output** for errors before proceeding

## Next Steps

- **Learn usage patterns**: [Usage Guide](Usage)
- **Troubleshoot issues**: [Troubleshooting](Troubleshooting)
- **See examples in action**: [Getting Started](Getting-Started)