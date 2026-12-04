Build a minimal MCP server in Next.js (App Router) from the attached requirements file. Read the whole file first. It is the only source of truth for the server's name, description, tools, parameters and annotations.

# Stack

- Use `mcp-handler@^2` with `@modelcontextprotocol/server@^2` and `zod@^4`. Don't use `@modelcontextprotocol/sdk` 1.x.
- Serve a single Streamable HTTP endpoint at `app/api/mcp/route.ts`. Export the handler as GET, POST and DELETE.

# Keep it minimal

- No authentication.
- No database. Keep data in memory in one module, stored on `globalThis` so it survives dev hot reloads.
- No extra features beyond the requirements file.

# Match the requirements file exactly

- Copy the server `name`, `description`, and each tool's `name`, `title` and `description` word for word. Set `serverInfo` from the server name, with version 1.0.0.
- Pass the server `description` as the server's `instructions` option so clients receive it during initialization.
- Define each parameter with the type, required/optional status and default the file gives.
- Use `z.enum` wherever the file lists allowed values.
- Give every parameter a full `.describe()` text based on the file.
- If the file has the server assign ids, the server generates them. Never accept them as input.
- Enforce any rule written in the descriptions with zod refinements (for example "at least one of X or Y must be provided").
- Set the annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) exactly as the file specifies. If a tool's annotations are missing, set all four from what the tool does. Read-only tools set destructive and idempotent to false.

# Tool behavior

- Return results as pretty-printed JSON text.
- If a referenced id doesn't exist, return `isError: true` with a clear message instead of throwing.
- Tools marked idempotent must give the same result when called again with the same input. For example, don't reset timestamps when a value doesn't change.
- Tools with no parameters use `z.strictObject({})`, so their schema includes `additionalProperties: false`.

# Spec compliance

- Wrap the MCP handler so that if an `Origin` header is present and not trusted, it returns HTTP 403 with `{ jsonrpc: "2.0", error: { code: -32600, message } }`.
- Trusted origins are the server's public origin (`getPublicOrigin` from mcp-handler) and the request URL's origin.
- Let requests without an `Origin` header through.

# Home page

- One simple page showing the server name and description, the full endpoint URL with a copy button, and a list of the tools.
- Build the endpoint URL from the `x-forwarded-host` / `host` and `x-forwarded-proto` headers.
- Set the page metadata from the server name and description.

# Verification

Before finishing, call the endpoint locally and check that:

- `initialize` succeeds.
- `tools/list` returns every tool with the exact names, schemas and annotations.
- A request with an untrusted `Origin` returns 403.
