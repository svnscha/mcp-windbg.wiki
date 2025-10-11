# Installation Configuration

After installing mcp-windbg, you need to configure VS Code to use it.

## Basic Configuration

Create a `.vscode/mcp.json` file in your workspace:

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

## Symbol Path Configuration

For proper crash analysis, configure your symbol path. You can do this in several ways:

### Option 1: Environment Variable in mcp.json (Recommended)
```json
"env": {
    "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
}
```

### Option 2: Command Line Argument
```json
"args": [
    "-m", "mcp_windbg",
    "--symbols-path", "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
]
```

### Option 3: System Environment Variable
Set `_NT_SYMBOL_PATH` system-wide in Windows:

1. Open System Properties → Environment Variables
2. Add `_NT_SYMBOL_PATH` with value: `SRV*C:\Symbols*https://msdl.microsoft.com/download/symbols`

### Custom Symbol Paths

You can include multiple symbol locations:

```json
"env": {
    "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols;C:\\MyProject\\Symbols;C:\\LocalSymbols"
}
```

## Configuration Scope

### Workspace Configuration (Recommended)

Place `mcp.json` in your workspace `.vscode` folder for project-specific settings.

**Advantages:**
- Different symbol paths per project
- Version control friendly
- Team-shared configuration

### Global Configuration

Edit your VS Code user settings to enable the server globally across all workspaces.

1. Open VS Code settings (`Ctrl+,`)
2. Search for "MCP"
3. Add server configuration in JSON settings

## Enabling MCP in VS Code

1. **Install GitHub Copilot** extension if not already installed
2. **Open VS Code settings** (`Ctrl+,`)
3. **Search for "MCP"**
4. **Enable "Model Context Protocol in Chat"**

## Verification

After configuration:

1. **Restart VS Code**
2. **Open a workspace** with the `mcp.json` configuration
3. **Open Copilot Chat**
4. **Test** by asking: "List available crash dumps"

## Next Steps

- [Advanced Configuration](Installation-Advanced-Configuration) for custom setups
- [Getting Started](Getting-Started) for your first analysis
- [Troubleshooting](Troubleshooting) if you encounter issues