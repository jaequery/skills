# Issue tracker: Fredrin

Issues and PRDs for this repo live as **Fredrin tickets** — kanban cards that each
run through a single AI Worker in their own branch and worktree (`backlog →
planning → building → review → completed`). Use the `fredrin` CLI for all
operations; it is already authenticated inside any Fredrin terminal (it supplies
the base URL + token from `FREDRIN_API`/`FREDRIN_TOKEN`). A Fredrin ticket is
**not** a GitHub Issue — never substitute `gh issue create`.

Two CLIs, picked by where you are (see the `fredrin` skill's `SKILL.md`):

- **Global `fredrin`** — on `PATH` in every Fredrin terminal; works with no ticket
  bound (`fredrin tickets …`, `fredrin goals …`). This is what these skills use.
- **Per-ticket `./.fredrin/fredrin`** — exists only inside a ticket's worktree and
  acts on the current ticket via the `ticket` noun (`./.fredrin/fredrin ticket get`).

## Conventions

- **Create a ticket**: `fredrin tickets create '<json>'` — lands in the Backlog of
  `$FREDRIN_PROJECT`. The body is `{ title, description?, plan?, dependsOn?,
  attachments? }`. For multi-line markdown, never hand-escape — build the JSON with
  `jq --rawfile` (see the publish section below).
- **Read a ticket**: `fredrin tickets get <id>` (accepts a `FRED-…` identifier or a
  cuid). Pull its relevance-scoped context pack with `fredrin tickets context <id>`.
- **List tickets**: `fredrin tickets list [project]` (defaults to `$FREDRIN_PROJECT`).
- **Comment on a ticket**: `fredrin raw POST "tickets/<id>/comments" '{"body":"…"}'`.
- **Apply / remove labels**: labels are replace-all — `fredrin raw PATCH
  "tickets/<id>" '{"labelIds":["…","…"]}'` (send the complete desired set). List a
  workspace's labels with `fredrin raw GET "workspaces/<wsId>/labels"`; create one
  with `POST` (`{ name, color }`, `color` = `^#[0-9a-fA-F]{6}$`).
- **Move across the board**: you rarely do this by hand — the column is driven by
  deterministic signals (running a Worker → Building, session end → Review, PR merge
  → Completed). To move explicitly: `fredrin raw POST "tickets/<id>/move"
  '{"toStatusId":"…"}'`.
- **Start a Worker (claim + run)**: `fredrin tickets start <id>` (aliases `build`,
  `run`). This spawns the ticket's AI session in a fresh branch + worktree.

Infer the project from `$FREDRIN_PROJECT` (set in every Fredrin terminal); override
per call with `"projectId"` in the create body. There is no repo-inference step —
Fredrin already knows which project this terminal belongs to.

## Pull requests as a triage surface

**PRs as a request surface: no.** In Fredrin a PR is the *output* of a ticket
(opened when a Worker finishes, merged by the human to auto-complete the ticket), not
an inbound request queue. External contributions still arrive on GitHub; if this repo
treats external PRs as feature requests, triage them with `gh pr …` and, for each one
worth actioning, **publish a Fredrin ticket** (below) that references the PR — the
ticket, not the PR, is the unit a Worker runs.

## When a skill says "publish to the issue tracker"

Create a Fredrin ticket with `fredrin tickets create`. When the ticket carries a
plan, use the five canonical H2 sections in order — `## Outcome`,
`## Acceptance checks` (a `- [ ]` task-list, ≥1 runnable/observable check),
`## Touchpoints`, `## Constraints`, `## Open questions`. The ticket lands in the
**Backlog**; a human presses Run (or a skill calls `fredrin tickets start`) to
dispatch its Worker.

Never hand-escape markdown into the JSON string — a backslashed backtick corrupts
every code span. Write each field to a file with a **quoted** heredoc (`<<'EOF'` —
backticks verbatim), then assemble the body with `jq --rawfile`:

```bash
cat > /tmp/desc.md <<'EOF'
Users bounce between /login and /. Reproduce, then fix the redirect.

Acceptance: a signed-in user hitting /login lands on /dashboard.
EOF
cat > /tmp/plan.md <<'EOF'
## Outcome
Signed-in users never see /login.
## Acceptance checks
- [ ] curl -I /login as an authed user returns 302 to /dashboard
## Touchpoints
- src/middleware.ts
## Constraints
- Keep the existing unauthenticated redirect to /login intact.
## Open questions
- None.
EOF
body="$(jq -n \
  --arg title 'Fix login redirect loop' \
  --rawfile description /tmp/desc.md \
  --rawfile plan /tmp/plan.md \
  '{title:$title, description:$description, plan:$plan}')"
fredrin tickets create "$body"
```

**Dependencies at create.** To declare that a new ticket is blocked by existing
ones, add `"dependsOn":["<ticketId>", …]` to the body — each edge means *this new
ticket is BLOCKED BY that one*. Invalid ids are skipped (never fail the create), so
resolve real ids first with `fredrin tickets list`.

**Read back and self-heal.** The create response echoes the stored `description`/
`plan`. Scan it for escape artifacts (`` \` ``, literal `\n`, doubled backslashes);
if present, PATCH the corrected text immediately (`fredrin raw PATCH "tickets/<id>"
…`). Never leave a corrupted ticket on the board.

## When a skill says "fetch the relevant ticket"

- Inside a ticket's worktree, the current ticket: `./.fredrin/fredrin ticket get`.
- Any ticket, from anywhere: `fredrin tickets get <id>` (`FRED-…` identifier or cuid).
- Its scoped Project-Context slice (the concepts + decisions it touches):
  `fredrin tickets context <id>`.

These return the same `{ ok, data }` envelope as every `fredrin` call — check `ok`
before using `data`. The user will normally pass the identifier or a title to match;
resolve a title to an id with `fredrin tickets list` before reading.

## Wayfinding operations

Used by `/wayfinder`. In Fredrin the **map** is a **Goal** (a named, colored grouping
of tickets — a milestone/epic) and each **child** ticket is a normal board ticket
assigned to it. Many tickets per goal, many goals per ticket; the board stays flat.

- **Map**: `fredrin goals create '{"name":"<effort>","description":"<the Notes /
  Decisions-so-far / Fog body>"}'` — the goal's `description` holds the map body.
  List a project's goals with `fredrin goals list`.
- **Child ticket**: publish a ticket (above), then file it into the map with
  `fredrin goals assign <goalId> <ticketId> [ticketId…]` (idempotent). The ticket
  type (`research`/`prototype`/`grilling`/`task`) rides in a label or the description;
  its `Status:` is the board column (Backlog = open, Building = claimed, Completed =
  resolved).
- **Blocking**: Fredrin's native ticket dependencies — declare them at create with
  `"dependsOn":["<blockerId>"]`, or wire an edge afterward with `fredrin raw POST
  "tickets/<child>/dependencies" '{"blockingTicketId":"<blocker>"}'` (this child is
  blocked by `<blocker>`). A child is unblocked when every blocker is Completed;
  Fredrin gates dispatch on open blockers for you.
- **Frontier query**: the ready-to-claim tickets are the Backlog tickets in the goal
  with no open blocker and no running Worker — `fredrin tickets list` filtered to the
  goal's members; first in board order wins. (A ticket with `autoBlockedByDeps` still
  set is parked behind a blocker — skip it.)
- **Claim**: `fredrin tickets start <ticketId>` — spawns the Worker in a fresh
  branch + worktree; this is the session's first write.
- **Resolve**: the Worker's session ending moves the ticket to Review automatically
  (the human ships it to Completed, or a merged PR auto-completes it). To record a
  wayfinding answer, `fredrin raw POST "tickets/<id>/comments" '{"body":"<answer>"}'`,
  then append a context pointer to the map with `fredrin raw PATCH "goals/<goalId>"
  '{"description":"…updated Decisions-so-far…"}'`.

## Triage labels

The skills speak in five canonical triage roles. Fredrin models these as **labels**,
not board columns — the columns (`backlog`/`planning`/`building`/`review`/
`completed`) are pipeline-owned and driven by deterministic signals, so overloading
them with triage state would fight the board. Map each role to a workspace label:

| Role in mattpocock/skills | Fredrin label (create if missing) | Meaning                                   |
| ------------------------- | --------------------------------- | ----------------------------------------- |
| `needs-triage`            | `needs-triage`                    | Maintainer needs to evaluate this ticket  |
| `needs-info`              | `needs-info`                      | Waiting on reporter for more information  |
| `ready-for-agent`         | `ready-for-agent`                 | Fully specified — a Worker can pick it up |
| `ready-for-human`         | `ready-for-human`                 | Needs human implementation                |
| `wontfix`                 | `wontfix`                         | Will not be actioned                      |

Apply with the replace-all `labelIds` PATCH above (list/create labels via
`workspaces/<wsId>/labels`). Note the natural overlap: a `ready-for-agent` ticket is
exactly one you can `fredrin tickets start` unattended. Edit the right-hand column to
match whatever label vocabulary this workspace already uses.
