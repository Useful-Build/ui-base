# REVIEW.md

Always read this file from `main`. A mixed PR takes the highest row it touches.

| PR | What it covers | Review |
|---|---|---|
| Easy | Docs, copy, simple tests, tiny fixes | None: checks pass and the author reads the diff once more |
| Normal | Everything else | One fresh Sonnet 5.6, medium effort |
| Tough or sensitive | Very tough changes anywhere, plus `.github/workflows/`; `registry.json` (the files and npm packages every app installs); this file | One fresh Opus 5.6, medium effort |

- **Fresh** means a new context that wrote none of the PR. It may be the same model as the builder.
- The reviewer looks for real bugs and checks that the PR does what it says. It checks each finding against the code, cites `file:line`, and leaves style alone.
- **Blocks the merge:** a broken main flow, wrong or lost data, a security or privacy gap. Anything smaller is fixed if it's quick, or becomes an issue.
- **At most two rounds.** Round 2 checks only the fixes. Still open: one Fable round at high effort finds the root cause and fixes it, then a fresh Opus checks that fix. Still open after that: the PR goes back to draft with a "Not solved" section, and Wasim decides.
- PRs from a build loop wait for Wasim's pick, whatever the row.
