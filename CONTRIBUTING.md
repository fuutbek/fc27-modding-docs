# Contributing

Corrections, missing details and new findings are welcome. Small, well-tested notes are more useful than long guides.

## Ground rules

- **Do not upload game files.** This includes databases, metadata, localization files, textures, models, SDK files, `.fifaproject` and `.fifamod` files. Short excerpts that show a format are fine.
- **Do not upload logos, kits or photos** that you do not have the right to share.
- **Do not post anti-cheat bypasses**, encryption keys, cracks or anything aimed at online modes.
- **Do not guess.** If something is untested, say so or leave a `[TODO: ...]`.
- **Remove personal data** from logs, screenshots and paths, such as Windows user names and EA account names.

## Report a problem or correction

Search the existing issues, then open a new one with:

- Title update, FET version and Mod Manager version
- What you changed, with full asset paths
- What you expected and what happened
- Exact error text, if there was any
- Whether the unmodified game and your last working build still run

Please do not attach crash dumps publicly, because they can contain personal data. Quote the relevant lines instead.

## Submit a pull request

1. Fork the repository and create a branch.
2. Make one focused change per pull request.
3. Preview the Markdown and check that links work.
4. In the description, explain how you tested the change and on which title update.

To fill in a `[TODO: ...]`, replace the whole marker and state your source or test in the pull request.

## Style

- Write in clear, concise English.
- Put paths, file names, table names and IDs in `backticks`.
- Use placeholders such as `<team id>` instead of values from your own mod.
- Mark uncertain statements with the [reliability labels](README.md#how-reliable-is-each-note).
- Name the title update when behaviour depends on the version.

For troubleshooting entries, use this structure:

```markdown
### Short description of the symptom

**Cause:** what was wrong, or "Unproven" with your best theory.

**Fix:** the steps that solved it.
```

## License

By contributing, you agree that your contribution is released under the [MIT License](LICENSE).
