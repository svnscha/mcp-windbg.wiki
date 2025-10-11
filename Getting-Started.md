# Getting Started

Welcome! This guide will get you up and running with the MCP Server for WinDBG in just a few minutes.

## Quick Start Checklist

- [ ] **Prerequisites**: Windows with WinDbg (Microsoft Store) or Debugging Tools for Windows installed
- [ ] **Python**: Python 3.10 or higher
- [ ] **LLM Client**: VS Code with Copilot (recommended) or another MCP-compatible client
- [ ] **Installation**: Install via pip, MCP registry, or from source
- [ ] **Configuration**: Set up VS Code integration
- [ ] **Test**: Analyze your first crash dump

## TL;DR - 5 Minute Setup

### 1. Install Prerequisites

You need WinDbg/CDB for crash dump analysis. Choose one of these options:

**Option A: WinDbg from Microsoft Store (Recommended)**
```powershell
winget install 9PGJGD53TN86 --accept-source-agreements --accept-package-agreements
```

**Option B: Debugging Tools for Windows (Traditional)**
Install the [Debugging Tools for Windows](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) (part of Windows SDK).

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

1. Open VS Code settings
2. Search for "MCP"
3. Enable "Model Context Protocol in Chat"

### 5. Start Using

Open Copilot Chat and try:
> "Analyze the crash dump at C:\path\to\dump.dmp"

## What's Next?

- **New to crash dump analysis?** → Check out [Usage Examples](Usage#examples)
- **Want to understand all features?** → Read the [Tools Reference](Tools-Reference)
- **Having issues?** → See [Troubleshooting](Troubleshooting)
- **Want to customize installation?** → See [Installation Options](Installation)

## Example Use Cases

### Crash Dump Analysis
- **First triage**: "Analyze this crash dump and tell me what caused it"
- **Deep dive**: "Show me the call stack with `k` and explain what might be causing this access violation"
- **Memory analysis**: "Examine frame 3 and analyze the parameters passed to this function"

### Remote Debugging
- **Live debugging**: "Connect to tcp:Port=5005,Server=192.168.0.100 and show me the current thread state"
- **Performance analysis**: "Check for timing issues in the thread pool with `!runaway` and `!threads`"
- **Hang analysis**: "Show me all threads with `~*k` and identify which one is causing the hang"

Ready to dive deeper? Continue to the [Installation Guide](Installation) for more detailed setup options.