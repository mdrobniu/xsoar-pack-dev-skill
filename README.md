# xsoar-pack-dev

A Claude Code skill for the complete Cortex XSOAR content pack development lifecycle.

Build, test, validate, and deploy XSOAR content packs using natural language -- from scaffolding a new pack to uploading it to your XSOAR instance.

## What It Does

This skill turns Claude Code into an XSOAR content development expert that follows the official Palo Alto Networks standards. It guides you through the entire workflow:

| Phase | What Happens |
|-------|-------------|
| **Survey** | Asks your setup: local vs marketplace, XSOAR 6.x instance details |
| **Repo Setup** | Clones content fork or ci-cd-template, creates feature branches |
| **Create** | Scaffolds packs via `demisto-sdk init` with proper metadata |
| **Develop** | Writes integrations, scripts, playbooks -- code AND tests together |
| **Document** | Generates README.md, release notes, _description.md |
| **Test** | Runs pytest, copies test deps (CommonServerPython, demistomock) |
| **Lint** | Runs flake8/ruff or `demisto-sdk pre-commit` |
| **Validate** | Runs `demisto-sdk validate` to catch structural issues |
| **Commit** | Only after all checks pass -- never before |
| **Build/Deploy** | `demisto-sdk zip-packs` with Lists bug workaround, upload to XSOAR |

## Quick Start

### Install

Copy the skill folder into your Claude Code skills directory:

```bash
# Clone this repo
git clone git@github.com:mdrobniu/xsoar-pack-dev-skill.git

# Copy to your Claude Code skills directory
cp -r xsoar-pack-dev-skill ~/.claude/skills/xsoar-pack-dev
```

Or install directly:

```bash
mkdir -p ~/.claude/skills/xsoar-pack-dev
curl -sL https://github.com/mdrobniu/xsoar-pack-dev-skill/archive/refs/heads/main.tar.gz \
  | tar -xz --strip-components=1 -C ~/.claude/skills/xsoar-pack-dev
```

### Use

In any Claude Code session:

```
/xsoar-pack-dev create MyNewPack
/xsoar-pack-dev add-integration MyNewPack
/xsoar-pack-dev test MyNewPack
/xsoar-pack-dev build MyNewPack
```

## Skill Files

| File | Lines | Purpose |
|------|-------|---------|
| `SKILL.md` | ~2,080 | Main skill -- full 8-phase workflow, code patterns, error recovery |
| `yaml-templates.md` | ~235 | Integration, Script, Playbook YAML templates |
| `test-patterns.md` | ~262 | Unit test patterns, fixtures, mocking examples |
| `ci-cd-reference.md` | ~164 | GitHub Actions workflows, pre-commit hooks |
| `pack-metadata-reference.md` | ~107 | pack_metadata.json schema, categories, support types |

**Total: ~2,850 lines** of battle-tested XSOAR development knowledge.

## What You Can Build

- **Integrations** -- Connect XSOAR to external services (REST APIs, databases, SIEMs)
- **Scripts** -- Automation scripts for playbook tasks
- **Playbooks** -- YAML-based incident response workflows
- **Classifiers/Mappers** -- Incident ingestion and field mapping
- **Lists** -- Shared data lists (allow/deny lists, config data)
- **Incident Fields/Types** -- Custom incident schema

## Key Features

- **Strict workflow enforcement** -- won't let you commit untested code
- **demisto-sdk integration** -- validate, pre-commit, zip-packs with known bug workarounds
- **Marketplace-ready** -- follows official Palo Alto content repo conventions
- **Local pack support** -- works with content-ci-cd-template repos too
- **Version management** -- automatic semantic versioning and release notes
- **ASCII enforcement** -- catches UTF-8 characters that break demisto-sdk uploads
- **Test dependency setup** -- auto-copies CommonServerPython.py, demistomock.py, etc.

## Requirements

- [Claude Code](https://claude.ai/code) CLI
- Python 3.8 - 3.10
- [demisto-sdk](https://github.com/demisto/demisto-sdk) (`pip install demisto-sdk`)
- Docker (for `demisto-sdk pre-commit` hooks)
- An XSOAR 6.x instance (for deployment)

## Known SDK Notes

These are documented in the skill with workarounds:

- `demisto-sdk lint` was removed in SDK >= 1.38 -- use `pre-commit` instead
- `demisto-sdk pre-commit` requires files to be git-staged first
- `demisto-sdk zip-packs` has a Lists processing bug -- skill includes workaround
- CI-only hooks (xsoar-lint, secrets) fail locally -- safe to ignore

## Project Structure

When the skill creates a pack, it follows the standard XSOAR content layout:

```
Packs/MyPack/
  pack_metadata.json
  README.md
  ReleaseNotes/
    1_0_0.md
  Integrations/
    MyIntegration/
      MyIntegration.py
      MyIntegration.yml
      MyIntegration_test.py
      README.md
  Scripts/
    MyScript/
      MyScript.py
      MyScript.yml
      MyScript_test.py
  Playbooks/
    MyPlaybook.yml
  Lists/
    MyList/
      MyList.json
      MyList_data.txt
```

## Contributing

Contributions welcome! If you find issues or have improvements:

1. Fork this repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

Apache 2.0 -- see [LICENSE](LICENSE).
