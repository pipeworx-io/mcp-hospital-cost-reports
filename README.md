# @pipeworx/hospital-cost-reports

Per-hospital, per-fiscal-year Medicare cost report figures for every Medicare-certified US hospital (all 50 states, DC and territories): beds, occupancy, inpatient days and discharges by payer, gross and net patient revenue, operating expense, net income, operating and total margin, and charity and uncompensated care cost, from CMS cost report form CMS-2552-10, cost reporting periods ending 2021 onward. Built for peer benchmarking.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 2110+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `hospital_cost_report(provider_number | name + state, fiscal_year?)` -- one hospital across every fiscal year on file: the full figure set above, with payer-mix shares and margins derived and labelled. Unmatched names return near-name hospitals; several matches return candidates with their provider numbers.
- `hospital_cost_report_screen(state?, county?, city?, min_beds?, max_beds?, ownership?, provider_type?, urban_rural?, fiscal_year?, name?, sort?, limit?, offset?)` -- build and rank a peer list. Sort by operating or total margin, net patient revenue, beds, or Medicare / Medicaid share of days. Returns `total_matches` and pages with `limit` / `offset`.
- `hospital_peer_benchmark(same filters, provider_number?)` -- peer count and the 25th percentile, median and 75th percentile of operating margin, total margin, Medicare and Medicaid share of days, occupancy, beds and net patient revenue. With `provider_number`, also that hospital's value and percentile rank on each measure.

## Auth

Keyless.

## Data sources

- Centers for Medicare & Medicaid Services (CMS), Healthcare Cost Report Information System (HCRIS), hospital cost reports (form CMS-2552-10). US federal data, public domain. A stored, derived copy: one row per hospital per cost reporting period (about 28,000 rows, 7.9 MB, CMS file years FY2021 to FY2026), refreshed by `scripts/bake-index.mjs` on a schedule. Every answer names the CMS release files it came from and carries `data_as_of` (the latest CMS processing date in the release).

Where each figure comes from on the form. Locations are from CMS's Hospital Provider Cost Report Data Dictionary; the HCRIS worksheet codes are in `scripts/bake-index.mjs`.

| Field | Worksheet, line, column |
|---|---|
| name; city, state, zip, county | S-2 Part I line 3 col 1; line 2 cols 1-4 |
| provider type; type of control; urban/rural | S-2 Part I line 3 col 4; line 21 col 1; line 26 col 1 |
| beds; bed days available | S-3 Part I line 14 cols 2, 3 |
| inpatient days: Medicare, Medicaid, total | S-3 Part I line 14 cols 6, 7, 8 |
| discharges: Medicare, Medicaid, total | S-3 Part I line 14 cols 13, 14, 15 |
| gross patient revenue; contractual allowances; net patient revenue | G-3 lines 1, 2, 3 col 1 |
| total operating expense; net income from service to patients | G-3 lines 4, 5 col 1 |
| other income; total income; other expense; net income | G-3 lines 25, 26, 28, 29 col 1 |
| charity care cost; bad debt expense | S-10 line 23 col 3; line 26 col 1 |
| uncompensated care cost; total unreimbursed and uncompensated care | S-10 lines 30, 31 col 1 |

Derived, never filed (each answer repeats the formula):

- `operating_margin_pct` = (net patient revenue - total operating expense) / net patient revenue x 100 (G-3 line 3, line 4).
- `total_margin_pct` = net income / (net patient revenue + other income) x 100 (G-3 lines 29, 3, 25).
- Payer shares = Medicare or Medicaid inpatient days / total inpatient days x 100 (S-3 line 14 cols 6, 7 / col 8); the same for discharges.
- `occupancy_pct` = total inpatient days / bed days available x 100.

Things worth knowing:

- Fiscal year means the calendar year the cost reporting period ends. A CMS file year (FY2023) holds the reports whose period begins in that federal fiscal year, and reports are due five months after a period ends. Periods ending 2022 to 2024 are essentially complete; 2021 is partly covered (its earlier periods sit in FY2020, not loaded), 2025 is still filling and the FY2026 file held only 22 reports on 2026-12-07. The newest report for a hospital is therefore often a year or more behind today.
- Worksheet G-3 books research, grants, investment and most non-patient operating revenue as "other income", so the G-3 operating margin runs well below a hospital's audited operating margin, most of all for academic centers (Massachusetts General, period ending 2023-09-30: operating margin -42.13%, total margin 6.04%). Use `total_margin_pct` for the bottom line.
- Margins differ in period and definition from state filings. Adventist Health and Rideout (Marysville CA, CCN 050133) shows a G-3 operating margin of -14.44% and total margin of -10.58% for calendar 2024, and -8.31% / -4.86% for calendar 2025. California HCAI reports -9.48% for the four quarters to 2025 Q1 (through `ca_hospital_finance`); HCAI covers different quarters and defines operating revenue differently, so the two do not match and are not meant to.
- Medicare and Medicaid days follow S-3 rules, which generally keep managed-care (Medicare Advantage / HMO, Medicaid managed care) days out of the program columns: the shares are mostly traditional fee-for-service Medicare and Medicaid. Where managed care dominates the shares run low (Kaiser Foundation hospitals report about 3% Medicare days; California general hospitals of 150-300 beds have a median Medicaid share of 4%). Medicare + Medicaid days never exceed total days in the release (checked on all 27,626 reports with days).
- About 4% of reports carry no G-3 figures (margins come back null), and about a quarter carry no S-10 (S-10 is not required of every hospital type).
- If a hospital filed more than once for the same period, the most recently processed report is kept. The default peer set uses each hospital's latest report and leaves out hospitals with no report in the last three fiscal years on file (most have closed or stopped filing).
- S-10 changed HCRIS code (S100000 to S100001, "Part I") for periods beginning on or after 2022-10-01, when CMS added a Part II; the bake reads both.
- Provider numbers (CCN) are 6-character strings; keep leading zeros.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "hospital-cost-reports": {
      "url": "https://gateway.pipeworx.io/hospital-cost-reports/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/hospital-cost-reports/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/hospital-cost-reports/mcp?meta=1` lists this pack's tools plus **up to 48 shared Pipeworx tools** (48 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/hospital-cost-reports/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 2110+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/hospital_cost_report \
  -H 'Content-Type: application/json' \
  -d '{"provider_number":"050133"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/hospital_cost_report`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-hospital-cost-reports` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/hospital-cost-reports/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "hospital-cost-reports": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-hospital-cost-reports"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Hospital Cost Reports data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
