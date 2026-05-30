# AGENTS.md

This repository packages the Zotero tag classifier skill and local plugin adapters.

## Project Structure

- `skills/zotero-tag-classifier/`: Platform-neutral skill copied from Laxpud's Vibekits repository.
- `.codex-plugin/`: Codex plugin adapter metadata.
- `.claude-plugin/`: Claude Code plugin adapter metadata and development marketplace.

## Development Rules

Keep skill content platform neutral. Put Codex-specific metadata only in `.codex-plugin/` and Claude Code-specific metadata only in `.claude-plugin/`.
