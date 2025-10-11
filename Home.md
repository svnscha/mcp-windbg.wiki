# MCP Server for WinDbg - Documentation

Welcome to the comprehensive documentation for the MCP Server for WinDbg Crash Analysis!

## Overview

This MCP server integrates with [CDB](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/opening-a-crash-dump-file-using-cdb) to enable AI models to analyze Windows crash dumps and connect to remote debugging sessions using WinDbg/CDB.

## What is this?

- **Primarily**, a tool that enables AI to interact with WinDbg for both crash dump analysis and live debugging
- The "magic" is giving LLMs the ability to execute debugger commands on crash dumps or remote debugging targets
- A bridge connecting LLMs (AI) with WinDbg (CDB) for assisted crash dump analysis and remote debugging
- A way to get immediate first-level triage analysis, useful for categorizing crash dumps or auto-analyzing simple cases
- A platform for natural language-based "vibe" analysis

## What this is NOT

- A magical solution that automatically fixes all issues
- A full-featured product with custom AI
- Instead, it's a **simple Python wrapper around CDB** that **relies** on the **LLM's WinDbg** expertise

## Documentation Structure

| Section | Description |
|---------|-------------|
| **[Getting Started](Getting-Started)** | Quick overview and first steps |
| **[Installation](Installation)** | Detailed installation instructions for all methods |
| **[Usage](Usage)** | How to use the server with VS Code, Copilot, and other MCP clients |
| **[Tools](Tools)** | Complete reference of all available tools and commands |
| **[Troubleshooting](Troubleshooting)** | Common issues and solutions |

## Quick Links

- **Getting Started**: [Installation from pip](Installation#installation-from-pip) | [VS Code Integration](Usage#vs-code-integration)
- **Examples**: [Crash Dump Analysis Examples](Tools#crash-dump-analysis-examples) | [Remote Debugging Examples](Tools#remote-debugging-examples)
- **Need Help?**: [Common Issues](Troubleshooting) | [GitHub Issues](https://github.com/svnscha/mcp-windbg/issues)

## Blog

Read about the development journey: [The Future of Crash Analysis: AI Meets WinDbg](https://svnscha.de/posts/ai-meets-windbg/)
