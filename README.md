# .github

Community health and organisation-profile repository for the
[mavasbel-devtools](https://github.com/mavasbel-devtools) organisation on
GitHub, hosted at <https://github.com/mavasbel-devtools/.github>.

The repository is public and named `.github`, owned by the organisation, and
its default branch is `main`. That name and owner give it two special roles in
GitHub, described below.

## What this repository does

1. It renders the organisation's public Overview page from
   `profile/README.md`.
2. It is the location GitHub searches for default community health files that
   repositories in the organisation inherit, instead of each repository
   storing its own copy. No such file is published yet, so repositories in the
   organisation do not inherit anything from here.

Nothing is built, tested or deployed from this repository.

## Files

- `README.md` — landing page shown when someone opens this repository. Not
  inherited, not part of the organisation page.
- `profile/README.md` — text of the organisation's public Overview page. Not
  inherited.
- `docs/` — documentation of this repository. Not published and not inherited.

The repository may also hold the default community health files listed under
[Inherited files](#inherited-files); none exist at present.

## Inherited files

GitHub reads a default file from this repository only when a file of that type
is missing from the repository being viewed. The name and location must match
exactly:

- In the repository root, `.github/`, or `docs/`: `ACCESSIBILITY.md`,
  `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`,
  `PULL_REQUEST_TEMPLATE.md`.
- In `.github/` only: `FUNDING.yml`, `VULNERABILITY_REPORT.yml` or `.yaml`.
- In `.github/ISSUE_TEMPLATE/`: issue templates and their `config.yml`.
- In `.github/DISCUSSION_TEMPLATE/`: discussion category forms.

When the same file exists in more than one allowed location, GitHub uses the
`.github/` folder first, then the repository root, then `docs/`.

Two consequences follow from how inheritance works:

- Issue templates are inherited as a set. If a repository defines at least one
  valid template or config file of its own, GitHub ignores this repository's
  entire `.github/ISSUE_TEMPLATE/` folder for that repository.
- A label named by an inherited template must already exist in the repository
  where the template is used, otherwise the template cannot apply it.

Licence files are not inherited: GitHub offers no default licence. A `LICENSE`
file must be added to each repository separately.

## How to change it

Edit the file and commit it to the default branch (`main`). GitHub serves
`profile/README.md` and the default files directly from that branch, so a
change takes effect at the next page load; there is no build step or release.

- To change the organisation Overview text, edit `profile/README.md`. Keep
  every statement verifiable: repository names, upstream owners and forks are
  facts a reader can check.
- To publish a default file, add it with the exact name and location from
  [Inherited files](#inherited-files). A file in any other location is stored
  but never inherited.
- To describe the current structure or a past decision, edit
  `docs/architecture.md` or `docs/decisions.md` rather than this file.

## Checks

The repository has no test suite: it contains no code to execute. The only
check is Markdown linting.

```sh
npx --yes markdownlint-cli2 "**/*.md"
```

## Licence

This repository contains no `LICENSE` file, so no licence is granted for reuse:
copyright remains with the organisation and its owner, and all rights are
reserved.

## Documentation

- `docs/architecture.md` — what each file governs and what goes wrong when it
  is misused.
- `docs/decisions.md` — every recorded decision, with its date and commit.
