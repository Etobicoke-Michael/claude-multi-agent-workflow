# quality-kit

A Claude Code plugin that reviews code, finds missing tests and adds them. This repo is both the plugin and the marketplace that offers it.

## Install

    /plugin marketplace add Etobicoke-Michael/claude-multi-agent-workflow
    /plugin install quality-kit@quality-kit-marketplace

## What it adds

| Component | What it does |
|---|---|
| `/quality-kit:quality-check <folder>` | Runs the reviewer and test auditor in parallel, then the test writer, then `npm test` |
| `code-reviewer` subagent | Finds bugs and missing validation. Read-only |
| `test-auditor` subagent | Lists untested behaviour. Read-only |
| `test-writer` subagent | Adds tests. Edits test files only |
| `api-conventions` skill | Rules for routes, errors and tests in an Express API like `course-api/` |
| Lint hook | Runs ESLint on a JavaScript file after it is edited, if its project has ESLint set up |

## Try it on the included API

The test writer has to edit files, and Claude Code protects files inside a loaded plugin's folder. So install the plugin, or work on a copy of `course-api/` outside this repo:

    cp -R course-api ~/course-api-try
    cd ~/course-api-try && npm install
    claude --plugin-dir /path/to/this/repo

Then run `/quality-kit:quality-check`.
