# AGENTS.md

Guidance for working in this repository. Read this before making changes.

zuke-python is the Python SDK for [Zuke](https://github.com/zuke-build/zuke),
the code-first, strongly-typed build automation system. A Zuke build written in
Python is a class whose fields are targets; this package hosts that class as a
**worker** and runs it on the Zuke **engine**, which stays in the main
repository.

> This file is the single source of truth for both humans and agents;
> `CLAUDE.md` is a pointer to it. It holds the rules. The mechanics behind the
> release, engine sync, vendoring and review processes are in
> [`MAINTAINING.md`](./MAINTAINING.md): read the matching section there when a
> task touches one of them.

## How the SDK relates to the engine

- **One engine, thin SDKs.** The engine owns scheduling, retries, timeouts,
  cancellation, durable run records, resume, locks, caching, services, CI
  generation, the MCP server, the registry, rendering, redaction, and every tool
  wrapper. The SDK owns the authoring surface (`Build`, `target()`,
  `parameter()`, `group()`, `service()`), the manifest it describes, and running
  a target body when asked. Do not re-implement an engine concern here.
- **Every subprocess runs in the engine.** A body calls `ctx.sh(...)`, an `exec`
  request over the socket; the engine spawns it with argv purity, tee and
  capture, redaction, dry-run, timeout kill and cancel. The worker sends its
  environment and working directory in `hello`, and the engine uses them as the
  base of every spawn (so a `uv run` venv PATH is honoured).
- **Transport:** newline-delimited JSON-RPC 2.0 over loopback TCP. The engine
  listens, hands the worker `ZUKE_ENGINE_ADDR`, `ZUKE_ENGINE_TOKEN` and
  `ZUKE_PROTOCOL`, and accepts exactly one connection. The worker's stdout and
  stderr go to the engine as log lines, so a stray `print` cannot corrupt the
  protocol. The worker ignores SIGINT; the engine drives shutdown.
- **The protocol is defined in the engine repository**, with its conformance
  transcripts. This repository pins the engine release it was tested against.
  A protocol change lands in the engine first; the SDK change that uses it pins
  the engine version that carries it.
- **Tool facades are generated**, by `src/zuke/_generate.py` from the engine's
  tool spec vendored under `spec/`, never hand-written. A new wrapper, or a
  change to one, belongs in the engine repository; `facades_check` in the gate
  fails when `src/zuke/tools/` drifts from the spec.

## Tech stack

- **Python 3.12+, no runtime dependencies.** Everything comes from the standard
  library (`socket`, `json`, `asyncio`, `contextvars`). Development tools live
  in the `dev` dependency group.
- **Toolchain:** uv for environments and the lock, ruff for formatting and
  linting, pyright in strict mode, pytest with coverage and pytest-asyncio.
- **No Deno, anywhere.** The `./zuke` launchers download the pinned `zuke`
  binary, checksum-verified, which carries the engine and every wrapper. A
  Python build never reaches into another language's stack.
- **The version lives in one place:** `__version__` in `src/zuke/__init__.py`.
  `pyproject.toml` declares it dynamic, so `uv.lock` records no version.
- **Published to PyPI as `zuke`** with trusted publishing and PEP 740
  attestations — no API token (details in `MAINTAINING.md`).

## Coding guidelines (non-negotiable)

1. **Strict, strongly-typed Python.** Pyright runs in `strict` mode and must be
   clean. Never use `Any`, `cast`, or `# type: ignore` in `src/`. Narrow with
   `isinstance` and `TypeGuard` instead. Every function is annotated (ruff's
   `ANN` rules enforce it). Protocol types from the socket are untrusted: parse
   them through guards that name the offending field, never trust a shape.
2. **The gate must always pass.** `./zuke ci` runs format check, lint,
   type-check, tests and `facades_check`, the same gate CI runs; it must be
   green before a commit.
3. **Keep test coverage at 95%+ (lines and branches) at all times.** Enforced
   by pytest's `--cov-fail-under`. New code needs new tests in the same change.
4. **Document every public symbol.** A docstring on every public module, class,
   function and attribute. Match the density and tone of the existing ones. The
   docstrings are the API reference the website renders.
5. **Tests are hermetic and fast.** No network, no reliance on ambient tools.
   A test that needs a subprocess runs `sys.executable`. A test that needs the
   engine uses a fake engine speaking the protocol over a loopback socket, never
   a real one; the conformance suite from the engine repository is the contract.
6. **Public API is task-shaped.** Operations live on the `*Tasks` facades the
   generator emits and on `ctx`, never as loose module-level helpers. Keep
   internal helpers unexported (`_name`).
7. **One domain per file.** The DSL, the manifest, the worker loop, the
   context, the bootstrap and the facades are separate modules under
   `src/zuke/`. A single file accreting everything is a smell.
8. **Every source file starts with the copyright and license header.** All
   `.py` files, tests and fixtures included, open with:

   ```python
   # Copyright (c) 2026 the Zuke contributors
   # SPDX-License-Identifier: MIT
   ```

   `tests/test_license_headers.py` fails the suite on any file missing it.

9. **No dead code.** Remove unreachable branches, unused helpers and fallbacks
   whose condition can never fire. Tighten the type instead of guarding a loose
   one.
10. **Reuse the helper; never paste a second copy.** A near-copy differing by a
    constant or a message is a copy-paste: parameterise it. A guard or an
    escape whose whole value is being applied everywhere has exactly one
    implementation.
11. **Configuration is a fluent settings lambda, not an options object**, as in
    the TypeScript SDK: `target().retry(3).timeout("5m")`, `Docker.build(lambda
    s: s.tag("app:1"))`. Each setter returns `self`.
12. **Mirror the engine's vocabulary.** The manifest fields, the RPC method
    names and the `ctx` surface are named exactly as the engine's protocol
    names them, so the two repositories can be read side by side.

## Testing

Every change ships tests in the same PR. Two layers:

1. **Unit, `tests/test_*.py`.** One module in isolation, with fakes. The bulk
   of the coverage.
2. **Protocol, `tests/protocol/`.** The SDK's worker, started as the process
   the engine would start, against a fake engine over a real loopback socket,
   replaying every conformance case vendored under `tests/protocol/cases/`: the
   case's calls in order, its scripted answers, a worker that crashes mid-body,
   and an engine that dies.

Name every test module `test_*.py`; pytest discovers nothing else.

## Commands

| Task                        | Command                                                    |
| --------------------------- | ---------------------------------------------------------- |
| Install the environment     | `uv sync`                                                  |
| Pre-commit gate, same as CI | `./zuke ci`                                                |
| Tests / type-check          | `./zuke test` / `./zuke check`                             |
| Format / check / lint       | `./zuke fmt` / `./zuke fmt_check` / `./zuke lint`          |
| List the targets            | `./zuke --list`                                            |
| Regenerate the CI workflows | `./zuke generate-ci` (`--check` verifies they are current) |

The rest (vendoring, facades, publishing, the engine sync, the API reference)
is listed in [`MAINTAINING.md`](./MAINTAINING.md#commands).

**Rules the gate relies on:**

- **The lock is part of the gate.** CI runs `uv sync --locked`, so a change to
  `pyproject.toml` comes with a regenerated `uv.lock` (`uv lock`) in the same
  commit.
- **Never hand-edit the launchers or the engine pin** in `zuke.json`;
  `zuke upgrade --engine` moves both.
- **The workflows under `.github/workflows/` are generated** from `build.py`'s
  `ci_workflow`, `ai_review`, `release_workflow` and `sync_workflow` fields:
  edit the field, run `./zuke generate-ci`, and commit both.
- **Never hand-edit generated or vendored files:** `src/zuke/tools/`, `spec/`
  and `tests/protocol/cases/` come from the engine through the build's targets.

## Repository layout

```
build.py                  # this repository's Zuke build: gate, vendoring, facades, workflows
zuke.json                 # the worker command and the pinned engine version
zuke, zuke.ps1            # launchers that download the pinned zuke binary (generated)
pyproject.toml, uv.lock   # package metadata, dev tools, tool config; the locked environment
src/zuke/                 # the package: peer, worker loop, authoring surface, contexts
src/zuke/tools/           # generated facades, one module per engine wrapper
spec/                     # the engine's tool spec and wrapper versions, vendored at a tag
tests/                    # pytest suite; protocol/ replays the vendored conformance cases
.github/workflows/        # ci, ai-review, release, sync — all generated from build.py
.github/ISSUE_TEMPLATE/   # the issue templates every change starts from
.release-please-*.json    # release-please config and manifest (see MAINTAINING.md)
AGENTS.md, CLAUDE.md      # the rules (this file) and the pointer to it
MAINTAINING.md            # release, engine sync, vendoring and review mechanics
```

## Good open-source practices to follow

- **Every change starts with an issue.** Feature, bugfix, documentation,
  refactor or chore: file it from the templates first, then open the pull
  request that closes it with `Closes #<n>`. This applies to agent-authored
  work exactly as to a human's.
- **PR titles are the release trigger.** The repository squash-merges, and
  release-please parses only the squashed subject. Title every PR as a
  Conventional Commit: `feat: …` for a minor bump, `fix: …` for a patch;
  `docs`, `chore`, `refactor` and `test` never bump.
- **Keep code snippets out of commit message bodies.** A fragment with
  parentheses can make release-please drop the commit from the release.
- **Pin GitHub Actions by commit SHA** with the version in a trailing comment,
  so Dependabot can bump them. Never a floating tag.
- **Always read the reviewer comments on every PR.** The AI reviewers post a
  security and a code-quality review on every run, each finding under a short
  id. Address or answer each finding, **quoting its id**. A reply with no push
  needs a `@zuke-build review` comment after it; see
  [`MAINTAINING.md`](./MAINTAINING.md#answering-ai-review-findings).
- **No secrets or machine-specific paths** in the repository or commits.
- **Update docs with code.** If behaviour changes, update `README.md` and the
  docstrings in the same PR.
