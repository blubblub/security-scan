# security-scan

The security scan that Blub Blub's public repositories run on every push and
pull request: gitleaks for secrets, osv-scanner for vulnerable dependencies,
semgrep weekly, and a check of changed coding-assistant config.

Each public repo calls it from `.github/workflows/security.yml`:

```yaml
jobs:
  scan:
    uses: blubblub/security-scan/.github/workflows/scan.yml@ci-v1
    secrets:
      SLACK_WEBHOOK: ${{ secrets.BLUBSECURITY_SLACK_WEBHOOK }}
```

This repo is generated; changes made here are overwritten.
