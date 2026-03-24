---
name: feature-traffic-report
description: Generate an HTML traffic-map report for a RHAISTRAT feature showing delivery pipeline health, epic progress, blockers, and repo topology.
user-invocable: true
argument: RHAISTRAT feature issue key (e.g. "RHAISTRAT-1201")
---

# Feature Traffic Report

Generate a self-contained HTML report at `reports/<FEATURE-ID>.html` that visualizes the delivery pipeline for a RHAISTRAT feature as a traffic map — showing which GitHub repos are involved, how work flows between them (upstream → midstream → final destination), and where traffic is jammed.

## Arguments

Takes a single argument: a **RHAISTRAT feature issue key** (e.g. `RHAISTRAT-1201`). If not provided, ask the user before proceeding.

---

## Workflow

### Phase 1: Fetch the Feature

1. Use `jira_get_issue` with `fields=*all` to fetch the RHAISTRAT feature.
2. Extract: summary, status, description, labels, fix_versions, components, assignee, issue links, and any status update fields (look for `customfield_10814` which contains weekly status notes).
3. Note all linked issues, especially:
   - Issues it **blocks** or is **blocked by**
   - Issues it **causes** (regression ripple effects)
   - Related UX, docs, or QE epics in other projects

### Phase 2: Fetch Child Epics

1. Search for direct children: `project = RHOAIENG AND issuetype = Epic AND parent = <FEATURE-KEY>`
2. Also search by text if the direct parent search misses items: `project = RHOAIENG AND issuetype = Epic AND text ~ "<feature-summary-keywords>"`
3. Filter to only epics whose `parent.key` matches the RHAISTRAT feature key.
4. For each epic, capture: key, summary, status, priority, assignee, components, labels, created, updated dates.

### Phase 3: Fetch Child Issues for Each Epic

For each epic found in Phase 2, search: `project = RHOAIENG AND parent = <EPIC-KEY>`

Capture for each child issue: key, summary, status (name + category), issuetype, priority, assignee, created, updated.

Categorize issues:
- **Done**: status category = "Done" (Closed, Resolved)
- **Active**: status category = "In Progress" (In Progress, Review)
- **Backlog**: status category = "To Do" (New, Backlog, To Do)
- **Blocked**: issues explicitly marked as Blocker priority OR linked as blocked

Flag as **stale** if: status is In Progress AND last updated > 7 days ago.
Flag as **unassigned** if: assignee is null/Unassigned AND status is not Done.

### Phase 4: Identify GitHub Repositories

Using the epic summaries, component names, and labels as signals, fuzzy-match against the architecture-context component docs at `../architecture-context/architecture/rhoai-3.4/` to identify which GitHub repos are involved.

**Matching strategy:**
1. Read the component `.md` files that semantically relate to the epics (e.g., if epics mention "MaaS", "API key", "model serving" — read `models-as-a-service.md`, `odh-dashboard.md`, etc.)
2. Extract the `Repository:` field from each matching `.md` file
3. For components that live in a fork (red-hat-data-services org) vs. the upstream community repo, note both if relevant

**Always include** `opendatahub-io/odh-dashboard` (this repo) as the final destination.

**Classify each repo into a lane:**
- **Upstream / External**: community repos (kserve-io, kubeflow, etc.) or external service dependencies (Authorino, Kuadrant)
- **Midstream / Red Hat**: `red-hat-data-services/*` or `opendatahub-io/*` forks/own repos
- **Final Destination**: `opendatahub-io/odh-dashboard` (always)

**Present the repo list to the user for validation before searching GitHub.** Show:
- Repo URL / org/name
- Lane classification
- Rationale for inclusion

Ask: "Are these the right repos? Any to add or remove?"

### Phase 5: Search GitHub PRs (if `gh auth` is available)

First check: `gh auth status` — if unauthenticated, skip this phase and note it in the report.

If authenticated, for each repo:

**Open PRs (potential blockers):**
```
gh pr list --repo <org/repo> --state=open --limit=50 \
  --json title,number,url,createdAt,updatedAt,author,labels,headRefName
```
Flag as stale if: open AND last updated > 7 days ago.

**Recently closed PRs (last 30 days):**
```
gh pr list --repo <org/repo> --state=closed --limit=50 \
  --json title,number,url,createdAt,mergedAt,author
```
Filter to `mergedAt` within the last 30 days.

**Relevance matching** — a PR is relevant to this feature if ANY of the following match (case-insensitive):
1. Exact match: PR title or body contains a RHOAIENG or RHAISTRAT issue key from this feature's hierarchy
2. Fuzzy match: PR title contains 2+ significant keywords from the epic/feature summaries (e.g., "api key", "maas", "token endpoint")
3. Branch name contains a Jira issue key from the hierarchy

For each relevant PR, capture: title, number, URL, state, staleness, repo.

### Phase 6: Calculate Metrics

For each epic:
- **Progress**: done_count / total_count as a percentage
- **Age**: days since epic created date
- **Health**:
  - GREEN: ≥70% done, no blockers, no stale items
  - YELLOW: active work, some items waiting, or stale items present
  - RED: blockers present, epic unassigned, or >30 days with <40% progress

**Stale items** (flag these prominently): In Progress > 7 days AND no update in last 3+ days.

**Overall feature health**: aggregate of epic health + blocker count + unassigned epics.

### Phase 7: Infer Repo Topology

Based on the epics and their components, determine the dependency flow:
- Which repos have work that must complete before others can proceed?
- Which repos are external dependencies (no Jira issues, just consumed)?
- What is the "critical path" through the topology?

Draw connections:
- `A → B` means work in A flows into / unblocks B
- Label connections with the nature of the dependency (e.g., "API key stream", "auth gateway dep", "CR config")
- Mark any connection where a blocker exists

### Phase 8: Generate the HTML Report

Write a self-contained HTML file to `reports/<FEATURE-KEY>.html`.

**Report structure:**

1. **Header**: Feature key, title (linked to Jira), badges (version, labels, status), owner/PM, last updated.

2. **Progress Summary Card**: Donut SVG chart (done/active/remaining), stat cards (Done count, In Progress, Backlog, Blockers, Days active).

3. **Status Notes Banner**: If the feature has status update text (weekly notes), display it prominently.

4. **Delivery Pipeline (Traffic Map)**: SVG topology with:
   - Three zone columns: Upstream/External | Midstream/Red Hat | Final Destination
   - Zone headers matching SVG proportions
   - Nodes for each repo/component, styled with:
     - Traffic light dot (green/yellow/red) indicating health
     - Progress bar (if Jira epics cover this repo)
     - Badge pills showing blockers, unassigned state, review count
     - Glow animation for active nodes
   - Roads (thick stroked SVG paths) connecting nodes with animated dashed overlays
   - Blocker indicator (pulsing red circle with `!`) on any connection with active blockers
   - Road labels describing the work stream name

5. **Epic Progress**: Two-column grid of epic cards, each with:
   - Key, title, status dot, priority
   - Progress bar (% done)
   - Breakdown counts (Done / Active / Backlog / Blocked)
   - Active issues listed by key
   - Footer pills: assignee, repo, age, warnings

6. **Traffic Signals** (6-card grid):
   - RED: Active blocker bugs (with description of impact)
   - RED: Blocked features / external dependencies
   - YELLOW: Warnings (unassigned epics, stale items, security concerns, not-started required work)
   - GREEN: What is flowing well (completed work highlights)
   - YELLOW: Related streams needing attention (UX, docs, other teams)
   - BLUE: GitHub PR status (or auth failure notice with repos to watch)

7. **Footer**: Generation date, Jira link, architecture-context version used, how to re-run.

**Visual design requirements:**
- Dark theme: background `#0d1117`, surface `#161b22`
- Animated SVG traffic flow: `stroke-dasharray` animation on road paths
- Active nodes have pulsing glow filter
- Blocker indicators pulse with red animation
- Color coding: green (#3fb950) = done/healthy, yellow (#d29922) = active/caution, red (#f85149) = blocked, blue (#58a6ff) = destination
- All Jira issue keys link to `https://redhat.atlassian.net/browse/<KEY>`
- Self-contained: no external CDN dependencies

**Do NOT show individual issues in the topology SVG** — the map shows repos/components as nodes, not tickets. Issues appear only in the signal cards and epic detail sections.

---

## Notes on Jira Project Structure

- **RHAISTRAT**: Features (high-level, strategic). Use `parent = <RHAISTRAT-KEY>` to find RHOAIENG epics.
- **RHOAIENG**: Epics, Stories, Tasks, Bugs (engineering execution). Use `parent = <RHOAIENG-EPIC>` to find children.
- **RHOAIUX**: UX/design epics — check these as "related" via issue links.
- **RHAIENG**: Docs/CCS epics — check these as "related" via issue links.

## Example Invocation

```
/feature-traffic-report RHAISTRAT-1201
```

Output: `reports/RHAISTRAT-1201.html`
