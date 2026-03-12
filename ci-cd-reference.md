# CI/CD Pipeline Reference

## GitHub Actions Workflow (content-ci-cd-template)

### Workflow Trigger
```yaml
on:
  push:
    branches: ['*']
```

### Required Secrets
```
DEMISTO_BASE_URL    # XSOAR instance URL
DEMISTO_API_KEY     # XSOAR API key
```

### Required Variables (XSOAR 8/XSIAM only)
```
XSIAM_AUTH_ID       # Auth ID for XSOAR 8
```

### Full Workflow Steps

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    env:
      BRANCH_NAME: ${{ github.ref_name }}
      DEFAULT_BRANCH: ${{ github.event.repository.default_branch }}
      DEMISTO_README_VALIDATION: false
    steps:
      # 1. Checkout repos
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/checkout@v4
        with:
          repository: demisto/content
          path: content

      # 2. Setup tools
      - name: Install Poetry
        uses: Gr1N/setup-poetry@v9
      - name: Setup Python 3.9
        uses: actions/setup-python@v5
        with:
          python-version: '3.9.12'
          cache: poetry
      - name: Install Python deps
        run: poetry install
      - name: Install Node
        run: cd content && npm ci --ignore-scripts

      # 3. Prepare environment
      - name: Activate venv and set paths
        run: |
          echo "PATH=$(poetry env info --path)/bin:$PATH" >> $GITHUB_ENV
          echo "PYTHONPATH=${GITHUB_WORKSPACE}:${GITHUB_WORKSPACE}/content:..." >> $GITHUB_ENV

      # 4. Find modified packs
      - name: Get modified packs
        run: |
          NEW_PACKS_FOLDER=$(python build_related_scripts/get_modified_packs.py --repo-path .)
          echo "NEW_PACKS_FOLDER=$NEW_PACKS_FOLDER" >> $GITHUB_ENV

      # 5. Run pre-commit (lint + validate + tests)
      - name: Copy mock files
        run: |
          cp content/Packs/Base/Scripts/CommonServerPython/CommonServerPython.py .
          cp content/Tests/demistomock/demistomock.py .
      - name: Pre-commit
        run: demisto-sdk pre-commit -g --prev-version ${DEFAULT_BRANCH}

      # 6. Build packs
      - name: Prepare content
        if: env.NEW_PACKS_FOLDER != ''
        run: demisto-sdk prepare-content -i $NEW_PACKS_FOLDER -o artifact_packs

      # 7. Deploy (on merge to default branch only)
      - name: Upload packs
        if: env.BRANCH_NAME == env.DEFAULT_BRANCH
        env:
          DEMISTO_BASE_URL: ${{ secrets.DEMISTO_BASE_URL }}
          DEMISTO_API_KEY: ${{ secrets.DEMISTO_API_KEY }}
        run: |
          for pack in artifact_packs/*.zip; do
            demisto-sdk upload -i "$pack" --insecure
          done
```

## Local CI/CD Simulation

Run these commands locally to simulate what CI does:

```bash
# 1. Validate pack structure
demisto-sdk validate -i Packs/<PackName>

# 2. Run pre-commit (full suite with Docker)
demisto-sdk pre-commit -i Packs/<PackName> --show-diff-on-failure

# 3. Build uploadable pack
demisto-sdk zip-packs -i Packs/<PackName> -o build_output

# 4. Upload to dev instance
export DEMISTO_BASE_URL=https://your-xsoar.example.com
export DEMISTO_API_KEY=your-api-key
demisto-sdk upload -i Packs/<PackName> --insecure
```

## Pre-commit Hooks Reference

The pre-commit config runs these checks:
1. **check-json** - Valid JSON
2. **check-yaml** - Valid YAML
3. **check-ast** - Valid Python syntax
4. **check-merge-conflict** - No merge conflict markers
5. **debug-statements** - No leftover breakpoints
6. **name-tests-test** - Test files end with `_test.py`
7. **check-added-large-files** - Max 5MB per file
8. **pycln** - Remove unused imports
9. **ruff-format** - Code formatting
10. **ruff** - Linting rules
11. **mypy** - Static type checking

## Marketplace PR CI Checks

When you submit a PR to demisto/content, these automated checks run:
- Contribution form verification
- Security label check
- Code owners validation
- Pre-commit (lint, format, validate, tests)
- AI reviewer (optional)
- Release notes review
- Secrets detection
- Protected files check

## xsoar_config.json Structure

For content-ci-cd-template deployments:
```json
{
    "custom_packs": [
        {
            "id": "PackName",
            "url": "path/to/pack.zip"
        }
    ],
    "marketplace_packs": [
        {
            "id": "Base",
            "version": "latest"
        },
        {
            "id": "CommonScripts",
            "version": "latest"
        }
    ],
    "lists": [],
    "jobs": []
}
```
