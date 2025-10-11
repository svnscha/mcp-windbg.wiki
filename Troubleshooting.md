# Troubleshooting

Common issues and solutions when using the MCP Server for WinDBG.

## Installation Issues

### CDB Not Found

**Problem**: `CDB executable not found` error when starting the server.

**Solutions**:

1. **Verify CDB Installation**:
   ```bash
   # Check if CDB is in PATH
   where cdb
   ```

2. **Install Debugging Tools for Windows**:
   - Download [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/)
   - During installation, select "Debugging Tools for Windows"

3. **Specify Custom CDB Path**:
   ```json
   {
       "servers": {
           "mcp_server_windbg": {
               "args": [
                   "-m", "mcp_server_windbg",
                   "--cdb-path", "C:\\Program Files (x86)\\Windows Kits\\10\\Debuggers\\x64\\cdb.exe"
               ]
           }
       }
   }
   ```

4. **Common CDB Locations**:
   - `C:\Program Files (x86)\Windows Kits\10\Debuggers\x64\cdb.exe`
   - `C:\Program Files (x86)\Windows Kits\10\Debuggers\x86\cdb.exe`
   - `C:\WinDDK\<version>\Debuggers\cdb.exe`

### Python Module Not Found

**Problem**: `No module named 'mcp_server_windbg'` error.

**Solutions**:

1. **Verify Installation**:
   ```bash
   pip list | findstr mcp-server-windbg
   ```

2. **Reinstall Package**:
   ```bash
   pip uninstall mcp-server-windbg
   pip install mcp-server-windbg
   ```

3. **Check Python Path in Configuration**:
   - Ensure the `command` in `mcp.json` points to the correct Python executable
   - For virtual environments, use the full path to the venv Python

### Virtual Environment Issues

**Problem**: Server not found when using virtual environments.

**Solutions**:

1. **Use Full Python Path**:
   ```json
   {
       "servers": {
           "mcp_server_windbg": {
               "command": "${workspaceFolder}/.venv/Scripts/python"
           }
       }
   }
   ```

2. **Activate Virtual Environment**:
   ```bash
   .\.venv\Scripts\activate
   pip install mcp-server-windbg
   ```

## Configuration Issues

### VS Code MCP Not Working

**Problem**: Tools don't appear in Copilot or MCP integration fails.

**Solutions**:

1. **Enable MCP in Copilot**:
   - Open VS Code settings (Ctrl+,)
   - Search for "Model Context Protocol"
   - Enable "Model Context Protocol in Chat"

2. **Verify mcp.json Location**:
   - File should be at `.vscode/mcp.json` in your workspace
   - Check JSON syntax with a validator

3. **Restart VS Code**:
   - Close VS Code completely
   - Reopen your workspace

4. **Check Output Window**:
   - View → Output
   - Select "Model Context Protocol" from dropdown
   - Look for error messages

### Symbol Path Issues

**Problem**: Analysis shows "No symbols" or symbol loading fails.

**Solutions**:

1. **Configure Symbol Path**:
   ```json
   {
       "servers": {
           "mcp_server_windbg": {
               "env": {
                   "_NT_SYMBOL_PATH": "SRV*C:\\Symbols*https://msdl.microsoft.com/download/symbols"
               }
           }
       }
   }
   ```

2. **Test Symbol Loading**:
   ```bash
   python -m mcp_server_windbg --symbols-path "SRV*C:\Symbols*https://msdl.microsoft.com/download/symbols"
   ```

3. **Common Symbol Paths**:
   ```
   # Microsoft symbols only
   SRV*C:\Symbols*https://msdl.microsoft.com/download/symbols
   
   # Microsoft + local symbols
   SRV*C:\Symbols*https://msdl.microsoft.com/download/symbols;C:\MyApp\Symbols
   
   # Multiple symbol servers
   SRV*C:\Symbols*https://msdl.microsoft.com/download/symbols*https://symbols.company.com
   ```

4. **Network/Firewall Issues**:
   - Ensure access to `https://msdl.microsoft.com`
   - Configure proxy if needed
   - Download symbols manually if required

## Runtime Issues

### Command Timeouts

**Problem**: "Command timeout" errors during analysis.

**Solutions**:

1. **Increase Timeout**:
   ```json
   {
       "servers": {
           "mcp_server_windbg": {
               "args": [
                   "-m", "mcp_server_windbg",
                   "--timeout", "120"
               ]
           }
       }
   }
   ```

2. **Break Down Complex Operations**:
   - Use simpler commands first
   - Avoid broad analysis on large dumps
   - Use specific addresses instead of full heap walks

### Memory Issues

**Problem**: Out of memory errors or slow performance.

**Solutions**:

1. **Close Unused Sessions**:
   ```
   Close the crash dump session for C:\dumps\large.dmp
   ```

2. **Use Streaming Analysis**:
   - Analyze specific areas instead of full dumps
   - Close sessions promptly after use

3. **Increase Available Memory**:
   - Close other applications
   - Use 64-bit CDB for large dumps

### File Access Issues

**Problem**: "Access denied" or "File not found" errors.

**Solutions**:

1. **Check File Permissions**:
   - Ensure read access to dump files
   - Run VS Code as administrator if needed

2. **Verify File Paths**:
   - Use absolute paths
   - Check for special characters in paths
   - Ensure files aren't locked by other processes

3. **Network Path Issues**:
   - Copy files locally for analysis
   - Ensure network permissions for UNC paths

## Remote Debugging Issues

### Connection Failures

**Problem**: Cannot connect to remote debugging target.

**Solutions**:

1. **Verify Connection String**:
   ```
   # Correct format
   tcp:Port=5005,Server=192.168.0.100
   
   # Common mistakes to avoid
   tcp://192.168.0.100:5005  # Wrong format
   192.168.0.100:5005        # Missing protocol
   ```

2. **Check Network Connectivity**:
   ```bash
   # Test basic connectivity
   telnet 192.168.0.100 5005
   
   # Check firewall rules
   netsh advfirewall firewall show rule name="Remote Debugging"
   ```

3. **Target Configuration**:
   - Ensure target has debugging enabled
   - Verify debugger is listening on correct port
   - Check target firewall settings

### Authentication Issues

**Problem**: Authentication failures with remote targets.

**Solutions**:

1. **Use Correct Credentials**:
   - Ensure proper Windows authentication
   - Use domain accounts if required

2. **Network Authentication**:
   - Configure trusted hosts
   - Use secure authentication methods

## Performance Issues

### Slow Analysis

**Problem**: Crash dump analysis takes very long time.

**Solutions**:

1. **Optimize Symbol Loading**:
   - Use local symbol cache
   - Exclude unnecessary symbol paths
   - Use symbol server efficiently

2. **Use Targeted Analysis**:
   - Start with basic analysis
   - Use specific commands instead of broad scans
   - Analyze specific threads/modules

3. **Hardware Considerations**:
   - Use SSD for symbol cache
   - Ensure sufficient RAM
   - Use fast network connection for symbol servers

## Common Error Messages

### "Failed to load dump file"

**Cause**: Corrupted dump file or insufficient permissions

**Solution**:
- Verify dump file integrity
- Check file permissions
- Try copying file to local drive

### "Symbol loading failed"

**Cause**: Incorrect symbol path or network issues

**Solution**:
- Verify symbol path configuration
- Test network connectivity to symbol server
- Use verbose logging to diagnose

### "Remote connection refused"

**Cause**: Target not accepting connections or wrong port

**Solution**:
- Verify target is listening on specified port
- Check firewall settings
- Confirm connection string format

### "Command not recognized"

**Cause**: Invalid WinDBG command or syntax error

**Solution**:
- Verify command syntax in WinDBG documentation
- Test command manually in WinDBG
- Check for typos in command

## Diagnostic Tools

### Enable Verbose Logging

Add verbose flag to see detailed information:

```json
{
    "servers": {
        "mcp_server_windbg": {
            "args": [
                "-m", "mcp_server_windbg",
                "--verbose"
            ]
        }
    }
}
```

### Test Server Manually

Test the server outside of VS Code:

```bash
# Start server manually
python -m mcp_server_windbg --verbose

# Test with sample input
echo '{"method": "list_windbg_dumps", "params": {"directory_path": "C:\\dumps"}}' | python -m mcp_server_windbg
```

### Check Dependencies

Verify all required components:

```bash
# Check Python version
python --version

# Check CDB availability
where cdb

# Check pip packages
pip list | findstr mcp

# Test CDB functionality
cdb -version
```

## Getting Help

If you're still experiencing issues:

1. **Check the logs** in VS Code Output window (Model Context Protocol)
2. **Enable verbose logging** for detailed diagnostic information
3. **Test components individually** (Python, CDB, symbols)
4. **Search existing issues** on [GitHub](https://github.com/svnscha/mcp-windbg/issues)
5. **Create a new issue** with:
   - Operating system version
   - Python version
   - VS Code version
   - Complete error messages
   - Steps to reproduce
   - Configuration files (sanitized)

## Useful Commands for Diagnosis

### Test CDB Installation
```bash
cdb -version
cdb -c "q" notepad.exe
```

### Test Symbol Loading
```bash
cdb -c "!sym noisy; .sympath SRV*C:\Symbols*https://msdl.microsoft.com/download/symbols; .reload; q" notepad.exe
```

### Test Network Connectivity
```bash
# Test symbol server access
curl -I https://msdl.microsoft.com/download/symbols

# Test remote debugging port
telnet target-ip port-number
```

### Debug MCP Configuration
```bash
# Validate JSON syntax
python -m json.tool .vscode/mcp.json

# Test server startup
python -m mcp_server_windbg --help
```