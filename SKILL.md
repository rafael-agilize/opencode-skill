---
name: opencode
description: Reference for building harnesses, scripts, and pipelines that delegate tasks to external AI models via the OpenCode CLI (`opencode run`). Use this skill whenever the user is writing code, scripts, or automation that orchestrates OpenCode — including CI/CD integrations, iterative fix loops, code review pipelines, refactoring scripts, or any workflow that shells out to `opencode run`. Also use it when the user mentions "opencode", "delegate to another model", or asks how to script AI-assisted code changes.
---

# OpenCode CLI Reference for Harness Builders

This skill provides everything you need to help the user build scripts, pipelines, and harnesses that delegate work to external AI models through the `opencode run` command. OpenCode is already installed and available on PATH.

You are not calling OpenCode yourself at runtime. You are helping the user write code that calls it.

## When to consult this skill

- The user is building a script/harness that shells out to `opencode run`
- The user wants to automate code reviews, refactoring, or fixes via an external AI model
- The user is setting up CI/CD pipelines that use OpenCode
- The user mentions delegating tasks to OpenCode or another model

## What you must ask the user if not provided

1. **Model** — which model to use. Must include the full provider path (e.g., `openrouter/google/gemini-2.5-pro`, `openrouter/anthropic/claude-sonnet-4.6`). Run `opencode models` to list all available models, or `opencode models <provider>` to filter by provider.
2. **Session mode** — fire-and-forget (one-shot) or continuous (session reuse). Default: ask.

---

## Base syntax

```bash
opencode run [FLAGS] "Your prompt here"
```

The prompt is a **positional argument** at the end — not behind a `-p` or `-i` flag.

## Core flags

| Flag | Short | Purpose |
|------|-------|---------|
| `--model` | `-m` | Model with full provider path (required) |
| `--agent` | | `build` (default, read+write, auto-approves all) or `plan` (read-only) |
| `--variant` | | Reasoning effort: `high`, `max`, `minimal` (provider-specific) |
| `--thinking` | | Show thinking blocks in output (boolean, default false) |
| `--dir` | | Directory to run in (alternative to `cd`) |
| `--format` | | Output format: `default` (formatted) or `json` (raw JSON events) |
| `-f, --file` | `-f` | Attach file(s) to the message |
| `--title` | | Title for the session |
| `--session` | `-s` | Resume a previous session by ID |
| `--continue` | `-c` | Continue the most recent session in the CWD |
| `--fork` | | Branch off a session without overwriting its history (use with `--session` or `--continue`) |
| `--share` | | Share the session |

## Permissions and the `build` agent

The `build` agent is configured with **full auto-approval** (`"permission": "*", "action": "allow"`). There is no `--yolo` or `--dangerously-skip-permissions` flag in opencode. The `build` agent already auto-approves all file edits and bash commands, making it safe for unattended harness use with no additional flags.

The `plan` agent is read-only — use it for code reviews, architecture analysis, and audits where you want to prevent accidental file mutations.

## Model discovery

Models require the **full provider path** including the provider prefix. Bare model names like `qwen/qwen3.5-plus-02-15` will fail with `ProviderModelNotFoundError`.

```bash
# List all available models
opencode models

# Filter by provider
opencode models openrouter

# Common providers: opencode, openrouter, cerebras
```

Examples of correct model IDs:
- `openrouter/qwen/qwen3.5-plus-02-15` (not `qwen/qwen3.5-plus-02-15`)
- `openrouter/google/gemini-2.5-pro` (not `google/gemini-2.5-pro`)
- `openrouter/anthropic/claude-sonnet-4.6`
- `openrouter/z-ai/glm-5-turbo`
- `opencode/qwen3.6-plus-free` (opencode's own hosted models use the `opencode/` prefix)
- `cerebras/qwen-3-235b-a22b-instruct-2507`

**Always verify model availability** with `opencode models | grep -i <name>` before hardcoding a model ID in a harness.

## Working directory

OpenCode infers project context from the shell's CWD — it walks up to find the nearest Git root or `.opencode/` folder. You can set it two ways:

```bash
# Option 1: --dir flag (preferred in harnesses)
opencode run --model "$MODEL" --dir /path/to/repo "your prompt"

# Option 2: cd into the directory
(cd /path/to/repo && opencode run --model "$MODEL" "your prompt")
```

**When building a harness, always parameterize the directory:**

```bash
TARGET_DIR="${1:-.}"
opencode run --model "$MODEL" --dir "$TARGET_DIR" "$PROMPT"
```

## Session management

### Fire-and-forget (one-shot)

No session flags needed. Each invocation is independent:

```bash
opencode run --model openrouter/openai/gpt-4o "Fix the lint errors in src/"
```

### Continuous sessions (iterative loops)

Capture and reuse the session ID so the model retains context across calls:

```bash
# First call — capture session ID from output
SESSION_ID=$(opencode run --model openrouter/openai/gpt-4o "Implement the login route" \
  | grep "Session:" | awk '{print $2}')

# Subsequent calls — feed results back into the same session
opencode run --session "$SESSION_ID" \
  "Tests failed with 'Error: Missing JWT secret'. Read the output and fix it."
```

### Forking sessions

Fork when you want to experiment without polluting the main session history:

```bash
opencode run --continue --fork --model openrouter/openai/gpt-4o \
  "Try an alternative approach to the database query."
```

---

## Harness patterns

### 1. Code review pipeline (read-only)

Uses `plan` agent so the model cannot modify files. Outputs a markdown report.

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO_DIR="${1:-.}"
MODEL="${2:-openrouter/google/gemini-2.5-pro}"
REPORT_FILE="review_report.md"

opencode run \
  --model "$MODEL" \
  --agent plan \
  --dir "$REPO_DIR" \
  "Review the latest commit. Run 'git diff HEAD~1 HEAD' to see changes. \
   Output a conservative code review to $REPORT_FILE focusing only on \
   critical bugs or missing validations."
```

### 2. Automated refactoring (read+write)

Uses default `build` agent for unattended execution.

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO_DIR="${1:-.}"
MODEL="${2:-openrouter/anthropic/claude-sonnet-4.6}"
OLD_FN="fetchUser"
NEW_FN="getUserAsync"

opencode run \
  --model "$MODEL" \
  --dir "$REPO_DIR" \
  "Find all instances of the deprecated '$OLD_FN' function in src/. \
   Replace them with '$NEW_FN'. Run npm run lint afterward to ensure nothing broke."
```

### 3. Iterative fix loop ("Ralph Loop")

Keeps retrying in the same session until tests pass. The model remembers prior attempts.

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO_DIR="${1:-.}"
MODEL="${2:-openrouter/openai/gpt-4o}"
MAX_ATTEMPTS=5

cd "$REPO_DIR"

# Initial attempt
OUTPUT=$(opencode run --model "$MODEL" "Implement the feature described in TODO.md")
SESSION_ID=$(echo "$OUTPUT" | grep "Session:" | awk '{print $2}')

for i in $(seq 2 $MAX_ATTEMPTS); do
  # Run tests
  if npm test 2>&1; then
    echo "Tests passed on attempt $i"
    exit 0
  fi

  # Feed failure back into the same session
  TEST_OUTPUT=$(npm test 2>&1 || true)
  opencode run --session "$SESSION_ID" \
    "Tests failed. Here is the output:
$TEST_OUTPUT

Read the errors and fix the implementation."
done

echo "Failed after $MAX_ATTEMPTS attempts"
exit 1
```

### 4. Multi-model pipeline

Chain different models for different stages — e.g., a cheap model for the fix, a strong model for the review.

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO_DIR="${1:-.}"

# Step 1: Fast model does the implementation
opencode run \
  --model openrouter/openai/gpt-4o \
  --dir "$REPO_DIR" \
  "Implement the changes described in TASK.md"

# Step 2: Strong model reviews the result (read-only)
opencode run \
  --model openrouter/google/gemini-2.5-pro \
  --agent plan \
  --dir "$REPO_DIR" \
  "Review all changes made since the last commit. Run 'git diff' to see them. \
   Write a critical review to review.md. Flag any bugs, security issues, or logic errors."
```

### 5. Enhanced reasoning with --variant

For tasks that benefit from deeper reasoning (architecture, debugging, root cause analysis):

```bash
opencode run \
  --model openrouter/qwen/qwen3.5-plus-02-15 \
  --variant high \
  --dir "$REPO_DIR" \
  "Diagnose why the auth middleware is leaking sessions under load. \
   Read the middleware code and the test output, then write a fix."
```

---

## What opencode does NOT have (differences from Claude Code CLI)

When migrating from `claude -p` harnesses, be aware of these gaps:

| Claude Code CLI | OpenCode equivalent |
|---|---|
| `--yolo` / `--dangerously-skip-permissions` | Not needed — `build` agent auto-approves all |
| `--worktree <name>` | None — create worktrees manually with `git worktree add`, then use `--dir` |
| `--append-system-prompt-file <path>` | None — read the file and prepend its content to the prompt |
| `--output-format text` | `--format default` (already the default) |
| `--no-session-persistence` | Not needed — sessions are one-shot by default |
| `--max-turns N` | No equivalent |
| `-p <prompt>` | Prompt is a positional arg at the end (no flag) |

### Worktree handling example

```bash
# Create worktree manually
WORKTREE_DIR=".dev-team/worktrees/my-feature"
mkdir -p "$(dirname "$WORKTREE_DIR")"
git worktree add -B my-feature "$WORKTREE_DIR"

# Run opencode in the worktree
opencode run --model "$MODEL" --dir "$WORKTREE_DIR" "Implement the feature"

# Clean up
git worktree remove "$WORKTREE_DIR"
git branch -D my-feature
```

### System prompt injection example

```bash
# Read system prompt and prepend to user prompt
SYSTEM_PROMPT=$(cat prompts/qa.md)
USER_PROMPT="Verify that TASK-1 was correctly implemented."
FULL_PROMPT="${SYSTEM_PROMPT}

---

${USER_PROMPT}"

opencode run --model "$MODEL" "$FULL_PROMPT"
```

---

## Environment variables (for CI/CD)

| Variable | Purpose | Example |
|----------|---------|---------|
| `OPENCODE_CONFIG_CONTENT` | Inline JSON config override | `export OPENCODE_CONFIG_CONTENT='{"model":"openrouter/openai/gpt-4o"}'` |
| `OPENCODE_DATA_DIR` | Custom session/log storage path | `export OPENCODE_DATA_DIR=/tmp/opencode_data` |

Example GitHub Action step:

```yaml
- name: AI Code Review
  env:
    OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
  run: |
    opencode run \
      --model openrouter/openai/gpt-4o \
      --agent plan \
      "Review the PR changes. Run 'git diff origin/main...HEAD'. Write review.md."
```

---

## Error handling in harnesses

Network timeouts and API failures happen. Wrap calls with retry logic:

```bash
run_opencode() {
  local retries="${OPENCODE_RETRIES:-3}"
  local attempt=1
  while [ $attempt -le $retries ]; do
    if output=$(opencode run "$@" 2>&1); then
      echo "$output"
      return 0
    fi
    echo "Attempt $attempt failed, retrying..." >&2
    attempt=$((attempt + 1))
    sleep $((attempt * 2))
  done
  echo "opencode run failed after $retries attempts" >&2
  return 1
}

# Usage
run_opencode --model openrouter/openai/gpt-4o "Fix the build errors"
```

## Prompt engineering tips for harnesses

- **Be specific about output location** — tell the model where to write results (e.g., "write the review to `review.md`")
- **Reference project context files** — include instructions like "Read CLAUDE.md for project conventions" or "Check package.json for available scripts"
- **Scope the work** — limit to specific directories or files to avoid the model wandering the whole repo
- **Chain git commands in the prompt** — e.g., "Run `git diff HEAD~1 HEAD` to see changes" gives the model the diff without you having to pipe it in
- **Use `--variant high`** for complex reasoning tasks (debugging, architecture, root cause analysis)
- **Attach files with `-f`** when the model needs to read specific files that aren't in the working directory

## Useful management commands

```bash
# List available models (verify before hardcoding)
opencode models
opencode models openrouter | grep -i qwen

# List configured agents and their permissions
opencode agent list

# Export a session for debugging
opencode export <sessionID>

# Show token usage and cost stats
opencode stats
```
