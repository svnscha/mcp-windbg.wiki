# Getting Started

Get up and running in 5 minutes.

## Requirements

**[See Prerequisites Guide](Installation-Prerequisites)** for complete setup including:
- Windows Debugging Tools (WinDbg/CDB)
- uv installation (recommended) or Python 3.10+
- VS Code with GitHub Copilot and MCP enabled

## Quick Setup

### 1. Install Prerequisites

Follow the **[Prerequisites Guide](Installation-Prerequisites)** to install:
- Windows Debugging Tools (WinDbg/CDB)
- uv (recommended) or Python 3.10+

### 2. Install the Server

**With uvx (Recommended):**
```bash
uvx --from git+https://github.com/svnscha/mcp-windbg mcp-windbg --help
```

**Alternative with pip:**
```bash
pip install git+https://github.com/svnscha/mcp-windbg
```

### 3. Configure VS Code

Create `.vscode/mcp.json` in your workspace:

**For uvx installation:**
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

**For pip installation:**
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
- "Break into the live target with CTRL+BREAK, then show all thread stacks"
- "List all crash dumps in C:\dumps\"

## Next Steps

- [Usage Examples](Usage) - Learn more commands
- [Tools Reference](Tools) - Complete tool documentation  
- [Troubleshooting](Troubleshooting) - Fix common issues