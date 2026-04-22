# TODO

## Uncertain replacements

- No occurrences were found for the four specified legacy repository URLs (HTTPS or SSH) in this repository.
- No obvious relative references that assume the old repository structure were detected.

## Potentially breaking changes

- `package.json` still uses `"name": "@davidsneighbour/github-config"`. Renaming this package scope to an organisation-owned scope (for example, `@gohugo-ananke/github-config`) may affect downstream tooling or automation that references the current package name.

## Structural improvements

- Add a link-audit CI check (for example, markdown link validation and repository owner consistency checks) to automatically detect legacy references during pull requests.
- Consider documenting canonical repository names and URLs in a single source of truth file (for example, `docs/repository-map.md`) for reuse across templates and docs.

## Cross-repo inconsistencies

- Verify that all sibling repositories in the Ananke organisation have completed migration from user-owned URLs to organisation-owned URLs.
- Verify naming consistency between repository names and module/package identifiers across repositories.
