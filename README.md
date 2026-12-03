# Chankay demo template

Use **Use this template** to create an independent, trusted demo repository. The included rotation study is a dependency-free example. Edit the three files in `site/` or replace `scripts/build-demo.sh` with your project's build and verification steps. Each demo builds in its own repository.

## Connect a project

1. Choose an available, lowercase, hyphen-separated slug. The starter uses the repository name by default. Register the same slug in the site's Payload **Demos** collection. Its published record and gateway setting control when the public URL is served.
2. In the demo repository, create the GitHub Actions environment **release**. Restrict deployment branches to the release branch. Protect this branch and review changes to workflows, scripts and dependency locks before merging. Grant environment administration and release-workflow editing only to trusted maintainers.
3. Set environment variable `R2_ENDPOINT_URL` to the R2 account's HTTPS S3 endpoint. Add `R2_ACCESS_KEY_ID` and `R2_SECRET_ACCESS_KEY` as environment secrets. Provision Object Read & Write access scoped to the **chankay-demo-assets** bucket. Only the publisher step receives this credential. Its R2 grant covers that entire bucket, including other projects and shell objects. Every repository trusted with this grant is a bucket-level publisher. Use a separately controlled broker or isolated bucket if maintainers require storage-enforced project isolation.
4. For a different slug, configure environment variable `DEMO_SLUG` and pass the same `slug` input in the caller workflow. For a different release branch, set `DEMO_RELEASE_BRANCH`, update the caller's push trigger, and restrict the GitHub environment to that branch. Defaults are the repository name and its default branch. The provided push trigger selects `main`. The optional `locale` input accepts `en` (default) and `zh-CN`.
5. Keep the reusable workflow pinned to a reviewed full commit SHA. The caller grants `contents: read` and `actions: read` and passes the two R2 secret names explicitly under `secrets`. The publishing job selects the caller repository's `release` environment. A push to the selected branch or a manual run on it publishes. A pull request only builds.

## Node dependencies

The static starter builds with Python alone. When adding Node dependencies, put the manifest and lockfile at the repository root. Pin an exact version in `package.json`, for example `"packageManager": "pnpm@11.23.0"`. Use Node.js 22.13 or newer for that version. Enable pnpm with `corepack enable pnpm`, use `pnpm add` for dependencies and commit `pnpm-lock.yaml`. Use `pnpm install --frozen-lockfile` to reproduce the install locally.

The shared build checks the package manager, rejects committed npm and Yarn lockfiles, then installs dependencies once with the pinned pnpm version. In a Node demo, a typical `scripts/build-demo.sh` runs `pnpm run build` after the standard shell preamble. Existing demos adopt this contract by updating their workflow SHA and migrating their build scripts together.

## Static output

The build runs with Node.js 22, Python 3 and the variables `DEMO_SLUG`, `DEMO_RELEASE` (full commit SHA) and `DEMO_LOCALE`. Write ordinary static files to `dist/`. Include `index.html`, a head marker `<meta name="chankay-shell" content="v1">`, and body containers with `data-shell-slot="header"` and `data-shell-slot="footer"` in that order. Keep application mounts outside these containers. The gateway adds shared shell content on request. Each HTML page has its own shell markers.

Use `/<slug>/_r/<sha>/` for demo asset URLs. The publisher resolves HTML references to scripts, stylesheets, icons, preloads and media, plus manifest icons, and verifies their release prefix and membership in the artifact. Canonical and navigation links can point to public pages. The example builds canonical and asset URLs from validated inputs.

Run the starter locally from a Git checkout:

```sh
DEMO_SLUG=rotation-study DEMO_RELEASE="$(git rev-parse HEAD)" bash scripts/build-demo.sh
python3 -m unittest discover -s tests -v
```

The release format supports up to 256 files, 8 MiB per file, 24 MiB total and a 64 KiB inventory. Supported extensions are defined in `publisher/release.py`. A supplied `release.json` must match the independently generated locale, path, size, SHA-256 and content type of every file. Verified legacy inventories retain their original bytes.

## Release protocol

The first GitHub-hosted job checks out the demo source, runs its build and uploads `dist/`. The publisher runs on a fresh runner, checks out the central workflow's own repository and commit, verifies the artifact's repository, workflow run, commit, size and digest, then reads files directly from the ZIP as data. It validates file paths, sizes, MIME types and shell markup before accessing R2.

Each asset is conditionally created in `projects/<slug>/releases/<sha>/` and read back. Existing bytes and content types must match. The verified inventory is written last. The publisher checks that the candidate commit descends from the active commit, then conditionally updates `projects/<slug>/current.json` using its previous ETag or a create-only precondition. If another run wins the write, the publisher checks the new active commit before trying again. Legacy pointers are read by commit SHA and the next promotion writes a SHA-only pointer. Failed partial uploads can be retried, and an identical commit is idempotent. To roll back, revert the app change and publish the resulting reviewed commit.

A green build proves that the app produced a GitHub artifact. A successful publish step verifies its immutable R2 files and current pointer. After the Payload route is enabled, check the release header and the rendered shell and app at `https://demos.chankay.com/<slug>/`.

The release uses the hosted runner's AWS CLI and GitHub CLI. [Cloudflare R2 conditional write semantics](https://developers.cloudflare.com/r2/api/s3/conditional-operations/) and [GitHub reusable workflow identity](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#job-context) document the storage and checkout guarantees.
