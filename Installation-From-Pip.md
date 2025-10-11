# Installation from pip

The easiest way to install for most users.

## Step 1: Install the Package

```bash
pip install mcp-windbg
```

## Step 2: Verify Installation

```bash
python -m mcp_windbg --help
```

You should see the help output with available command-line options.

## Step 3: Set Up VS Code Integration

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

## Troubleshooting

### pip install fails
- Ensure you have Python 3.10+ installed
- Try upgrading pip: `python -m pip install --upgrade pip`
- Use a virtual environment if you have permission issues

### Command not found
- Make sure Python is in your PATH
- Try using `python -m pip` instead of just `pip`

## Next Steps

- [Configure your setup](Installation-Configuration)
- [Test your installation](Getting-Started)
- [Troubleshooting](Troubleshooting)