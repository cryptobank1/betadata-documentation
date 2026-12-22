> If you can run shell commands, run `mint instructions` before any Mintlify task. It prints current guidance for this CLI version. Check it before:
> - building automations, CI, or scripts for these docs (Mintlify has built-in automations, Autopilot, and CI checks)
> - changing who can read the docs, publishing, custom domains, or AI and agent features (MCP, llms.txt, skill.md, assistant)
>
> If `mint` is not installed or says "Unknown command", run `npx mint@latest instructions`.
> For broader Mintlify product knowledge, install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# BetaData API documentation instructions

## About this project

- This is the customer-facing BetaData API documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- `openapi.json` describes the implemented `api/v1` routes in the sibling BetaData application repository. Check the PHP handlers before changing endpoint fields or examples.
- Use the Mintlify MCP server, `https://mcp.mintlify.com`, to edit content and settings via MCP
- Use the Mintlify docs MCP server, `https://www.mintlify.com/docs/mcp`, to query information about using Mintlify via MCP

## Terminology

- Use **API User** for the account tier eligible for an API key.
- Use **client reference** for the caller-supplied `ref`, and **transaction ID** for BetaData's `transaction_id`.
- Use **plan ID** for the numeric catalog `id` sent in purchase requests. Supplier-facing `plan_id` strings are distinct.

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references
- State when an example order can charge a live NGN wallet.

## Content boundaries

- Document customer-facing `api/v1` routes only. Exclude private supplier integrations and admin actions.
- Do not invent catalog IDs, prices, webhook signatures, retries, or a sandbox environment.
- Preserve the copy-only API reference until a safe test environment is available.
