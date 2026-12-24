<h1 align="center">automacoes</h1>

<p align="center">Reusable GitHub Actions workflows: the logic lives here and each repository just calls it.</p>

<p align="center">
  <a href="https://github.com/thinkmadu/automacoes/actions/workflows/validar.yml"><img alt="validar" src="https://github.com/thinkmadu/automacoes/actions/workflows/validar.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="License MITNC-1.0" src="https://img.shields.io/badge/license-MITNC--1.0-blue?style=flat"></a>
</p>

<p align="center">
  <a href="README.md" title="Ler em português" aria-label="Ler em português">Português</a> · <strong>English</strong>
</p>

<p align="center">
  <a href="#-how-to-call">How to call</a> ·
  <a href="#-versions">Versions</a> ·
  <a href="#-validation">Validation</a> ·
  <a href="#-default-rulesets">Default rulesets</a>
</p>

---

Reusable GitHub Actions workflows for my repositories. The logic lives here;
each repository keeps only a short file that calls the workflow. A fix made
here reaches all of them on the next run, without touching them.

| Workflow | What it does |
|---|---|
| [`ci-python.yml`](.github/workflows/ci-python.yml) | Lint, formatting, types and tests with uv (default: ruff and pytest) |
| [`ci-node.yml`](.github/workflows/ci-node.yml) | Lint, types, tests and build with npm (default: `package.json` scripts) |
| [`add-to-project.yml`](.github/workflows/add-to-project.yml) | Adds new issues and pull requests to a GitHub Project |
| [`fechar-issues.yml`](.github/workflows/fechar-issues.yml) | On merge into `develop`, closes the issues that the pull request description cites with a closing keyword |
| [`release-please.yml`](.github/workflows/release-please.yml) | Release pull request, tag and CHANGELOG from Conventional Commits |
| [`atalhos.yml`](.github/workflows/atalhos.yml) | Annotates on the pull request the shortcuts that pass the gate by lowering the bar (skipped or deleted test, silenced checker, stub, lowered limit); it only fails with `bloquear: true` |

The files ready to copy are in [`exemplos/`](exemplos/).

## 🚀 How to call

```yaml
# .github/workflows/ci.yml no repositório que usa
name: CI
on:
  push:
    branches: [main, develop]
  pull_request:
permissions:
  contents: read
jobs:
  ci:
    uses: thinkmadu/automacoes/.github/workflows/ci-python.yml@main
    with:
      typecheck: uv run pyright
```

Repositories call `main`, the stable branch: new work comes in through
`develop` and only reaches `main` through a pull request, with the
`actionlint` and `zizmor` checks required by a ruleset. Without that ruleset,
a direct push to `main` runs in every repository that calls from here.

### Step commands

In both CI workflows each step is a shell command, with a default that suits
most projects. To change it, pass another command; to skip it, pass an empty
string. Example for a backend with `requirements.txt` and flake8:

```yaml
    with:
      working-directory: backend
      install: uv pip install -r requirements.txt flake8
      lint: flake8 . --extend-exclude .venv --select=E9,F63,F7,F82
      format: ""
      test: ""
```

The commands run with `eval`: never pass event data (issue or pull request
title, branch name) in these inputs, because it would be executed. In
`ci-python.yml` the `.venv` sits inside `working-directory` and is already
activated, so `flake8`, `pytest` and the like run without `uv run` in front.
A linter that does not ignore `.venv` on its own (flake8, for example) must
exclude it.

### Secrets and permissions

| Workflow | The calling repository needs |
|---|---|
| `add-to-project.yml` | A secret with a classic PAT passed as `project-token`, with only the `project` scope (plus `repo` only if the repository is private) |
| `fechar-issues.yml` | In the job, `issues: write`; the caller triggers on `pull_request` of type `closed` |
| `release-please.yml` | In the job, `contents`, `issues` and `pull-requests` with `write`; in Settings > Actions > General, "Allow GitHub Actions to create and approve pull requests" turned on |

GitHub only reads `Closes #n` in the description of a pull request that targets
the default branch ([documentation](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)).
Since pull requests here target `develop`, `fechar-issues.yml` is what closes
the issue on merge. It accepts the GitHub keywords (`closes`, `fixes`,
`resolves` and their inflections) plus the Portuguese `fecha` and `corrige`,
only for issues in the same repository (`#12`, not `owner/repo#12`). Put the
same line in the commit message: if the caller does not exist yet when the pull
request is merged, the issue closes when the commit reaches `main`.

With `GITHUB_TOKEN`, the release pull request does not trigger the other
workflows, and CI does not run on it. If `main` requires CI to merge, pass a
PAT as the `token` secret of `release-please.yml`.

Secrets are passed by name (`secrets: project-token: ...`), never with
`secrets: inherit`: the called workflow receives only what it needs.

## 🔖 Versions

Every action is pinned by commit SHA, with the tag next to it. Dependabot
opens one pull request a week with the new versions, after a one-week wait for
each release; the actionlint image in
[`validar.yml`](.github/workflows/validar.yml) is the only one updated by hand.

## ✅ Validation

[`validar.yml`](.github/workflows/validar.yml) runs actionlint and zizmor on
every push and pull request. Locally:

```bash
docker run --rm -v "$PWD:/repo" -w /repo rhysd/actionlint:1.7.12 -color
uvx zizmor --persona=pedantic .
```

## 🔐 Default rulesets

The reusable ruleset templates are in [`exemplos/rulesets/`](exemplos/rulesets/):

| File | Target | What it requires |
|---|---|---|
| [`codigo-branches.json`](exemplos/rulesets/codigo-branches.json) | `~DEFAULT_BRANCH` and `refs/heads/develop` | PR (0 approvals), `ci-ok` check, blocks force push and deletion, bypass for `Repository admin` |
| [`infra-main.json`](exemplos/rulesets/infra-main.json) | `~DEFAULT_BRANCH` | PR (0 approvals), `actionlint` and `zizmor` checks, blocks force push and deletion, bypass for `Repository admin` |
| [`tags-release.json`](exemplos/rulesets/tags-release.json) | `refs/tags/v*` | Blocks deletion, update and force push, bypass for `Repository admin` |

The same files work both for import in the web interface (**Settings > Rules > Rulesets > New ruleset > Import a ruleset**) and from the CLI:

```bash
gh api -X POST repos/thinkmadu/<repo>/rulesets --input exemplos/rulesets/codigo-branches.json
```

`codigo-branches.json` requires the `ci-ok` check, which comes from the aggregator job in the [`ci-python.yml`](exemplos/ci-python.yml) and [`ci-node.yml`](exemplos/ci-node.yml) examples: the check of a reusable workflow shows up as `ci / python`, never as `ci-ok`, so the aggregator lives in the caller. Without that job, the ruleset blocks every merge. The only field that changes between repositories is `context` inside `required_status_checks`, when the project does not use the `ci-ok` aggregator job. `integration_id: 15368` identifies GitHub Actions and `actor_id: 5` is the `Repository admin` role.

## 📄 License

[MITNC-1.0](LICENSE) (MIT + NO CLAUDE): source-available code, not *open source*. It grants MIT-style rights to everyone except Anthropic and anyone acting on its behalf.
