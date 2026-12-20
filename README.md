# private

**Strictly private** personal repository nested inside [`my-second-brain`](https://github.com/chiragbhatia94/my-second-brain) (gitignored at the parent root).

Contains personal context, reflections, goal tracking, study curricula, and unvetted notes. **Nothing in this repository may be copied directly into `garden/` or any public channel.**

## Usage

Clone into `my-second-brain/private` (gitignored by the parent repo):

```bash
cd my-second-brain
git clone https://github.com/chiragbhatia94/private.git private
```

In GitHub Codespaces, the parent repo's `.devcontainer/devcontainer.json` handles cloning this repo automatically via `GITHUB_TOKEN`.

## Git Workflow

This is its own Git repository. Commit and push from inside `private/`:

```bash
cd private
git status
git add -A
git commit -m "update logs"
git push
```

## Hard Rules

- **Strict isolation:** Personal reflections, names, interview outcomes, health metrics, finances, and relationship context stay here — never leak into `garden/`.
- **Publishing gate:** If a technical note becomes worth publishing, distill a sanitized atomic note into `../garden/drafts/` and run `publish-check` before moving it to `../garden/published/`.
- **Protected Zero Day:** One day per week is off-limits for work, study, and goal-tracking.
- **Edits to core context:** Review diffs before changing `profile.md` or `active-context.md`.
