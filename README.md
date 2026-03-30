# Selflify Preview Comment Placeholder Action

Create or update a “pending” pull request comment while preview deployments are still running.

## Required permissions

The workflow needs `issues: write` or `pull-requests: write`.

## Usage

```yaml
- uses: Selflify/preview-comment-placeholder-action@v1
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
    pr-number: ${{ needs.prepare.outputs.pr_number }}
    path-name: ${{ needs.prepare.outputs.path_name }}
    site-names-json: ${{ needs.prepare.outputs.site_names }}
```

## Marketplace-style repository layout

- `action.yml` exposes the composite action
- `README.md` doubles as the Marketplace documentation page
- `LICENSE` makes the public repo ready for reuse
- `v1` is the consumer-facing stable tag

## Publishing flow

1. push the repository updates
2. tag the current compatible version as `v1`
3. optionally create a GitHub Release
4. publish the repo to GitHub Marketplace from the GitHub UI when needed
