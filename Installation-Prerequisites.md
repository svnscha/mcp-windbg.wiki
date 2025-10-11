# Installation Prerequisites

Before installing mcp-windbg, you need to set up the required dependencies.

## Windows Debugging Tools

You need WinDbg/CDB for crash dump analysis. Choose one of these options:

### Option A: WinDbg from Microsoft Store (Recommended)

The easiest and most up-to-date way to get WinDbg:

```powershell
winget install 9PGJGD53TN86 --accept-source-agreements --accept-package-agreements
```

**Advantages:**
- Single command installation
- Automatic updates
- No need to download the full Windows SDK
- Same version used in CI/testing

### Option B: Debugging Tools for Windows (Traditional)

Install the [Debugging Tools for Windows](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) as part of the Windows SDK.

**Advantages:**
- More control over installation location
- Includes additional debugging tools
- Familiar to Windows developers

## Python Requirements

- **Python 3.10 or higher** is required
- Verify your Python version:
  ```powershell
  python --version
  ```

## VS Code Setup (Recommended)

For the best experience, we recommend:

1. **VS Code** with **GitHub Copilot** extension
2. **Model Context Protocol in Chat** feature enabled

### Enable MCP in Copilot

1. Open VS Code settings (`Ctrl+,`)
2. Search for "MCP"
3. Enable "Model Context Protocol in Chat"

## Next Steps

After setting up prerequisites, choose your installation method:
- [Install from pip](Installation-From-Pip) (most users)
- [Install from source](Installation-From-Source) (developers)
- [Install from MCP Registry](Installation-From-MCP-Registry) (MCP clients)