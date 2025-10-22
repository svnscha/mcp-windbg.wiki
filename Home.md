# MCP Server for WinDbg

An MCP server that integrates [CDB](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/opening-a-crash-dump-file-using-cdb) with AI models for Windows crash dump analysis and remote debugging.

## Overview

This tool enables AI models to execute WinDbg commands for crash analysis and live debugging sessions. It's a Python wrapper around CDB that bridges AI with Windows debugging tools.

## Documentation

- **[Getting Started](Getting-Started)** - Quick setup guide
- **[Installation](Installation)** - Install via pip, MCP registry, or source
- **[Usage](Usage)** - VS Code integration and examples  
- **[Tools](Tools)** - Command reference
- **[Troubleshooting](Troubleshooting)** - Common issues and fixes

## Quick Start

1. Install: `uvx --from git+https://github.com/svnscha/mcp-windbg mcp-windbg`
2. Configure VS Code: Create `.vscode/mcp.json` with uvx command
3. Enable MCP in Copilot
4. Ask: "Analyze the crash dump at C:\path\to\dump.dmp"

**Need Help?** [Troubleshooting](Troubleshooting) | [GitHub Issues](https://github.com/svnscha/mcp-windbg/issues)
