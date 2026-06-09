---
name: kiss:security-audit
description: Security-review a target repo or module — fan out parallel read-only sweeps, verify findings, severity-rank them, and output as a Markdown report, CSV, and/or an Asana board. Asana output needs the claude.ai Asana connector; CSV/Markdown need no external tools.
user-invocable: true
allowed-tools: Read, Grep, Glob, Bash, Agent, Write
argument-hint: "[path | module | owner/repo — defaults to current repo]"
---

# Security Audit

You are running a security review of a codebase and turning the result into shareable artifacts.
Work through the steps in order. Be methodical — breadth comes from parallel sweeps, trust comes from
verifying findings before you report them, and the output is only as good as the severity ranking.

This skill is **read-only with respect to the target code**. The only things you ever create are the
report artifacts (CSV / Markdown) and, if asked, the Asana board or GitHub issues. Never modify, delete,
or commit the code under review.

## Step 1: Scope the target

Determine what to review from `$ARGUMENTS`:

- A path or module/crate name (e.g. `authenticator-service/src/api`) → scope to that subtree.
- An `owner/repo` string → the review runs against a checkout; if you are not already inside it, ask
  the user to point you at the local checkout (this skill reads files, it does not clone).
- Nothing → default to the current repository root.

Confirm the resolved scope and the current branch with the user before doing real work:

```bash
git rev-parse --abbrev-ref HEAD 2>/dev/null
git -C . rev-parse --show-toplevel 2>/dev/null
```

Then take a fast inventory so the sweeps are tailored to the stack — do not deep-read yet:

```bash
git ls-files | sed 's/.*\.//' | sort | uniq -c | sort -rn | head -20   # dominant file types
ls -1                                                                   # manifests at root
```

Identify the language/framework, the manifest/lockfile (Cargo.lock, package-lock.json, go.sum, …),
and what kind of thing this is (auth service, web app, CLI, library, infra). State your read of the
scope and stack back to the user in one or two sentences.

## Step 2: Choose the review dimensions

Cover these dimensions by default, dropping any that plainly do not apply and adding stack-specific ones:

- **Secrets & sensitive-data exposure** — committed credentials/keys/tokens, and **git history** (removed
  ≠ gone), CI logs, config and k8s manifests, seed/test data.
- **AuthN / AuthZ logic** — login, token issue/verify, session/refresh handling, multi-tenant scoping,
  privilege checks, account state transitions.
- **Injection & input validation** — SQL/command injection, **SSRF** (user/DB-controlled outbound URLs),
  path traversal, deserialization, open redirect, header injection, unbounded body/DoS.
- **Crypto & token handling** — algorithm pinning (JWT `alg` confusion), key management, randomness,
  constant-time comparisons, hashing of passwords/keys.
- **Dependencies & supply chain** — known CVEs at the *locked* versions, git/branch deps, unpinned CI
  actions, non-blocking scanners.
- **Deployment & infra hardening** — TLS posture, CORS, rate limiting / brute-force protection,
  secrets-in-logs, container `securityContext`, image pinning, NetworkPolicies, CI/CD that can reach prod.

Decide breadth by size:

- **Small module / single file** → review it inline yourself; skip the fan-out.
- **Repo / service** → fan out one read-only `Agent` sweep per dimension (Step 3) **and** deep-read the
  core security paths yourself in parallel. Delegation gives coverage; your own read gives judgment.

## Step 3: Run the sweeps

For a repo/service, spawn the dimension sweeps as parallel `Agent` sub-agents in a single message (and,
where a manifest exists, a dependency/CVE sweep that may use web search). Each sub-agent prompt must say:

- **Read-only**: do not modify, create, or delete files; do not commit. (For the dependency sweep: do
  not install tools either.)
- **Cite evidence**: every finding needs a real `file:line` (or manifest line) and a snippet. No
  speculation — only what the files actually show. Redact the middle of any real secret value.
- **Return structured data, not prose**: the sub-agent's final message *is* the result. For each finding:
  title, suggested severity (Critical/High/Medium/Low/Info), location, evidence, risk/exploit scenario,
  and confidence (certain / likely / needs-human-verification).
- **End with a "Checked and clean" list** of the areas examined that were fine — so coverage is auditable,
  not just the hits.

While the sweeps run, personally deep-read the highest-value targets — the actual auth/crypto code,
request entry points, the authorization extractor/middleware, and any newly added subsystem. Do not
delegate the judgment calls.

## Step 4: Verify and consolidate

This is the step that separates a useful report from a noisy one.

- **Independently verify every Critical and High finding** against the real code/files before it goes in
  the report. Re-open the cited lines; confirm the exploit path and the privilege required. Downgrade or
  drop anything that does not hold up. Treat single-pass sub-agent claims as leads, not conclusions.
- **De-duplicate** findings that several sweeps surfaced; keep the best-evidenced version.
- **Assign a final severity** from impact × exploitability, and record caveats that change it (feature
  flags, deployment topology, "needs-human-verification"). A real issue gated behind an unused feature is
  not a High.
- **Note the strengths too** — what the codebase does well — so the report is balanced and the team knows
  where *not* to spend effort.

Give every finding a stable ID by severity: `C1`, `H1…Hn`, `M1…Mn`, `L1…Ln`. These IDs must stay constant
across the Markdown, CSV, and Asana outputs so they cross-reference.

## Step 5: Present the findings summary

Show the user, in chat, a severity-ranked summary:

1. A one-paragraph **headline** — the overall posture and the few things that actually matter.
2. A summary table:

   ```
   | ID | Severity | Title                                            | Location                |
   |----|----------|--------------------------------------------------|-------------------------|
   | C1 | Critical | Prod credentials committed + in git history      | k8s/**/configmap.yaml   |
   | H1 | High     | SSRF forwards bearer token to customer URL        | api/consumer_*.rs:155   |
   ```

3. Per-finding detail, grouped by severity, each with **Source** (file:line/manifest), **Severity**
   (+ confidence/caveat), **Risk**, and **Recommendation**.
4. A short **strengths** list.

Then ask which output(s) the user wants — **Markdown report file**, **CSV**, **Asana board**, **GitHub
issues**, or several. The chat summary above already covers "Markdown shown inline"; only write a file
if asked.

## Step 6: Output — CSV

Write one row per finding with a header. Build the CSV with the `Write` tool (not `echo`) so quoting is
safe. Columns:

```
id,severity,title,location,risk,recommendation,confidence,status
```

Rules:
- Wrap every field in double quotes; escape embedded double quotes by doubling them (`"` → `""`); keep
  each record on one line (replace newlines in text with `; `).
- Default filename `security-audit-<target>-<YYYY-MM-DD>.csv` in the repo root (get the date with
  `date +%F` — do not guess it). If the file exists, ask before overwriting.
- `status` starts as `open`.

Tell the user the path and row count.

## Step 7: Output — Asana board

The Asana connector (`mcp__claude_ai_Asana__*`) must be authenticated. If a call fails with an auth
error, tell the user to run `/mcp` → authenticate `claude.ai Asana`, then return.

1. **Resolve context**: call `get_me` for the assignee GID (or use `"me"`), and `get_teams` /
   `search_objects` (resource_type `team`) to pick the team to create the board under. Confirm the board
   name and team with the user.

2. **Create the board** with one section per severity present:

   ```
   create_project(name, team, default_view="board", privacy_setting="public_to_workspace",
                  sections=[{sectionName:"Critical"},{sectionName:"High"},
                            {sectionName:"Medium"},{sectionName:"Low / Info"}])
   ```

   Capture the project GID and each section GID from the response (`sections_created.succeeded[]`).

3. **Categorization custom field — read this before promising it.** Setting a workspace/library custom
   field (e.g. a "Category" enum) on tasks requires that field to already be **on the project**. The
   Asana MCP tools **cannot attach a library field to a freshly created project**: passing
   `create_project`'s project-level `custom_fields`, or the project-edit `customFieldInfos`, leaves the
   project's `custom_field_settings` empty. Verify with:

   ```
   get_project(project_id, opt_fields="custom_field_settings.custom_field.gid,custom_field_settings.custom_field.name")
   ```

   - If the field **is** present (e.g. you created the board from a template that carries it), set it on
     each task via `custom_fields` using the **option GID**, never the display name.
   - If it is **not** present (the common case for a new board), do **not** keep guessing — embed the
     categorization as a line in each task description (e.g. `Category: <value>`) and tell the user the
     one-click fix: open the board → **Customize → Add field → <field>**, after which you can bulk-set all
     stories with a single `update_tasks` call. Do **not** pollute an unrelated board just to borrow its
     field.

4. **Create the stories** with `create_tasks` in batches (≤50 per call; one call per severity reads
   cleanly). For each task set `section_id`, `default_assignee` (or per-task `assignee`), and `html_notes`
   with the finding detail. Build `html_notes` as well-formed XML rooted at a single `<body>`, using only
   `<strong> <em> <code> <ul> <li> <ol> <a> <blockquote> <pre> <h1> <h2>`; escape `<`, `>`, `&` in text.
   A clean shape:

   ```
   <body><strong>{one-line infraction}</strong><ul>
     <li><strong>Source:</strong> {file:line}</li>
     <li><strong>Severity:</strong> {sev + confidence}</li>
     <li><strong>Risk:</strong> {impact}</li>
     <li><strong>Recommendation:</strong> {fix}</li>
   </ul></body>
   ```

   If `create_tasks` returns anything in `failed[]`, surface it verbatim and stop — do not silently
   continue. (A `server_error` is transient; retry that task once.)

5. **Report** the board permalink and the per-severity task counts.

## Step 8: Output — GitHub issues (optional)

If asked, create one issue per finding with `gh issue create --title "{ID} — {title}" --body-file <tmp>`
and a `security` + severity label. Confirm the repo and that the user wants issues filed publicly before
creating them — issues are outward-facing.

## Step 9: Final summary

Print a recap:

- Target and branch reviewed; finding counts by severity.
- Artifacts produced — CSV path, Asana board URL, issue links — each with its location.
- The **top 3 fastest high-value fixes** so the team has an obvious starting point.
- Any finding still marked `needs-human-verification` that the user should confirm.

## Guardrails

- **Read-only on the target.** Never edit, delete, refactor, or commit the code under review. The only
  writes are report artifacts and the Asana board / issues you were explicitly asked to create.
- **Verify before you escalate.** No finding ships at Critical/High without you re-reading the cited code.
  Mark confidence honestly; never assert a CVE or severity you did not check.
- **Never paste real secrets** into the report, CSV, Asana, or issues. Reference `file:line` and redact
  values — surfacing a secret in a new place is its own exposure.
- **Asana enum fields are set by option GID only** — a wrong GID silently corrupts state. If a library
  field cannot be attached to a new board, embed the value in the description and tell the user the UI
  step rather than forcing it.
- **Confirm outward-facing creation.** Creating an Asana board or filing GitHub issues is visible to
  others; confirm scope/destination with the user first.
- **Sub-agents return data, not chat.** Tell each one its final message is the structured result, that it
  is read-only, and that every claim needs `file:line` evidence.
