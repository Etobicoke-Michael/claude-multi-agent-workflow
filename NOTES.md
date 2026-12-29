# Notes

## What it does and how to install it

`quality-kit` checks a project's code and tests: it reports bugs, adds tests for untested behaviour and runs them. It also brings the API's conventions as a skill and lints JavaScript after edits.

    /plugin marketplace add Etobicoke-Michael/claude-multi-agent-workflow
    /plugin install quality-kit@quality-kit-marketplace

## A scoping decision

`code-reviewer` and `test-auditor` get only `Read`, `Grep` and `Glob`, because reporting never needs to change anything. Only `test-writer` gets `Write` and `Edit`, and its prompt limits it to the tests folder. That limit is an instruction, not something the tool list enforces. It has no shell, so the main session runs `npm test`. The auditor uses `haiku` since matching code to tests is a simpler job; the reviewer and writer use `sonnet`.

## Parallel and sequential steps

The review and the test audit run in parallel because both only read the code and neither needs the other's result. The writer runs after both: it needs the list of gaps from the audit, and the bugs from the review so that no test locks in wrong behaviour.

## Testing against `course-api/`

The plugin was installed from its marketplace, then run from the repo root against this repo's own `course-api/`:

    /quality-kit:quality-check course-api

The two read-only agents started together and the writer started after both returned. The writer added 17 tests to `course-api/tests/`, and `npm test` passed all 22 (5 existing, 17 new). `npm run lint` was clean, and the lint hook ran after each test file edit. The new tests are committed. The run also reported bugs in the API, such as `PUT` accepting empty values; application code was not changed.

**The earlier refusal:** with `claude --plugin-dir .`, the whole repo counts as the loaded plugin's folder, so Claude Code refused edits to `course-api/` as a "sensitive file". Running the installed copy fixes this, because the plugin then lives outside the repo.
