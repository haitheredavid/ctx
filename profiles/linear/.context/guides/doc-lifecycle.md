# Doc Lifecycle

Where briefs, designs, specs, and other in-flight docs live, and when they close.
Profile: `linear` - docs are Linear issues; a Backlog issue is a draft and the `doc-accepted` label accepts it.
The Linear workspace, team, and project are named in `AGENTS.md` under `## Tracker`.

## Drafts

| Stage  | Issue title               | Label        | Parent issue                                        |
| ------ | ------------------------- | ------------ | --------------------------------------------------- |
| Brief  | `Brief: <title>`          | `doc-brief`  | none                                                |
| Design | `Design <n>: <title>`     | `doc-design` | the brief                                           |
| Spec   | `Spec <n>.<row>: <title>` | `doc-spec`   | its design, or the brief when the design is skipped |

- A draft is an issue in the team's Backlog state with its `doc-*` label and without `doc-accepted`. The issue description is the doc.
- `<n>` is the next unused number among the brief's sub-issues titled `Design <n>:`, counting 1, 2, 3 in creation order; numbers are never reused.
- `<row>` is the spec's row in its design's work breakdown. A spec written without a design is `Spec 0.1`.
- Create a draft with the Linear MCP `save_issue`: `team` and `project` from `## Tracker`, the title above, `labels` with the stage label, `state` `Backlog`, `parentId` per the table, `assignee` the author.
- Agents without Linear MCP access write the body to `.context/drafts/YYYYMMDD-<slug>/` as `brief.md`, `design-<n>-<slug>.md`, or `spec-<n>.<row>-<slug>.md` and return the path. The calling agent creates the issue from that file, then deletes the file. `.context/drafts/` is gitignored.
- Slugs are lowercase words joined by hyphens.

## Review and acceptance

- Reviewers comment on the issue. The author edits the description until acceptance.
- The brief's approver accepts a brief, design, or spec by adding `doc-accepted` and moving the issue to Todo. The label freezes the description.
- The approver accepts a brief only when it passes [Gate 1](writing-briefs.md#gate-1-brief-to-design).
- After acceptance, record changes in comments beginning `**Amendment:**`; later amendments override earlier text.
- A material amendment takes effect when the brief's approver approves it in a reply.
  Repeat the affected gates before dependent implementation continues.
- Implementation PR footer: `**Issue:** Closes <KEY-N> | **Spec:** Refs <KEY-N>`; drop either part when there is none.
  The PR that completes a spec uses `Closes` for it. Linear links the PR from these words and moves the issue with the PR.

## Lifecycle

- A spec issue moves to Done when the PR that completes it merges. Partial implementation PRs use `Refs`.
- The brief and every design stay open until the last spec under the brief is Done; then move them to Done together.
- Issue state tracks progress. Never copy a status table into a description.
- Before closing the brief, comment the result of each goal check (`G1: pass (4.2 s)`); write `pending: <how and when measured>` for checks that need production data.
- Before closing the brief, move still-current decisions to the `## Durable Decisions` section of `.context/project-context.md` in a context PR.
- To cancel work, comment the rationale and move the brief, designs, and specs to Canceled.
- To split a spec, amend the design: mark the original row `cancelled`, add rows with new unused row IDs, and update dependencies.
  Move the superseded spec issue to Canceled. Designless work needing a split first adds a design.

## Other docs

- Plans and findings: Linear documents in the project (`save_document` with `project`), or a comment on the issue they serve.
- Progress and status: issue state, issue comments, and PR bodies.
- Root scratch files (`PLAN.md`, `TODO.md`, `NOTES.md`, `SCRATCH.md`) are one-session and gitignored. A plan worth keeping graduates into a Linear issue, a Linear document, or a PR description.

## Retrieval

- While a doc issue is open, its accepted description plus its `**Amendment:**` comments is authoritative.
  Read both: `get_issue` for the description, `list_comments` for the comments.
  Agents without Linear MCP access get both from the caller.
- A Done or Canceled doc issue is historical evidence, not current instructions.
  Load it only for historical investigation or when open work links it, and verify claims against current code and durable guides.
- Files under `.context/active/` predate this profile. Each one is authoritative while it exists; never add new ones.

## Agents

- Read the open chain before implementing: brief, design when present, and spec issues with their amendment comments.
- Never edit an accepted doc issue's description.
- Create draft issues and documents only when asked.
- Never add files to `.context/active/`.
