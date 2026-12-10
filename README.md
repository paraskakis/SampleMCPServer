# Sample MCP Server

A simple Task Manager MCP Server built as a hands-on exercise for the [Build What Agents Want](https://maven.com/emmanuel/build-ai-ready-apis) course.

## How to Build

1. Open [Replit](https://replit.com) or [Vercel v0](https://v0.app/) and create a new project
2. Paste the contents of the prompt for your platform into the chat: [v0-mcp-server-prompt.md](https://github.com/paraskakis/SampleMCPServer/blob/main/v0-mcp-server-prompt.md) or [ReplitMCPServer-latest-prompt.md](https://github.com/paraskakis/SampleMCPServer/blob/main/ReplitMCPServer-latest-prompt.md)
3. After the prompt, add the link to the requirements: `https://github.com/paraskakis/SampleMCPServer/blob/main/requirements.md` - if you modify the requirements, paste your version instead
4. Let the agent build it for you (about 4 minutes on v0 in our tests)
5. Hit Publish to get a public URL (optional)
6. Verify in [MCP Debugger](https://mcpdebugger.dev/)
7. Run Evals in [MCPJam](https://app.mcpjam.com/)

**NOTICE:** No login, and one shared in-memory task list. Anyone with the URL can read and change it, and task names written by strangers reach your model (prompt injection). For testing only: don't submit it to an app store, and unpublish it when you're done.

## What the v0 prompt builds

- One Streamable HTTP endpoint that speaks MCP `2026-07-28`, with a fallback for older clients
- The four tools from the requirements, with their annotations
- An input schema and an output schema for every tool; results come back as structured content and as the same data in text
- Limits:
  - Task names: 40 characters at most; letters, digits, spaces and `. , ' ! ? -` only
  - 100 tasks at most
  - 300 requests a minute per IP address (approximate: each running copy of the server counts separately)
  - Requests from untrusted browser origins are refused

The limits make the server harder to abuse. They don't make it secure. The Replit prompt includes the origin check and the output schemas, but not the name, task or request limits.

## Check your build

The v0 prompt skips testing to keep the build short, so check the result yourself:

1. **MCP Debugger** should report the negotiated protocol as `2026-07-28`. Our test builds were graded A.
2. **Compare the descriptions with requirements.md.** In our tests v0 copied them exactly when given the link, and changed a word or two when the requirements were pasted ("a task id" for "the task id"). If you find a difference, paste the exact text back and ask v0 to fix it.
3. **Try the limits**: a task name over 40 characters, or one containing `<` or `/`, should come back as an error that says what is allowed.
4. **Check the annotations**: `get_tasks` should show `idempotentHint: false`. MCP Debugger flags it if v0 "corrects" it to true.

## Hardening: what to add before real use

Prompt Replit or v0 to add these after your first deployment and tests:

1. **Login with OAuth 2.1**, the MCP spec's authorization method. Every call carries a token, and the server checks its signature, expiry and audience. As of December 2026, ChatGPT accepts only OAuth or no authentication for a custom MCP server, so an API key alone won't connect there.
2. **A task list per user, in a database.** Key every read and write by the signed-in user's ID, and check on every call that the task belongs to the caller, so nobody sees or changes another person's tasks and the data survives restarts. Random IDs (UUIDs) in place of 1, 2, 3 are an optional extra layer, not a replacement for that check.
3. **Scopes.** Separate reading from writing and deleting, and enforce them on the server. Tool annotations are hints, not enforcement.
4. **Logging.** One line per tool call with the user ID, tool, time and outcome. Never log tokens.
5. **Rate limits in a shared store**, so the count holds across every running copy of the server.
6. **Pinned dependency versions** and a committed lockfile.

## OWASP MCP Top 10: before and after

| # | Risk | Original prompt | Current v0 prompt | With the hardening list |
|---|---|---|---|---|
| MCP01 | Token Mismanagement & Secret Exposure | N/A (holds none) | N/A (holds none) | Pass if keys stay in environment variables and out of tool output |
| MCP02 | Privilege Escalation via Scope Creep | Fail (anyone can do everything) | Fail | Pass |
| MCP03 | Tool Poisoning | Pass (descriptions fixed in code) | Pass | Pass |
| MCP04 | Software Supply Chain Attacks & Dependency Tampering | Partial (floating versions) | Partial | Pass |
| MCP05 | Command Injection & Execution | Pass (builds no commands or queries) | Pass | Pass if database queries are parameterised |
| MCP06 | Prompt Injection via Contextual Payloads | Fail (returns strangers' text) | Partial (short, plain names) | Partial (only your own text comes back) |
| MCP07 | Insufficient Authentication & Authorization | Fail | Fail | Pass |
| MCP08 | Lack of Audit and Telemetry | Fail | Fail | Pass |
| MCP09 | Shadow MCP Servers | Fail (public test servers left running) | Pass once you unpublish | Pass |
| MCP10 | Context Injection & Over-Sharing | Fail (one list for everyone) | Fail | Pass |
| | **Total** | 2 pass, 1 partial, 6 fail | 3 pass, 2 partial, 4 fail | 9 pass, 1 partial |

Risk names are from the [OWASP MCP Top 10](https://owasp.org/projects/mcp-top-10) (CC BY-NC-SA 4.0). The scores are our own reading of each risk's checklist against the prompts in this repo. They are not an OWASP assessment or the result of a security test, and the last column assumes each item is built correctly.
