# BUILD REPORT — flyerpress

Clean-room rebuild of `com.flingflyers/flingflyers` v1.0.1
(remote-only MCP server at `https://flingflyers.com/mcp`), regenerated
2026-12-10 as a forwarding client for Publish Wave 38 (the
original build tree was deleted by the 2026-11-27 storage
cleanup; this tree was regenerated from the surviving spec
and parity fixture). Package: `@reneturcios/flyerpress`
0.1.0, registry name `io.github.CloudCorpRecords/flyerpress`.

## Surface built

Kept captured surface: **3 tools built** (the fixture authority; any spec-omitted tools are absent).

| Tool | Required fields as served |
|------|---------------------------|
| `publish_flyer` | html |
| `update_flyer` | id, owner_token, html |
| `revoke_flyer` | id, owner_token |

Each served tool carries exactly the keys
`description, inputSchema, name, title`, exactly as captured. The tool literals
were generated programmatically from
`harness/fixtures/flingflyers-tools.json` by
`publish/wave38-work/gen_wave38.py` (parse + re-serialise,
template substitution into `src/forward.ts`) — never
retyped — and a post-generation check (the
registration-integrity test suite, plus the parity
harness) confirmed the served literals deep-equal the
fixture's 3 tool objects, in order. Tools are
registered via the MCP SDK low-level Server API
(`ListToolsRequestSchema` / `CallToolRequestSchema`
handlers), not McpServer+zod.

## Fixture conflicts

**None.** The spec and the fixture agree on the tools'
names, descriptions, required fields and property shapes.

## Labelled reconstructions (from the spec's Wire section)

- Upstream endpoint pinned: `https://flingflyers.com/mcp`.
- Env override `FLYERPRESS_MCP_URL` — labelled reconstruction.
- The registry record declares NO headers on the remote:
  no auth header is ever sent, under any environment.
  Tests assert that no `Authorization` header (and no
  `X-API-Key` header) is sent with an empty environment,
  with a key-style variable present, and with
  `AUTHORIZATION` / `API_KEY` variables present.
- Error rendering `flyerpress error:` text for upstream
  failures — labelled reconstruction.
- Upstream results pass through verbatim, including
  `isError` and extra fields. tools/call is forwarded as
  streamable-HTTP JSON-RPC: initialize (protocolVersion
  `2025-03-26`) → notifications/initialized → tools/call,
  honouring `Mcp-Session-Id` when issued; plain-JSON and
  SSE replies are both parsed. The forwarding core takes
  an injectable fetch; tests stub the upstream — no live
  network calls in tests.

## Deviations

None beyond the regeneration itself: this tree was rebuilt from the surviving spec + fixture after the 2026-11-27 storage cleanup deleted the original build.

## Lockfile

- Route: generated clean from birth in the build dir with no
  `node_modules` and no pre-existing lockfile:
  `npm install --package-lock-only --ignore-scripts --offline`
  (Route 3), then node_modules populated with `npm ci`.
- Parses as JSON; `name` == `@reneturcios/flyerpress`.
- Package entries: **128**.
- sha256: `af6f7ad070d55d482c6a18a51921f31272893dcc9994e0d104a4c19c05cac959`.

## server.json

- Description exactly: "Ephemeral flyer publishing: publish an HTML page at a short link; update or revoke it by token." — **95 characters**.
- npm package entry carries `"version": "0.1.0"`; the OCI entry
  (`ghcr.io/cloudcorprecords/flyerpress:0.1.0`) carries **no**
  `version` field. Both entries carry packageArguments
  `[(type: positional, value: mcp)]` and transport stdio.
  Dockerfile (node:20-alpine, both stages) carries the label
  `io.modelcontextprotocol.server.name="io.github.CloudCorpRecords/flyerpress"`.
  Container workflow `IMAGE` is `ghcr.io/cloudcorprecords/flyerpress`
  and its smoke test asserts the server name `flyerpress`.

## Verification (all run 2026-12-10, Publish Wave 38 prep + gates)

1. `npx tsc --noEmit` → exit 0.
2. `npm run build` → exit 0; real `dist/` produced (cli, forward,
   index, mcp, types — .js, .d.ts, .js.map each).
3. `node dist/cli.js --version` → `0.1.0` (covered by the CLI test suite).
4. `npm test` (fixture present) → **53 tests, 53 pass,
   0 fail, 0 skipped** (registration-integrity suite deep-equals the
   served tools/list against the fixture's 3 tools; plus session
   handling/reuse, env override, the no-Authorization-header assertions
   under every environment, verbatim argument forwarding and result
   pass-through including upstream isError, SSE parsing, error
   rendering, MCP-layer validation, and CLI behaviour).
5. In-tree repro (the exact 20 publish files in a scratch tree,
   fixture absent) → 49 pass, 0 fail, exactly
   4 fixture-guard skips.
6. Parity: `python3 harness/parity.py --original harness/fixtures/flingflyers-tools.json --rebuild "stdio:node builds/flyerpress/dist/cli.js mcp" --out builds/flyerpress/parity-out` -> **verdict PASS, parity 100.0** (3/3 identical, 0 missing, 0 extra). Output in `parity-out/`.
7. Fresh gates: mcpaudit PASS 100/100 grade
   A issues={} (info-only where present);
   mcpvet REVIEW risk 50
   findings ['CAP-ENV-NET', 'CAP-FS-NET'] — the standard pair
   ACCEPTED-WITH-RATIONALE under GATE-POLICY.md (network-API class:
   env evidence is the documented endpoint configuration read in
   src; filesystem and shell evidence solely in test files; network
   is workflow plumbing plus the src fetch to the documented
   upstream).

