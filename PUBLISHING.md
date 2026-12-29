# Publish the visual dashboard

The repository includes a responsive dashboard at [index.html](index.html), plus the original dashboard source at [docs/index.html](docs/index.html).

## One-time GitHub Pages setup

The connected GitHub integration cannot create the repository's Pages site automatically. A maintainer must enable it once:

1. Open **Settings → Pages** in this repository:
   https://github.com/unknowndevice64/test-repo/settings/pages
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Open **Actions → Deploy Mission Control dashboard**:
   https://github.com/unknowndevice64/test-repo/actions/workflows/pages.yml
4. Select **Run workflow**, choose the `main` branch, and start the workflow.
5. Confirm the run completes successfully.

After a successful deployment, the expected site URL is:

https://unknowndevice64.github.io/test-repo/

The workflow is configured to deploy the static dashboard and reference files on pushes to `main`, and can also be run manually.

## Troubleshooting

- If `Configure GitHub Pages` says the Pages site cannot be found or created, complete step 1–2 first; the connected GitHub integration cannot change the Pages repository setting.
- If the deployment job fails, open the workflow run and inspect the failed step.
- The dashboard links to the repository's Markdown documents and defensive examples. It has no runtime service or external database.

