# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed
- README reworked after auditing it with NiceDocs' own skills. Added a quick start,
  "How it works", Codex CLI install (`codex plugin add`), update and uninstall commands for
  each platform, requirements, troubleshooting, and a support section.
- CONTRIBUTING expanded with ways to contribute, setup, writing conventions, the files to
  update when adding a skill, and the release and upstream-sync steps.
- Project-docs templates renamed to `*.md.tmpl`, so the docs site offers them as downloads.
- Spelling standardized to US English across all docs and skills.
- `docs/sources.md` skill map converted from a text diagram to an accessible table.
- CI actions updated to current major versions.

### Added
- `docs-review` now covers UI copy audits, microcopy patterns, error recovery,
  and how to choose between inline help and linked documentation.
- `docs-design` skill for visual design: themes and extensions, layout and callouts,
  screenshots and screenshot style guides, diagrams, animated GIFs and video, badges, and
  alt text. Adapted from the WTD Sphinx themes page and selected WTD newsletter sections.
- GitHub badge row, repository link, and GitHub footer icon on the docs site landing page.
- Documentation site built with Sphinx, MyST, and Furo, configured for Read the Docs
  (`.readthedocs.yaml`, `docs/conf.py`, `index.md`), with a docs build job in CI.
- Pull request template with a docs checklist.
- Weekly external link-check workflow (lychee).

## [0.1.0] - 2026-11-16

### Added
- Six skills adapted from the Write the Docs Documentation Guide (writethedocs/www@c37669d):
  `docs-principles`, `project-docs`, `docs-review`, `docs-markup`, `docs-tooling`, `docs-advocacy`.
- Manifests for Claude Code (plugin + marketplace), Codex (plugin + marketplace), and Gemini CLI.
- `scripts/install.sh` for OpenCode, Cursor, Copilot, Claude, Gemini, and generic Agent Skills folders.
- `scripts/validate.py` and a GitHub Actions workflow.
- Dual licensing (content CC BY-NC-SA 4.0, code MIT), with a REUSE mapping and attribution.
