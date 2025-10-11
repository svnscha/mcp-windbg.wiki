# Installation

This guide covers all the ways to install the MCP Server for WinDbg.

## Prerequisites

Before installing, ensure you have:

### Required
- **Windows operating system**
- **Python 3.10 or higher**
- **WinDbg or Debugging Tools for Windows** - See [Prerequisites Setup](Installation-Prerequisites)

### Recommended
- **VS Code with GitHub Copilot** (for the best experience)
- **Model Context Protocol in Chat feature** enabled in Copilot

## Installation Methods

Choose the method that best fits your needs:

| Method | Best For | Difficulty |
|--------|----------|------------|
| [pip](Installation-From-Pip) | Most users | Easy |
| [MCP Registry](Installation-From-MCP-Registry) | MCP-aware clients | Easy |
| [From Source](Installation-From-Source) | Developers, latest features | Medium |

## Configuration

After installation, you'll need to configure VS Code integration:

- [Basic Configuration](Installation-Configuration) - Standard setup for most users
- [Advanced Configuration](Installation-Advanced-Configuration) - Custom paths, timeouts, and logging

## Verification

After installation and configuration:

1. **Restart VS Code**
2. **Open a workspace** with the `mcp.json` configuration
3. **Enable MCP in Chat** in Copilot settings
4. **Test the integration** by asking Copilot to list available crash dumps

## Next Steps

- **Quick test**: [Getting Started Guide](Getting-Started)
- **Learn usage**: [Usage Documentation](Usage)
- **Troubleshooting**: [Troubleshooting Guide](Troubleshooting)