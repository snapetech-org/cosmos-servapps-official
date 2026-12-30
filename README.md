# Cosmos ServApps catalog

This fork holds application descriptions, icons and screenshots used to build a Cosmos application catalog. Each folder in [servapps](servapps/) supplies one catalog entry.

[Browse apps](servapps/) · [Catalog settings](config.json) · [Generator](index.js) · [Validation](package.json) · [Licence](LICENCE)

## Review an entry

1. Compare the app’s `description.json` with a similar entry. The generator uses the directory name as the application ID.
2. Check `icon.png` and the files in `screenshots/`. Optional files in `artefacts/` are indexed by name. Remove credentials and personal details from captures.
3. From a clean checkout with Node.js and npm, run `npm ci` and `npm run validate`. Inspect the resulting validation messages before submitting changes.

## Publishing a separate catalog

The generator constructs asset URLs using the upstream GitHub Pages host. Review those URLs and the catalog configuration before publishing a separate instance. A local change to this fork does not update upstream listings.

## Security scanning

Run scripts/security-scan-local.sh for local Semgrep Community Edition and applicable Trivy scans. Public GitHub Actions workflows run these scans on changes and weekly, alongside any existing CodeQL workflow. See [the scanning guide](docs/security-scanning.md) for offline setup and updates. Run scripts/install-security-hooks.sh once to enable the staged Semgrep pre-commit hook.
