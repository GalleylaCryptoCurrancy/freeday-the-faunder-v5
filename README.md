# ⚡ Freeday The Faunder

**An autonomous bug-bounty workbench, built from our own warehouse.**

Freeday The Faunder turns one *scoped* target into a disciplined hunt:
a planner breaks the target into intents, workers run the house tools,
every result lands in an asset graph, and scanner output is kept as a
**lead** until a human PoC promotes it to a **verified** finding with a
filing-ready report.

Original code (MIT). The architecture follows the planner/worker +
dual-graph pattern common to modern pentest agents; no third-party
project code is included or copied.

## The house rules (baked in, not optional)

1. **No scope file, no run.** Out-of-scope targets are refused before
   anything is planned. Deny always wins over allow. Fail closed.
2. **A scanner hit is a lead, never a finding.** Reports are generated
   only for findings a human marked `verified` after a real PoC.
   Candidates disproven by evidence get `killed`, never filed.
3. **Active steps pass the approval gate.** Passive recon flows;
   intrusive steps need the operator's explicit per-run word.
4. **Authorized targets only.** Use it on programs whose written scope
   covers the target — your own assets, labs, and live bounty programs.

## Built from the warehouse

Phase 1–3 in one repo, stdlib-only Python 3 (no dependencies):

| Phase | What | Where |
|---|---|---|
| 1 | Scope guard, tool runner (subfinder / httpx / nmap / katana / nuclei / ffuf / dalfox over `~/workspace/tools`), SQLite store, approval gate, report generator | `freeday/scope.py`, `tools.py`, `store.py`, `gate.py`, `report.py` |
| 2 | Planner that splits a target into an intent pipeline; parallel workers for passive recon; asset graph (domain → subdomain → service → endpoint) linked to exploration intents | `freeday/planner.py`, `store.py` |
| 3 | Phone-friendly web console: counts, findings, assets, intents; token-gated, localhost by default | `freeday/console.py` |

Wordlists come from the house SecLists install; missing tools are
reported honestly, never faked.

## Quick start

```bash
cp scope.example.json scope.json     # edit: YOUR program's written scope
./freeday-launch.sh scan https://app.example.com --scope scope.json
./freeday-launch.sh findings         # leads from the run
./freeday-launch.sh verify 3         # after YOUR human PoC checks out
./freeday-launch.sh report --scope scope.json
./freeday-launch.sh serve            # console on 127.0.0.1:8899
```

Run the smoke tests (no network, no targets):

```bash
python3 tests/test_smoke.py
```

## Layout

```
freeday/     the package: scope, store, tools, gate, planner, report, console, cli
tests/       smoke tests (scope rules, lead->verified flow, gate modes)
data/        runtime state (db, evidence, gate audit log) — git-ignored
reports/     generated filing-ready reports — git-ignored
```

## What's new in v0.2

**Playbooks.** The house `hunt-*` skills, distilled into machine-readable
recipes (`freeday/playbooks/*.json`): each playbook is an ordered set of
tool steps plus the output patterns that count as a *lead* for that bug
class. Twelve ship in this repo — idor, ssrf, xss, sqli, lfi,
open-redirect, cors, graphql, jwt, takeover, exposure, and a manual-only
race-condition playbook (races are proven with paired-request harnesses,
not scanners, so it deliberately has no automated steps).

```
./freeday-launch.sh playbooks                                   # list them
./freeday-launch.sh scan https://app.example.com --scope scope.json --playbook idor,ssrf
```

Playbook steps obey the same rules as everything else: scope first,
active steps through the approval gate, output lands as leads only.
Adding a playbook is adding one JSON file — no core code changes.
Placeholders in step argv: `{target}`, `{host}`, `{out}`,
`{wordlist:<path under SecLists>}` (a missing wordlist fails the step
honestly instead of silently swapping lists).

**More of the warehouse wired.** `gau`, `arjun`, `feroxbuster`,
`sqlmap` and `nikto` join the toolchain registry alongside the v0.1
seven, available to playbooks and future planner stages.

This v0.2 lives in its own repository; the v0.1 MVP stays untouched in
`freeday-the-faunder`.

## What's new in v0.3

**Playbook wave 2 — 28 total.** Sixteen more recipes from the house
skills: oauth, csrf, ssti, xxe, file-upload, host-header, cache-poison,
websocket, session, api-misconfig, shadow-api, commix, plus four
manual-only playbooks (business-logic, ato, forgot-password,
mfa-bypass) for classes where a scanner hit proves nothing.

**Deep recon.** The pipeline grows: assetfinder, dnsx, naabu,
waybackurls and paramspider join recon; katana's crawl output is mined
with `gf` patterns (xss/sqli/ssrf/idor/lfi/redirect/ssti/rce) into
per-class endpoint candidates, and gowitness screenshots the target.
Archive-mined URLs land as endpoint assets. A tool that fails is
reported failed — never faked.

**Out-of-band capture.** `freeday oob --seconds 60` mints an
interactsh payload host and logs callbacks to evidence — the proof
ingredient for blind SSRF/XXE, still only ever a lead until a human
confirms it.

This v0.3 lives in its own repository; v0.1 and v0.2 stay untouched in
theirs.

## What's new in v0.4

**FP-check triage.** `freeday triage` screens every lead whose title
carries a URL: it fetches the URL twice and notes a verdict —
reproducible / unstable / dead / no-url — on the finding. Advisory
only: triage never kills or verifies; those stay human decisions.

**Evidence hygiene.** Everything rendered into a report passes
pattern redaction first (`freeday/hygiene.py`): bearer/basic tokens,
cookies, JWTs, cloud keys, private keys and secret assignments are
masked while the evidence stays readable.

**Platform report templates + filing gate.** `report --platform
generic|bugcrowd|sherlock|hackerone` renders each platform's section
layout. A verified finding renders only when complete (title, real
severity, a human summary beyond the scanner stub, evidence) —
incomplete ones are listed in `HELD-BACK.md` with what is missing
instead of being filed half-ready.

This v0.4 lives in its own repository; v0.1–v0.3 stay untouched in
theirs.

## What's new in v0.5

**Two new lanes, both from the house warehouse.**

*AI / LLM lane* — a `llm-prompt-injection` playbook drives the
warehouse's garak against a model REST endpoint (transcripts are
leads; a human judges which probe truly broke the instruction
hierarchy), plus a manual-only `llm-rag` playbook for retrieval /
vector weaknesses (cross-tenant leakage, index poisoning).

*Web3 lane* — `freeday contract <src-dir>` statically scans Solidity
sources with ten fatal-first patterns (tx.origin auth, delegatecall,
selfdestruct, value-carrying low-level calls, weak randomness,
unprotected initialize, unlimited self-approval, …). Local-only, no
network. Every hit lands as a lead tagged with its loss class; the
paired `web3-contract` playbook carries the manual sweep order —
drain paths first, then other users' money, takeover, unlimited
spend — and the house rule that documented intended behaviour kills
a candidate before any PoC is built.

Playbook count is now 31. This v0.5 lives in its own repository;
v0.1–v0.4 stay untouched in theirs.

## Status

v0.5.0 — AI/LLM lane + Web3 contract lane on top of the v0.4 quality layer. The fatal-first doctrine
applies when operating it: hunt the largest loss class first (pooled
fund drains, other users' money, mass takeover, unlimited spending,
credit without equivalent payment), prove it, then sweep the rest.
