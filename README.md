# ACLI Atlassian CLI Options Reference

This repo exists to make it **fast and reliable** for people (and especially AI agents) to generate correct `acli` commands without guessing flags or trawling the full online docs.

- **What this repo is**: a curated, copy/paste-friendly reference of `acli` commands + flags.
- **What this repo is not**: a replacement for Atlassian’s official docs, and not an installer.

The source of truth for the actual options list in this repo is:
- **Reference doc**: `acli_reference.md`

Upstream official docs index:
- [Atlassian CLI command reference](https://developer.atlassian.com/cloud/acli/reference/commands/)

## Why we made this

- **Reduce “flag hallucinations”**: AI assistants and humans frequently invent or mix up `acli` flags; this repo provides a known-good list to pull from.
- **Speed**: you can search one file and copy a working command quickly.
- **Consistency**: encourages one canonical way to run common `acli` operations across the team.

## How to use it (high level)

- **Add it as a Custom Doc in Cursor (or similar editor)**: add `acli_reference.md` as a Custom Doc so the editor/agent can reference it while generating commands.
  - Raw URL to add: `https://raw.githubusercontent.com/ericmason/acli_docs/master/acli_reference.md`
- **Tag it (if your editor supports tagging)**: use a consistent tag (e.g. `acli`) so you can explicitly reference it in prompts.
- **When writing a command**: copy the exact flags and ordering from `acli_reference.md`.
- **When unsure**: validate locally with `acli <command> --help` (your installed version may differ from the docs).

## Updating this repo

If `acli` adds/changes commands or flags:
- Update `acli_reference.md` to match the new behavior.
- Prefer adding/refreshing upstream doc links for the affected commands.
