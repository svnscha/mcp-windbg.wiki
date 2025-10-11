# Installation from Source

Best for developers or if you need the latest features.

## Step 1: Clone the Repository

```bash
git clone https://github.com/svnscha/mcp-windbg.git
cd mcp-windbg
```

## Step 2: Create Virtual Environment

```bash
python -m venv .venv
.\.venv\Scripts\activate  # Windows
```

## Step 3: Install in Development Mode

```bash
pip install -e .
```

## Step 4: Install Test Dependencies (Optional)

For running tests and development:

```bash
pip install -e ".[test]"
```

## Step 5: Set Up VS Code Integration

Create a `.vscode/mcp.json` file in your workspace:

```json
{
    "servers": {
        "mcp_windbg": {
            "type": "stdio",
            "command": "${workspaceFolder}/.venv/Scripts/python",
            "args": ["-m", "mcp_windbg"],
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
            }
        }
    }
}
```

## Development Workflow

### Running Tests

```bash
# Activate virtual environment
.\.venv\Scripts\activate

# Run all tests
python -m pytest src/mcp_windbg/tests/ -v

# Run specific test
python -m pytest src/mcp_windbg/tests/test_cdb.py -v
```

### Code Style

The project uses standard Python formatting tools. Install development dependencies:

```bash
pip install -e ".[dev]"
```

### Building Distribution

```bash
# Build wheel and source distribution
python -m build

# Check distribution
twine check dist/*
```

## Development Configuration

For development, you might want more verbose logging:

```json
{
    "servers": {
        "mcp_windbg": {
            "type": "stdio",
            "command": "${workspaceFolder}/.venv/Scripts/python",
            "args": [
                "-m", "mcp_windbg",
                "--verbose"
            ],
            "env": {
                "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
            }
        }
    }
}
```

## Next Steps

- [Configure your setup](Installation-Configuration)
- [Test your installation](Getting-Started)
- [Contributing guidelines](Contributing)