# Freenet Agent Skills

## Updating the Version

When making changes to the plugin:

1. **Update marketplace.json**: Increment the version in `.claude-plugin/marketplace.json` → `plugins[0].version`. Claude Code installs and updates the plugin by this number: a change merged without a bump does not reach people who already have the plugin until the next bump. (It ignores `metadata.version`, so do not add one.)
2. **Update CHANGELOG.md**: Add entry at the top with date and changes
3. **Commit both files**: Ensure both files are committed together

CI will fail if skills, agents or `.claude-plugin/` are changed without a version bump in `marketplace.json` and an entry in `CHANGELOG.md`.

### Version Numbering

Follow semantic versioning (MAJOR.MINOR.PATCH):
- **MAJOR**: Breaking changes to skill structure or API
- **MINOR**: New skills or significant feature additions
- **PATCH**: Bug fixes, documentation updates, minor improvements

See [CHANGELOG.md](CHANGELOG.md) for full version history.
