<h1 align="center">automacoes</h1>

<p align="center">Workflows reutilizáveis do GitHub Actions: a lógica mora aqui e cada repositório só chama.</p>

<p align="center">
  <a href="https://github.com/thinkmadu/automacoes/actions/workflows/validar.yml"><img alt="validar" src="https://github.com/thinkmadu/automacoes/actions/workflows/validar.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="Licença MITNC-1.0" src="https://img.shields.io/badge/licen%C3%A7a-MITNC--1.0-blue?style=flat"></a>
</p>

<p align="center">
  <strong>Português</strong> · <a href="README.en.md" title="Read in English" aria-label="Read in English">English</a>
</p>

<p align="center">
  <a href="#-como-chamar">Como chamar</a> ·
  <a href="#-versões">Versões</a> ·
  <a href="#-validação">Validação</a> ·
  <a href="#-rulesets-padrão">Rulesets padrão</a>
</p>

---

Workflows reutilizáveis do GitHub Actions para os meus repositórios. A lógica
mora aqui; cada repositório guarda só um arquivo curto que chama o workflow.
Uma correção feita aqui chega a todos na próxima execução, sem tocar neles.

| Workflow | O que faz |
|---|---|
| [`ci-python.yml`](.github/workflows/ci-python.yml) | Lint, formatação, tipos e testes com uv (padrão: ruff e pytest) |
| [`ci-node.yml`](.github/workflows/ci-node.yml) | Lint, tipos, testes e build com npm (padrão: scripts do `package.json`) |
| [`add-to-project.yml`](.github/workflows/add-to-project.yml) | Coloca issue e pull request novos num GitHub Project |
| [`fechar-issues.yml`](.github/workflows/fechar-issues.yml) | Fecha, no merge na `develop`, as issues que a descrição do pull request cita com palavra de fechamento |
| [`release-please.yml`](.github/workflows/release-please.yml) | Pull request de release, tag e CHANGELOG a partir de Conventional Commits |
| [`atalhos.yml`](.github/workflows/atalhos.yml) | Anota no pull request os atalhos que passam no gate baixando a régua (teste pulado ou apagado, checador silenciado, stub, limite rebaixado); só reprova com `bloquear: true` |

Os arquivos prontos para copiar estão em [`exemplos/`](exemplos/).

## 🚀 Como chamar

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

Os repositórios chamam pela `main`, que é a branch estável: trabalho novo
entra pela `develop` e só chega à `main` por pull request, com os checks
`actionlint` e `zizmor` exigidos por um ruleset. Sem esse ruleset, um push
direto na `main` roda em todos os repositórios que chamam daqui.

### Comandos das etapas

Nos dois workflows de CI cada etapa é um comando de shell, com um padrão que
serve à maioria dos projetos. Para trocar, passe outro comando; para pular,
passe string vazia. Exemplo de um backend com `requirements.txt` e flake8:

```yaml
    with:
      working-directory: backend
      install: uv pip install -r requirements.txt flake8
      lint: flake8 . --extend-exclude .venv --select=E9,F63,F7,F82
      format: ""
      test: ""
```

Os comandos rodam com `eval`: nunca passe dado de evento (título de issue ou
de pull request, nome de branch) nesses inputs, porque ele seria executado.
No `ci-python.yml` a `.venv` fica dentro de `working-directory` e já está
ativada, então `flake8`, `pytest` e afins rodam sem `uv run` na frente. Um
linter que não ignora `.venv` sozinho (flake8, por exemplo) precisa excluí-la.

### Segredos e permissões

| Workflow | O repositório que chama precisa de |
|---|---|
| `add-to-project.yml` | Segredo com PAT classic passado como `project-token`, só com o escopo `project` (mais `repo` apenas se o repositório for privado) |
| `fechar-issues.yml` | No job, `issues: write`; o caller dispara em `pull_request` do tipo `closed` |
| `release-please.yml` | No job, `contents`, `issues` e `pull-requests` com `write`; em Settings > Actions > General, "Allow GitHub Actions to create and approve pull requests" ligado |

O GitHub só lê `Closes #n` na descrição de pull request que mira a branch
padrão ([documentação](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)).
Como os pull requests daqui miram `develop`, é o `fechar-issues.yml` que fecha a
issue no merge. Ele aceita as palavras do GitHub (`closes`, `fixes`, `resolves` e
flexões) e `fecha` e `corrige`, só para issue do mesmo repositório (`#12`, não
`dona/repo#12`). Ponha a mesma linha na mensagem do commit: se o caller ainda não
existir quando o pull request for mesclado, a issue fecha quando o commit chegar
à `main`.

Com o `GITHUB_TOKEN`, o pull request de release não dispara os outros
workflows, e o CI não roda nele. Se a `main` exige o CI para mesclar, passe um
PAT como segredo `token` do `release-please.yml`.

Os segredos vão nomeados (`secrets: project-token: ...`), nunca com
`secrets: inherit`: o workflow chamado recebe só o que precisa.

## 🔖 Versões

Toda action fica fixada por SHA de commit, com a tag ao lado. O Dependabot
abre um pull request por semana com as versões novas, depois de uma semana de
espera para cada release; a imagem do actionlint em
[`validar.yml`](.github/workflows/validar.yml) é a única que se atualiza à mão.

## ✅ Validação

[`validar.yml`](.github/workflows/validar.yml) roda actionlint e zizmor em todo
push e pull request. Localmente:

```bash
docker run --rm -v "$PWD:/repo" -w /repo rhysd/actionlint:1.7.12 -color
uvx zizmor --persona=pedantic .
```

## 🔐 Rulesets padrão

Os modelos reutilizáveis de rulesets ficam em [`exemplos/rulesets/`](exemplos/rulesets/):

| Arquivo | Alvo | O que exige |
|---|---|---|
| [`codigo-branches.json`](exemplos/rulesets/codigo-branches.json) | `~DEFAULT_BRANCH` e `refs/heads/develop` | PR (0 aprovações), check `ci-ok`, bloqueio de force push e deleção, bypass de `Repository admin` |
| [`infra-main.json`](exemplos/rulesets/infra-main.json) | `~DEFAULT_BRANCH` | PR (0 aprovações), checks `actionlint` e `zizmor`, bloqueio de force push e deleção, bypass de `Repository admin` |
| [`tags-release.json`](exemplos/rulesets/tags-release.json) | `refs/tags/v*` | Bloqueio de deleção, atualização e force push, bypass de `Repository admin` |

Os mesmos arquivos funcionam tanto na importação pela interface web (**Settings > Rules > Rulesets > New ruleset > Import a ruleset**) quanto pela CLI:

```bash
gh api -X POST repos/thinkmadu/<repo>/rulesets --input exemplos/rulesets/codigo-branches.json
```

O `codigo-branches.json` exige o check `ci-ok`, que vem do job agregador dos exemplos [`ci-python.yml`](exemplos/ci-python.yml) e [`ci-node.yml`](exemplos/ci-node.yml): o check de um workflow reutilizável aparece como `ci / python`, nunca como `ci-ok`, por isso o agregador fica no caller. Sem esse job, o ruleset trava todo merge. O único campo que muda entre repositórios é `context` dentro de `required_status_checks` quando o projeto não usa o job agregador `ci-ok`. O `integration_id: 15368` identifica o GitHub Actions e o `actor_id: 5` corresponde ao papel `Repository admin`.

## 📄 Licença

[MITNC-1.0](LICENSE) (MIT + NO CLAUDE): código disponível (*source-available*), não *open source*. Dá direitos no estilo MIT a todos, menos à Anthropic e a quem age por ela.
