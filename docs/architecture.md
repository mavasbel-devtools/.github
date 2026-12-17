# Architecture

This document describes each file in this repository, the GitHub rule it
depends on, and the failure mode of getting it wrong. What GitHub inherits and
in which order is stated in `README.md` under
[Inherited files](README.md#inherited-files); it is not repeated here.

The repository has no code, no build and no deployed component. Its behaviour
is GitHub's rendering of Markdown files, plus whatever community health files
are added later.

## Structure

```text
.github/
├── README.md          landing page of this repository
├── profile/
│   └── README.md      organisation Overview page
└── docs/
    ├── architecture.md
    └── decisions.md
```

## `README.md`

Governs the page a visitor sees when opening
<https://github.com/mavasbel-devtools/.github>.

Getting it wrong fails silently through confusion: this file is not inherited
and never appears on the organisation Overview tab, so content placed here is
invisible to the audience the organisation page serves. A correct page and a
wrong one look equally fine to their respective readers.

## `profile/README.md`

Governs the organisation's public Overview tab.

The path and file name are mandated: `README.md` inside a `profile` folder. A
rename, a move to the root, or a different folder leaves the Overview tab empty
with no error shown. A content error is equally silent: a stale repository list
or a dead link renders exactly like a correct one, and the Overview page exists
to be believed.

## `docs/`

Governs internal documentation of this repository.

Treating it as published content is the failure: GitHub renders these files
only when someone reads them directly. They are not inherited and do not appear
on the organisation page.

## Default community health files

Governed by the names and locations in `README.md` under
[Inherited files](README.md#inherited-files). A file outside those paths is
stored but ignored by inheritance, and the effect is silent: repositories keep
showing their own state, with no message that a default exists.

## Failure modes that span files

1. **Silent inheritance.** GitHub never reports that a default file was
   applied, skipped or malformed. The only test is to open a repository that
   lacks its own file and look.
2. **Set-level inheritance of issue templates.** One valid template or config
   file in a consuming repository disables this repository's entire
   `.github/ISSUE_TEMPLATE/` folder for that repository, not only the matching
   template.
3. **Missing labels.** An inherited template that names a label cannot apply it
   in a repository where the label does not exist.
4. **Visibility.** Both inheritance and the Overview page depend on this
   repository staying public. Setting it private removes both effects without
   warning to the organisation's members.
5. **Wrong branch.** Only `main` is served. A commit on another branch has no
   effect until it is merged.
6. **Unverified profile claims.** The Overview page states which repositories
   exist and what they fork. A wrong claim is indistinguishable from a correct
   one to the reader.

## Checks

There is no test suite. The only automated check is Markdown linting, run from
the repository root:

```sh
npx --yes markdownlint-cli2 "**/*.md"
```

It catches formatting defects only. It cannot detect a wrong path, a stale
claim or a broken inheritance; those are caught by opening the organisation
page and a repository that lacks its own file, as the failure modes above
describe.

## Changes

Every file here is edited and committed to `main`; the procedure is in
`README.md` under [How to change it](README.md#how-to-change-it). The reasons
behind the current content are in `docs/decisions.md`.
