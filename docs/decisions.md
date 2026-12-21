# Decisions

Every decision recorded in this repository's Git history, oldest first. The
commit is the authority: its diff is what changed.

| Date       | Commit    | Decision                                        |
| :--- | :--- | :--- |
| 2026-10-19 | `67de1b6` | Create the repository with a README.            |
| 2026-10-19 | `ad51e37` | Publish the Overview from the `profile` folder. |
| 2026-10-19 | `2e70b53` | Rebuild the Overview around a repository list.  |
| 2026-10-19 | `4e1e8a3` | Keep only claims a reader can verify.           |
| 2026-10-20 | `7c87294` | List public repositories only.                  |
| 2026-10-21 | `e037015` | Add the puppeteer fork.                         |
| 2026-12-21 | `bd3ef41` | The Overview lists the organization's public owned repositories and its public forks, and the complete repository index lives in `docs/portfolio.md`. |

## Rules these decisions establish

1. The Overview states only claims a reader can check: repository names,
   upstream owners, and the independence notice.
2. Public repositories are listed; private work is not described.
3. The Overview lists the organization's public owned repositories and its
   public forks in a Forks section; the complete repository index lives in
   `docs/portfolio.md`.

A change that contradicts these rules is a new decision and needs its own
commit, added to the table above.

## Not recorded

No decision record exists for the absence of a `LICENSE` file, of default
community health files, or of continuous integration. Those are gaps, not
choices: the history states no reason for them, so no line is written here.
