# Karpathy Cursor Rules

Andrej Karpathy's coding discipline guidelines, adapted for [Cursor](https://cursor.com/) as `.mdc` rule files.

Based on [andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills).

## What's Inside

A single Cursor rule file (`.cursor/rules/karpathy-coding-discipline.mdc`) that enforces 4 core principles:

1. **Think Before Coding** — Don't assume. Surface confusion. Ask when uncertain.
2. **Simplicity First** — Minimum code that solves the problem. Nothing speculative.
3. **Surgical Changes** — Touch only what you must. Clean up only your own mess.
4. **Goal-Driven Execution** — Define success criteria. Loop until verified.

## Usage

Copy the rule file into your project:

```bash
# Create the rules directory if it doesn't exist
mkdir -p .cursor/rules

# Download the rule file
curl -o .cursor/rules/karpathy-coding-discipline.mdc \
  https://raw.githubusercontent.com/silwings1986/karpathy-cursor-rules/main/.cursor/rules/karpathy-coding-discipline.mdc
```

The rule is set to `alwaysApply: true`, so it will automatically apply to every Cursor conversation in the project.

## License

MIT
