# Demo development

Use pnpm for Node dependencies. Pin an exact pnpm version in the root package.json, use `pnpm add` to change dependencies, and commit pnpm-lock.yaml with manifest changes. Keep npm and Yarn lockfiles out of the repository.

The shared workflow runs `pnpm install --frozen-lockfile` before invoking scripts/build-demo.sh. Keep the build script focused on building and verifying dist. For the dependency-free starter, use the existing Python build directly.
