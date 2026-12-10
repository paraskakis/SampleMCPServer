# Build prompt

Build a minimal MCP server in Next.js (App Router) from the **MCP Server Requirements** section, which is linked, pasted or attached with this prompt. Read all of it first. Below, "the requirements" always means that section.

How the two parts divide:

- **MCP Server Requirements** is the only source of truth for the server's name and description, and for each tool's name, title, description, parameters and annotations. Its headings are `Name`, `Description`, `Evals` and `Tools`. Each tool under `Tools` has the headings `Name`, `Title`, `Description`, `Parameters` and `Metadata` (the annotations).
- **Build prompt** (this part) adds the stack, the limits, the output format and the finish steps. It is not a second requirements source and never changes the wording of the requirements.
- The `Evals` heading in the requirements lists test prompts for later. Build nothing from it.

## Stack

- Use `mcp-handler@^2` with `@modelcontextprotocol/server@^2` and `zod@^4`. Don't use `@modelcontextprotocol/sdk` 1.x.
- Serve a single Streamable HTTP endpoint at `app/api/mcp/route.ts`. Export the handler as GET, POST and DELETE.
- Keep mcp-handler's default protocol handling: MCP `2026-07-28` served natively, with its built-in stateless fallback for 2025-era clients. Don't pin an older version or turn the fallback off.

## Keep it minimal

- No authentication.
- No database. Keep data in memory in one module, stored on `globalThis` so it survives dev hot reloads. Give the store an explicit type (for example `Task[]`) so an empty array isn't inferred as `never[]`.
- No extra features beyond the requirements and the **Limits** section.

## Match the requirements exactly

- Copy the server's `Name` and `Description`, and each tool's `Name`, `Title` and `Description`, word for word. Paste each one as a single string taken straight from the requirements; don't retype it from memory. Never shorten, merge, reorder or drop a sentence, and never change a word: every sentence must appear in its original order, character for character.
- Set `serverInfo` from the server's `Name`, with version 1.0.0.
- Pass the server's `Description` as the server's `instructions` option so clients receive it during initialization.
- Under each tool's `Parameters` heading, every parameter is one line shaped like `` - `name` (required, string): Description text. `` Define the parameter with the type, required/optional status and default that line gives.
- Use `z.enum` wherever that line lists allowed values.
- Start every parameter's `.describe()` text with everything after the colon on its line, word for word. Add to it only what the **Limits** section asks for.
- If the requirements have the server assign ids, the server generates them. Never accept them as input.
- Enforce any rule written in a tool's `Description` with zod refinements (for example "at least one of X or Y must be provided").
- Set the annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) to the exact four values under each tool's `Metadata` heading. Copy them even when a value looks wrong to you (for example a read-only tool with `idempotentHint` set to `false`): never correct or infer them.
- Only if a tool has no `Metadata` heading, set all four from what the tool does. In that case read-only tools set destructive and idempotent to false.

## Tool behavior

- Give every tool an `outputSchema`: a zod object that describes exactly what the tool returns, with a `.describe()` text on every field. Wrap lists in an object (for example `{ tasks: [...] }`) so the root of the schema is an object.
- Return every successful result twice with the same data: as `structuredContent` matching the `outputSchema`, and as pretty-printed JSON text in `content`.
- If a referenced id doesn't exist, return `isError: true` with a clear text message instead of throwing. Error results carry no `structuredContent`.
- Tools marked idempotent must give the same result when called again with the same input. For example, don't reset timestamps when a value doesn't change.
- Tools with no parameters use `z.strictObject({})`, so their schema includes `additionalProperties: false`.

## Limits

- Every free-text string parameter (for example a name) takes 1 to 40 characters, and only letters, digits, spaces and `. , ' ! ? -`. Reject values that are only spaces.
- Use exactly this pattern, written as the regex literal `/^[A-Za-z0-9 .,'!?-]+$/` with no backslash before the apostrophe, so the served JSON Schema `pattern` is exactly `^[A-Za-z0-9 .,'!?-]+$`.
- Enforce this in the zod schema and apply the same rule to the matching field in each `outputSchema`. Keep each parameter's own description from the requirements and add the limits to it: don't share one description between different parameters.
- Make the validation message say what is allowed so the model can correct itself.
- Store at most 100 items. When the store is full, the create tool returns `isError: true` with a message saying the list is full and an item must be deleted first.
- Rate limit the MCP endpoint in the same wrapper as the Origin check from the **Spec compliance** section: at most 300 requests per minute per client IP, using a fixed one-minute window with counters in memory on `globalThis`.
- Take the client IP from the first value of `x-forwarded-for`. If the header is missing, use one shared counter.
- Over the limit, return HTTP 429 with a `Retry-After` header and `{ jsonrpc: "2.0", error: { code: -32000, message } }`.

## Spec compliance

- Wrap the MCP handler so that if an `Origin` header is present and not trusted, it returns HTTP 403 with `{ jsonrpc: "2.0", error: { code: -32600, message } }`.
- Trusted origins are the server's public origin (`getPublicOrigin` from mcp-handler) and the request URL's origin.
- Let requests without an `Origin` header through.

## Home page

- One simple page showing the server's `Name` and `Description`, the full endpoint URL with a copy button, and a list of the tools.
- Build the endpoint URL from the `x-forwarded-host` / `host` and `x-forwarded-proto` headers.
- Set the page metadata from the server's `Name` and `Description`.

## Finish quickly

- Before finishing, read **MCP Server Requirements** again and compare it, character by character, with the server description, every tool description and the start of every parameter description in your code. Fix any difference, including a single changed word or a moved sentence. Then compare each tool's four annotation values with its `Metadata` heading and fix any that differ.
- Run the type check only (`npx tsc --noEmit`). Do not run `next build`: it conflicts with the running dev server, and Publish builds the project anyway.
- Make one `tools/list` request to the endpoint to confirm it returns the tools: a plain JSON-RPC POST with `Accept: application/json, text/event-stream`, no `initialize` call first and no `MCP-Protocol-Version` header. Run no other endpoint tests: no capacity test and no rate-limit test. I test the deployed server myself.
- Load the home page once to confirm it renders. Do no other browser testing.
- Do not record or attach a QA video or create a QA video report.
- If the endpoint returns HTTP 500 right after you create the route, restart the dev server before changing any code.
