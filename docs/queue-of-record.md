<!--
Maintained and synced from 8fold/.github, do not update outside of the 8fold/.github repository
-->

# Queue of Record

A repository's queue of record is what a fresh agent session reads to learn what is live — not just what is triaged. Without one, a context-free session rebuilds a ranking from the raw backlog and misses in-flight conditions entirely (observed in the efqs-mono fresh-session experiments, 2026-12-10/11). The queue of record is an org-scoped GitHub Project holding sorted views over the issue backlog; issues remain the backlog, the Project is the queue.

## Recipe

1. **Create the Project** in the 8fold org, named for the repository's queue (e.g. "EFQS Queue"): `gh project create --owner 8fold --title "<Name> Queue"`. Projects are org-scoped; issues join as references.
2. **Add a `Rank` number field.** Rank = triage impact tier (1=security/accessibility, 2=broken, 3=annoying, 4=refactor/re-engineer, 5=new policy requirement, 6=new user request, 99=untriaged) plus label adjustments: `tracking` +0.5 (unsettled umbrella work defers within its tier), `documentation` −0.1 (cheap to land, nudge forward). Adjustments never cross tier boundaries; the highest-ranking impact label on an issue governs (per [the triage protocol](issue-triage.md)).
3. **Views:**
   - *Queue* — table, filter `is:issue is:open`, columns Title/Rank/Status/Labels, sorted by Rank ascending. Sort is configurable only in the UI; the API exposes filters and visible fields but not sort order.
   - *Watch* — table, filter `is:draft` — draft items whose value is a condition to re-check (each names its trigger), not work; watches carry no Rank.
4. **Auto-add feed:** Project → ⋯ → Workflows → "Auto-add to project" → one rule per feeding repository; the filter accepts multiple `repo:` terms (`repo:8fold/<repo> is:issue is:open`). The rules fire only for issues created after they exist — seed existing issues once by hand or API.
5. **Readme on the project** documenting the rank formula, the views, and the disposition rule for issues filed on split mirrors or by consumers: triage in place; fix work lands where the code lives; close with an outcome comment naming the release. No shadow issues.
6. **Agent contract:** the repository's agent instructions or coordinator profile gain one line — read the project's Queue and Watch views at session start; the project is the queue of record. This is the line that makes the queue discoverable; without it, triage rebuilds from scratch.

## Maintenance

- Ranks are written by maintainers or agents at triage time (or by a label→Rank automation) following the formula above.
- Watch items graduate by hand: when a trigger fires, convert or file the work and clear the watch.
- Reference implementation: [EFQS Queue](https://github.com/orgs/8fold/projects/8).
