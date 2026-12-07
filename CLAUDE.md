# gapfill

Finds gaps in a Python project's test suite using mutation testing, then uses an LLM to write a test for each surviving mutant. A generated test is kept only if it passes on the original code and fails on the mutant.

## How it works

1. Run mutmut against a target project and record the surviving mutants as structured data.
2. For each survivor, ask an LLM to write a pytest test that tells the mutant apart from the original code.
3. Run the generated test twice: against the original code (it must pass) and against the mutant (it must fail). Keep the test only if both hold.
4. Write kept tests to a separate test file.

## Scope (version 1)

- Target projects: Python, tested with pytest.
- LLM access: free tiers only.

## Decisions

- **mutmut is driven as a command.** gapfill calls it through `subprocess` and does not import it as a library.
- **LLM provider layer.** Providers sit behind a common interface, with response caching and retry/rate-limit handling, so free-tier quotas do not break a run. Current free-tier limits are checked before Milestone 2 starts.
- **Dashboard web stack.** Undecided; chosen when Milestone 5 starts.

## Milestones

1. **Survey.** Run mutmut on a project and save the survivors as structured data. No LLM involved.
2. **Generate.** The LLM writes a test per survivor; the two checks above decide whether it is kept. First end-to-end version.
3. **Sandbox and retry.** Run generated tests in a Docker sandbox, add a retry loop for failed generations, and flag equivalent mutants (mutants that no test can kill).
4. **Test-quality checks.** Reject brittle or meaningless tests.
5. **Dashboard and evaluation.** Web dashboard, plus an evaluation on several small open-source Python repositories.

## Layout

```
gapfill/    package source
tests/      tests for gapfill itself
targets/    cloned third-party projects under test (git-ignored)
```

Python 3.14, virtual environment in `.venv`. Developed in a GitHub Codespace.

## Conventions

- Generated tests always go into a separate test file, never into the project's source code.
- A generated test is accepted only when it passes on the original code and fails on the mutant.
- Projects under test are cloned into `targets/` and are never committed.

## Setup

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```