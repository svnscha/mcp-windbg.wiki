# Installation

This guide covers all the ways to install the MCP Server for WinDBG.

## Prerequisites

Before installing, ensure you have:

### Required
- **Windows operating system**
- **Python 3.10 or higher**
- **Debugging Tools for Windows** (part of [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/))

### Recommended
- **VS Code with GitHub Copilot** (for the best experience)
- **Model Context Protocol in Chat feature** enabled in Copilot

## Installation Methods

Choose the method that best fits your needs:

| Method | Best For | Difficulty |
|--------|----------|------------|
| [pip](#installation-from-pip) | Most users | Easy |
| [MCP Registry](#installation-from-mcp-registry) | MCP-aware clients | Easy |
| [From Source](#installation-from-source) | Developers, latest features | Medium |

---

## Installation from pip

The easiest way to install for most users.

### Step 1: Install the Package

```bash
pip install mcp-server-windbg
```

### Step 2: Verify Installation

```bash
python -m mcp_server_windbg --help
```

You should see the help output with available command-line options.

### Step 3: Set Up VS Code Integration

Create a `.vscode/mcp.json` file in your workspace:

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

---

## Installation from MCP Registry

> **Note**: This method depends on your MCP client supporting registry installation.

Some MCP-compatible tools can install servers directly from registries. Check your client's documentation for registry installation support.

---

## Installation from Source

Best for developers or if you need the latest features.

### Step 1: Clone the Repository

```bash
git clone https://github.com/svnscha/mcp-windbg.git
cd mcp-windbg
```

### Step 2: Create Virtual Environment

```bash
python -m venv .venv
.\.venv\Scripts\activate  # Windows
```

### Step 3: Install in Development Mode

```bash
pip install -e .
```

### Step 4: Install Test Dependencies (Optional)

```bash
pip install -e ".[test]"
```

### Step 5: Set Up VS Code Integration

Create a `.vscode/mcp.json` file in your workspace:

```json
{
    "servers": {
        "mcp_server_windbg": {
            "type": "stdio",
            "command": "${workspaceFolder}/.venv/Scripts/python",
            "args": ["-m", "mcp_server_windbg"],
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
            }
        }
    }
}
```

---

## Configuration Options

### Symbol Path Configuration

For proper crash analysis, configure your symbol path. You can do this in several ways:

#### Option 1: Environment Variable in mcp.json (Recommended)
```json
"env": {
    "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
}
```

#### Option 2: Command Line Argument
```json
"args": [
    "-m", "mcp_server_windbg",
    "--symbols-path", "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
]
```

#### Option 3: System Environment Variable
Set `_NT_SYMBOL_PATH` system-wide in Windows.

### Custom CDB Path

If CDB is not in your PATH, specify the custom path:

```json
"args": [
    "-m", "mcp_server_windbg",
    "--cdb-path", "C:\\path\\to\\cdb.exe"
]
```

### Command Timeout

Adjust the timeout for long-running commands (default: 30 seconds):

```json
"args": [
    "-m", "mcp_server_windbg",
    "--timeout", "60"
]
```

### Verbose Logging

Enable detailed logging for troubleshooting:

```json
"args": [
    "-m", "mcp_server_windbg",
    "--verbose"
]
```

## Complete Configuration Examples

### Basic Configuration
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

### Advanced Configuration with Custom Paths
```json
{
    "servers": {
        "mcp_server_windbg": {
            "type": "stdio",
            "command": "python",
            "args": [
                "-m", "mcp_server_windbg",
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
        "mcp_server_windbg": {
            "type": "stdio",
            "command": "${workspaceFolder}/.venv/Scripts/python",
            "args": [
                "-m", "mcp_server_windbg",
                "--verbose"
            ],
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
            }
        }
    }
}
```

## Global vs Workspace Configuration

### Workspace Configuration (Recommended)
Place `mcp.json` in your workspace `.vscode` folder for project-specific settings.

### Global Configuration
Edit your VS Code user settings to enable the server globally across all workspaces.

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