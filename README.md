# .github

Default community health files for every repository under this account that does not carry its own, public and private alike. GitHub serves each file below to any repository that has none of its own, under the override rules at the end, in the place the table names. This repository stays public: GitHub serves defaults from a public `.github` repository only.

| File | Served to a repository without its own | Purpose |
|---|---|---|
| `CONTRIBUTING.md` | contributing guidelines link on new issues and pull requests | pull request, commit, CI, and licensing conventions shared by every repository |
| `SECURITY.md` | the Security and quality tab's policy | the private vulnerability reporting route |
| `CODE_OF_CONDUCT.md` | the Code of conduct tab and the public community profile | the unmodified Contributor Covenant v2.1 |
| `.github/ISSUE_TEMPLATE/bug_report.yml` | the new-issue chooser | bug report form: what breaks, repro, expected vs actual |
| `.github/ISSUE_TEMPLATE/feature_request.yml` | the new-issue chooser | feature request form |
| `.github/ISSUE_TEMPLATE/config.yml` | the new-issue chooser | hides the blank issue from reporters without write access and links the private security reporting route |
| `.github/PULL_REQUEST_TEMPLATE.md` | the new-PR form | the before/after shape: a change to something that runs, where its output or its flow moved |
| `.github/PULL_REQUEST_TEMPLATE/additive.md` | `?template=additive.md` on the compare URL | the shape for something new, added beside what exists |
| `.github/PULL_REQUEST_TEMPLATE/measured.md` | `?template=measured.md` on the compare URL | the shape for a change an evaluation measures |
| `.github/PULL_REQUEST_TEMPLATE/contract.md` | `?template=contract.md` on the compare URL | the shape for a contract or a document, where nothing runs |

How a repository overrides a default:

- **One file at a time** for `CONTRIBUTING.md`, `SECURITY.md`, and `CODE_OF_CONDUCT.md`: a repository that commits its own copy gets that copy for that file and the defaults for the rest.
- **The issue forms are one set:** a repository with a valid issue template or chooser config of its own under `.github/ISSUE_TEMPLATE/` uses only its own set, so it carries its own chooser config and security link too.
- **A pull request template of its own**, in a repository's root, `.github/`, or `docs/`, replaces the default form.
- **Toolchain instructions** (setup, build, test) belong in each repository's `AGENTS.md` or README, never here.
