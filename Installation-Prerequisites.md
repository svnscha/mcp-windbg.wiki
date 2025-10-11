# Prerequisites

## Windows Debugging Tools

Install WinDbg/CDB (choose one):

**Option A: Microsoft Store (Recommended)**
```powershell
winget install 9PGJGD53TN86 --accept-source-agreements --accept-package-agreements
```

**Option B: Windows SDK**
Install [Debugging Tools for Windows](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) from the Windows SDK.

## Python

Python 3.10+ required. Check version:
```powershell
python --version
```

## VS Code (Recommended)

1. Install VS Code with GitHub Copilot extension
2. Enable MCP in settings:
   - Open settings (`Ctrl+,`)
   - Search "MCP"  
   - Enable "Model Context Protocol in Chat"

## Next Steps

- [Install from pip](Installation-From-Pip) (most users)
- [Install from source](Installation-From-Source) (developers)
- [Install from MCP Registry](Installation-From-MCP-Registry) (MCP clients)