# Sample MCP Server

A simple Task Manager MCP Server built as a hands-on exercise for the [Build What Agents Want](https://maven.com/emmanuel/build-ai-ready-apis) course.

## How to Build

1. Open [Replit](https://replit.com) or [Vercel v0](https://v0.app/) and create a new project
2. Attach [requirements.md](https://github.com/paraskakis/SampleMCPServer/blob/main/requirements.md) to the chat - you can modify it to suit your needs
3. Paste the contents of [ReplitMCPServer-latest-prompt.md](https://github.com/paraskakis/SampleMCPServer/blob/main/ReplitMCPServer-latest-prompt.md) or [v0-mcp-server-prompt.md](https://github.com/paraskakis/SampleMCPServer/blob/main/v0-mcp-server-prompt.md) into the chat
4. Let the agent build it for you
5. Hit Publish to get a public URL (optional)
6. Verify in [MCP Debugger](https://mcpdebugger.dev/)
7. Run Evals in [MCPJam](https://app.mcpjam.com/)

**NOTICE:** No auth, persistence, rate limiting - beware, susceptible to prompt injection - for testing purposes only

You can and should prompt Replit or v0 to add OAuth, a database, and rate limiting after your initial deployment and tests.
