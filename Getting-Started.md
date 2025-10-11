# Getting Started

Get up and running in 5 minutes.

## Requirements

- Windows with WinDbg or Debugging Tools for Windows
- Python 3.10+
- VS Code with GitHub Copilot

## Quick Setup

### 1. Install WinDbg

```powershell
winget install 9PGJGD53TN86 --accept-source-agreements --accept-package-agreements
```

Or install [Debugging Tools for Windows](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) from the Windows SDK.

### 2. Install the Server

```bash
pip install mcp-windbg
```

### 3. Configure VS Code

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

### 4. Enable MCP in Copilot

1. Open VS Code settings (`Ctrl+,`)
2. Search for "MCP" 
3. Enable "Model Context Protocol in Chat"

### 5. Test

Open Copilot Chat and ask:
> "Analyze the crash dump at C:\path\to\dump.dmp"

## Example Commands

- "Analyze this crash dump and tell me what caused it"
- "Show me the call stack with `k` command"
- "Connect to tcp:Port=5005,Server=192.168.0.100"
- "List all crash dumps in C:\dumps\"

## Next Steps

- [Usage Examples](Usage) - Learn more commands
- [Tools Reference](Tools) - Complete tool documentation  
- [Troubleshooting](Troubleshooting) - Fix common issues