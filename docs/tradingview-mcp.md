# TradingView MCP Setup

This project is configured to connect Claude Code to a locally running TradingView
Desktop app via [tradesdontlie/tradingview-mcp](https://github.com/tradesdontlie/tradingview-mcp).

## Install

```bash
git clone https://github.com/tradesdontlie/tradingview-mcp.git ~/tradingview-mcp
cd ~/tradingview-mcp
npm install
```

## Config

`.mcp.json` at the project root registers the `tradingview` MCP server, pointing at
`~/tradingview-mcp/src/server.js`. If you cloned the server to a different location,
update the `args` path in `.mcp.json` to match.

## Launch TradingView with debug mode

TradingView Desktop must be running with Chrome DevTools Protocol enabled on port 9222.

- macOS: `~/tradingview-mcp/scripts/launch_tv_debug_mac.sh`
- Windows: `tradingview-mcp\scripts\launch_tv_debug.bat`
- Linux: `~/tradingview-mcp/scripts/launch_tv_debug_linux.sh`
- Or manually: `/path/to/TradingView --remote-debugging-port=9222`

## Verify

Ask Claude: *"Use tv_health_check to verify TradingView is connected"*

Requires a valid TradingView subscription and the Desktop app. Full tool reference and
CLI usage are documented in the tradingview-mcp repo's README.
