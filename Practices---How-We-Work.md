# Practices – How We Work
This repo is a solo sandbox that follows lightweight Agile. The goals are: keep momentum, reduce admin, and make outcomes easy to show publicly.

## Cadence & Capacity 
- **Sprints:** 2-week
- **Time cap:** ~10 hrs/week (≈ 20 hrs/sprint)
- **Ceremonies:**
  - _Planning_ (15-30 min): pick issues for the sprint, size them, set the milestone.
  - _Review_ (15-30 min): demo outcomes; update Wiki **Review**
  - _Retro_ (15-30 min): 1-3 improvements; update Wiki **Retro**

## Planning & Estimation
- **Sizing scale (1-3):**
  - **1** = up to 2 hrs
  - **2** = 2-5 hrs
  - **3** = 5-10 hrs (split if risky)
- **Heuristics:** if unclear -> spike (size 1-2).  If > 10 hrs -> split.
- **Sprint selection:** aim for *~18~20 hrs** total per sprint (allow buffer).
- **Backlog hygiene:** keep issues actionable with acceptance criteria

## Labels & Milestones
- **Labels:** `sprint<n>`, `size:1|2|3`, `enhancment`, `bug`, `documentation`, `epic`.
- **Milestones:** `Sprint <n> - <theme>` with due date at sprint end.
- **Automation:** labels can map to milestone and project iteration

## Branching & Merging
- **Strategy:** trunk-based with short-lived feature branches.
  - Branch naming: `feat/<slug>`, `fix/<slug>`, `docs/sug`
- **PRs:** open even for solo work (keeps history/audit).
  - Use **squash merge** to keep `main` linear.
  - Link issues in PR body (e.g., `Closes #123`).
- **Protection:** `main` is protected; CI must pass merge when applicable.
## Commit & PR Conventions
- **Commits:** `type(scope): message
  - Examples: `feat(pages): add projects grid`, `fix(action): escape regex`
- **PPR template:** summary, screenshots (if UI), test notes, risks, and checklist.
## Definition of Ready (DoR)
A ticket is "ready" when it has:
- Clear **problem/goal**
- **Acceptance criteria**
- **Size** and **labels**
- Dependencies noted (if any)
## Definition of Done (DoD)
A ticket is "done" when:
- Code complete, basic **tests** pass (or manual test notes included)
- **Docs** updated (README/Wiki as needed)
- **CI/Actions** green; secrets not exposed
- **Issue closed** and linked PR merged
- If visible on Pages, **verified live**
## Testing & Quality
- Prefer small, verifiable changes.
- Add unit or smoke tests when practical; otherwise, include manual steps in PR.
- For Actions: run with `workflow_dispatch` on a branch first when risky.
## Documentation
- Keep user-facing docs under `/docs` (GitHub Pages) and details/process in the **Wiki**
- Each sprint:
  - Update **Review** (what shipped) and **Retro** ((how to improve).
  - Add links/screenshots or GIFs where helpful.
## Releases / Visibility
- **GitHub Pages** serve the public portfolio
- Use **feature flags** or a **private area** (e.g., a separate branch or gated nav link) for WIP that isn't public-ready
- Tag notable milestones if useful (optional)
## Security & Secrets
- No secrets in code. Use **Actions secrets** and least-privilege PAT scopes.
- Review token scopes if GraphQL/Projects access is needed.
## Work in Progress (WIP) Rules
- Keep **WIP ≤ 2** active tickets at a time.
- If blocked > 1 day, log the blocker and either unblock or replan.
## Tech Debt
- Track tech-debt as labeled issues; size them and pull one small item each sprint.
## Risk Management
- Use **spikes** for unknowns (size 1-2).
- Break down anything ? size 3.
## Sprint Close Checklist
- All planned issues are **closed** or **moved** with a note.
- **Wiki:** update _Review_ & _Retro_ for the sprint.
- **Pages:** verify changes deployed.
- Update next milestone, carry over leftovers, and capture action items.
## Useful Links
- [[All Sprints|Sprints - All]]
- [[Templates|Tempaltes - README]]
- **Definition of Done:** Tested, reviewed, documented in README/Wiki.
- **Visibility:** Public Wiki + GitHub Pages for portfolio.