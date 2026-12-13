# 🐍 Python Project Template

> Opinionated, uv-first [Copier](https://copier.readthedocs.io/) template for Python libraries and applications — built for critical processing chains.

[![CI](https://github.com/rlhoussaine/python-template/actions/workflows/ci-template.yml/badge.svg)](https://github.com/rlhoussaine/python-template/actions/workflows/ci-template.yml)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Minimum Copier](https://img.shields.io/badge/Copier-≥9.6-success)](https://copier.readthedocs.io/)

## Why this template?

- **Green at t0** — every generated project passes its own `just check` and `just test` (100 % coverage of the skeleton, branch coverage, coverage gate at 80 %) right after `copier copy`. The template CI proves it for every option combination.
- **One toolchain** — uv for everything (build backend included: `uv_build`; Python pinned in `.python-version`, uv in `[tool.uv] required-version`), Ruff, ty, deptry, pip-audit. Git hooks run by [prek](https://prek.j178.dev) call the *locked* tools through `uv run`.
- **Supply-chain cooldown** — uv ignores releases younger than 7 days (`exclude-newer`), and so do Dependabot / Renovate.
- **GitHub or GitLab** — first-class CI for both forges (self-hosted GitLab included), or none at all.
- **One release flow** — `just bump` (commitizen) bumps `pyproject.toml` + `uv.lock`, updates the changelog and tags; the tag pipeline builds, attaches a CycloneDX SBOM and publishes (PyPI Trusted Publishing on GitHub, project Package Registry on GitLab).
- **Production-minded Docker** — multi-stage, non-editable install: the prod image ships only the virtualenv, without uv nor sources, as a non-root user.
- **AI-ready** — `AGENTS.md` keeps assistants aligned with the stack and conventions.

## Quick start

```bash
uvx copier copy --trust gh:rlhoussaine/python-template my-project
cd my-project
just install   # uv sync --all-groups + git hooks
just check     # format, lint, types, dependencies
just test      # tests + coverage gate
```

`--trust` lets Copier run the post-generation tasks: `git init` and `uv lock`,
so the project is immediately installable with `uv sync --locked`. Answer the
prompts, or use `--defaults --data key=value` for a non-interactive run.

> **“Use this template” on GitHub is not supported**: a project created that way
> has no Copier answers and cannot be updated. Always generate with
> `uvx copier copy`.

## Questions

| Question | Values | Default |
|----------|--------|---------|
| `project_name`, `project_slug`, `project_description`, `author`, `email` | free text | — |
| `ci_provider` | `github`, `gitlab`, `none` | `github` |
| `repository_host` | e.g. `gitlab.my-company.fr` | `github.com` / `gitlab.com` |
| `repository_namespace` | user or group | `your-username` |
| `python_version` (minimum) | `3.11` … `3.15` | `3.13` ([SPEC 0](https://scientific-python.org/specs/spec-0000/)) |
| `license` | `MIT`, `Apache-2.0`, `GPL-3.0`, `Proprietary` | `MIT` |
| `use_docker` | multi-stage `Dockerfile` | ✅ |
| `use_cli` | click CLI (runtime dependency, `[project.scripts]`) | ❌ |
| `use_docs` | MkDocs Material + mkdocstrings | ❌ |
| `use_data` | `data/` tracked with Git LFS | ❌ |
| `publish_package` | publish on release (asked when `ci_provider != none`) | ❌ |

## What’s included

| Component | Details |
|-----------|---------|
| **uv** | Dependencies, lockfile, build backend (`uv_build`), Python version (`.python-version`), `required-version`, 7-day `exclude-newer` cooldown |
| **Ruff** | Format + rich rule set (bandit, bugbear, pydocstyle Google, `T20` no-print, logging rules…) |
| **ty** | Type checking of sources *and* tests (ty ≥ 1.0), warnings are errors |
| **deptry** | Missing / unused / misplaced dependencies |
| **pip-audit** | Audit of the locked environment (CI, `just audit`, pre-push hook) |
| **pytest** | Native `[tool.pytest]` config, `strict = true`, `importlib` import mode, `filterwarnings = ["error"]`, branch coverage, Hypothesis |
| **Logging** | `logging_config.configure_logging()`: ISO 8601 UTC timestamps on stderr, idempotent |
| **Just** | Single task runner (`just --list`) |
| **prek** | Git hooks from `.pre-commit-config.yaml`: hygiene, gitleaks, actionlint / GitLab CI schema, and local `uv run` hooks (ruff, ty, `uv lock --check`, pip-audit on pre-push, commitizen on commit-msg) |
| **GitHub** | CI (matrix derived from the minimum Python), tag-triggered release → build + SBOM + provenance attestation + GitHub release (+ PyPI), CodeQL, Dependabot (uv, actions, docker); actions pinned by SHA |
| **GitLab** | CI (quality, Code Quality report, tests matrix with JUnit + Cobertura, docs/Pages), tag pipeline → build + SBOM + Package Registry + release, Renovate, MR/issue templates |
| **Releases** | Conventional Commits; `just bump` with commitizen on every forge — keeps `uv.lock` in sync |
| **Docker** | Debian trixie; `uv sync --locked --no-editable`; prod image = `.venv` only, no uv, non-root |
| **`AGENTS.md`** | Conventions for AI assistants |

## Generated project structure

```
my-project/
├── src/my_project/
│   ├── __init__.py          # __version__ read from the installed metadata
│   ├── __main__.py
│   ├── cli.py               # if use_cli
│   ├── logging_config.py
│   └── py.typed
├── tests/
│   ├── conftest.py
│   ├── ut/                  # unit tests (100 % of the skeleton)
│   └── it/                  # integration tests (runs `python -m my_project`)
├── data/                    # if use_data (Git LFS, scoped to data/**)
├── docs/ + mkdocs.yml       # if use_docs
├── .github/                 # if ci_provider=github
├── .gitlab/ + .gitlab-ci.yml + renovate.json   # if ci_provider=gitlab
├── Dockerfile + .dockerignore                  # if use_docker
├── .copier-answers.yml      # enables `copier update`
├── .pre-commit-config.yaml
├── .python-version
├── AGENTS.md
├── CHANGELOG.md
├── justfile
├── pyproject.toml
└── uv.lock                  # created by the post-generation task
```

## Updating an existing project

```bash
uvx copier update --trust
```

Copier reads `.copier-answers.yml`, re-applies the template diff, then re-runs
`uv lock`. Resolve conflicts if any, run `just check && just test`, and commit.
See [`copier update`](https://copier.readthedocs.io/en/stable/updating/).

<details>
<summary><strong>What’s new in v0.4.0 (breaking)</strong></summary>

- **Single release flow**: release-please is gone; GitHub uses `just bump`
  (commitizen) + `git push --follow-tags` like GitLab. The release workflow
  runs on `vX.Y.Z` tags, checks the tag against the project version and
  creates the GitHub release with the changelog section as notes.
- **Questions removed**: `use_notebooks`. **Removed**: the Scorecard workflow
  (only meaningful for public repositories).
- **Updated**: Python 3.15 supported, default minimum 3.13 (SPEC 0); ty ≥ 1.0,
  now checking `tests/` too; uv 0.13 (Docker, GitLab CI, `required-version`);
  Debian trixie images; pytest native `[tool.pytest]` with `strict = true` and
  `importlib` import mode.
- **Changed**: `uv_build` replaces hatchling; prek replaces pre-commit
  (`just hooks` replaces `just pre-commit`); local hooks use
  `language: unsupported`.
- **Added**: 7-day dependency cooldown in uv, Dependabot and Renovate.
- **Fixed**: deprecated `logging.getLevelName(str)` in the generated tests.
- **Note**: Material for MkDocs (`use_docs`) is in maintenance mode until
  May 2027; Zensical will replace it once mature.

</details>

<details>
<summary><strong>What’s new in v0.3.0 (breaking)</strong></summary>

- **Fixed**: ty configuration (`[tool.ty.environment]`), coverage gate green at t0,
  `click` is a runtime dependency, `.copier-answers.yml` is generated, publication
  is chained to release-please (a `GITHUB_TOKEN` release never triggers
  `on: release`), CI matrix derived from the minimum Python version.
- **Questions removed**: `task_runner` (Just only), `use_pre_commit` (always on),
  `use_hypothesis` (always on), `use_testcontainers`, `scripts/init_project.py`.
- **Questions renamed**: `use_github_actions` → `ci_provider` (`github` / `gitlab` / `none`),
  `github_username` → `repository_namespace` (+ `repository_host`),
  `use_pypi_publish` → `publish_package`.
- **Added**: GitLab CI, `.python-version`, `required-version`, Copier `_tasks`,
  strict pytest, logging module, CycloneDX SBOM, commitizen bump flow, template
  tests in pytest.
- **Changed**: single dependency bot per forge, Git LFS scoped to `data/`,
  single-source version, non-editable Docker install, `ENTRYPOINT` in the prod image.

</details>

## Contributing

The template is tested with pytest and Copier's Python API (`tests/`):

```bash
uv sync
uv run pytest -n auto                 # render all combinations + regressions + end-to-end
uv run pytest -m "not e2e" -n auto    # fast: rendering and static checks only
uv run pytest -m docker               # build the generated Dockerfile (needs Docker)
```

- `test_render.py` renders **every** option combination and validates YAML / TOML /
  JSON, actionlint (GitHub) and the GitLab CI schema.
- `test_regressions.py` holds one test per known defect.
- `test_e2e.py` generates projects (with `_tasks`), then runs `uv sync --locked`,
  `just check`, `just test`, `just build`, `copier update` and `cz bump`, on every
  supported Python version.

## License

MIT
