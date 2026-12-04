# filter-lists

Block and allow lists for the UniFi gateway (UCG Fiber). This will replace [c00se/blocklist](https://github.com/c00se/blocklist) and [c00se/whitelist](https://github.com/c00se/whitelist).

**Status: scope only, nothing built.** Scope agreed 2026-12-04. This folder moves to `workspace/network/filter-lists` once the `network` repo exists (see [6](#6)).

| Contents | |
|---|---|
| [1](#1) | Layout |
| [2](#2) | Build steps |
| [3](#3) | Output and size cap |
| [4](#4) | Where UniFi reads it |
| [5](#5) | Cutover in UniFi |
| [6](#6) | Home and ADR |
| [7](#7) | Open items and risks |
| [8](#8) | Decisions |

&nbsp;

## 1

**Layout.** One entry per line. `#` comments and blank lines are ignored.

| File | Holds |
|---|---|
| `blocklists/blocklist-ips.txt` | IPv4 addresses and CIDRs to block |
| `blocklists/blocklist-hostnames.txt` | Hostnames to block |
| `blocklists/blocklist-lists.txt` | Raw URLs of third-party block lists, in priority order |
| `allowlists/allowlist-ips.txt` | IPs that are always allowed |
| `allowlists/allowlist-hostnames.txt` | Hostnames that are always allowed (starts from today's `whitelist.txt`) |
| `allowlists/allowlist-lists.txt` | Raw URLs of public false-positive lists |

The files on `main` still use the old draft names (`blacklists/`, `whitelists/`). They're renamed when the build is written.

&nbsp;

## 2

**Build steps.** This is a rebuild from the draft, not a copy of `blocklist/tools/build.py`. Only the list data is carried over.

| Step | What happens |
|---|---|
| 1. Fetch | Read every URL in `blocklist-lists.txt` and `allowlist-lists.txt` |
| 2. Validate | Keep valid IPv4, CIDR and hostname lines; drop the rest and log them |
| 3. Merge block | Remote block entries + `blocklist-ips.txt` + `blocklist-hostnames.txt`, de-duplicated, in priority order |
| 4. Merge allow | Remote allow entries + `allowlist-ips.txt` + `allowlist-hostnames.txt` |
| 5. Subtract | Remove allowed entries from the blocklists |
| 6. Publish | Split, cap and push the files to the public output repo ([3](#3), [4](#4)) |

&nbsp;

## 3

**Output and size cap.**

| Rule | Value |
|---|---|
| Split | Files of at most 95,000 entries, filled in priority order, so `-01` holds the most important entries |
| Total cap | 450,000 entries across every published file, allowlist included. Lower it to about 400,000 during the cutover ([5](#5)) |
| Over the cap | Not published. The summary file lists what was cut, by source |

Reported UniFi limits (community reports, not tested here): about 100,000 entries per list and 500,000 across all lists.

&nbsp;

## 4

**Where UniFi reads it.** UniFi Dynamic lists fetch a plain HTTPS URL with no token.

| Part | Visibility |
|---|---|
| Sources (this folder) | Private |
| Built files | Public output-only repo. The build pushes only the files UniFi reads |

This answers Q6.1 in Task 6 (option B). The built allowlist is public, so it shows which services are in use.

&nbsp;

## 5

**Cutover in UniFi.** New lists and policies go in alongside the current ones, traffic switches over, then the old ones are deleted.

| Step | |
|---|---|
| 1 | New Dynamic lists pointing at the output repo, plus new policies in each of the 13 zones, in the same order as today: allow, then IP block, then hostname block |
| 2 | Switch over, then delete `IP-BLOCKLIST`, `DOM-BLOCKLIST`, `DOM-WHITELIST` and policies E-00, E-03a and E-03b |
| 3 | Archive `c00se/blocklist` and `c00se/whitelist` when you say so |

While both sets are live, every entry counts twice against the 500,000 limit. Today's lists hold about 58,000, so the cap for the first run is about 400,000.

&nbsp;

## 6

**Home and ADR.**

| Item | Plan |
|---|---|
| Sources | New repo `c00se/network`, at `workspace/network/filter-lists` |
| Output | A new public output-only repo |
| ADR | One ADR in `docs/adr` covers the `network` repo, the output repo and retiring `blocklist` and `whitelist` (R14). It must be merged before the repos are created |
| Rules | The `network` repo gets a row in "Where things live" in `agent-files/AGENTS.md` and in `workspace/CLAUDE.md` |

&nbsp;

## 7

**Open items and risks.**

- **The hostname block works by IP.** Blocking a name blocks every site on its CDN IP. More names mean more breakages: Plex, iCloud, Google Play and 7plus broke this way on 2026-12-03. The shared-hosting rule in `blocklist` (never block names under GitHub Pages, Vercel …) needs a decision for the rebuild.
- **Public false-positive list URLs:** to be researched from primary sources. None are added without your approval.
- **Not checked:** whether `c00se/network` already exists. `gh` wasn't logged in on 2026-12-04.
- **Untested:** the UniFi size limits, and how UniFi behaves when a list is over them.

&nbsp;

## 8

**Decisions** (2026-12-04)

| # | Question | Answer |
|---|---|---|
| 1 | How does it replace `blocklist` and `whitelist`? | Rebuild from the draft |
| 2 | Names | `blocklist` / `allowlist` |
| 3 | Where UniFi reads it | Private sources, public output-only repo |
| 4 | Remote allowlists at launch | Public false-positive lists |
| 5 | Output size | Capped to fit, 450,000 in total |
| 6 | Home | New repo `workspace/network` |
| 7 | Cutover | New lists alongside, then delete the old ones |
