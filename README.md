# hello-plugin

The sample plugin for abinest. It shows every part of the plugin system in one small project:

- a **server entry** with a session-bound `GET /ping` route that returns the user id, a `GET /calls` route and a `/hello` slash command that replies as the plugin's persona,
- a **panel entry** that adds a button to the room header,
- **Prisma storage** in the plugin's own Postgres schema.

New to plugins? Start with the [quickstart](https://abinest.github.io/docs/plugins/quickstart).

## Use it as a starting point

1. Copy this repository.
2. In `plugin.json`, set your own `id`, `version`, `persona` and `engines`.
3. In `package.json`, rename the package.
4. In `prisma/schema.prisma`, rename the schema to `p_` plus your id with `-` replaced by `_`. It must match the plugin's schema name.
5. Replace the routes and the command in `src/plugin.ts`.

The [manifest reference](https://abinest.github.io/docs/plugins/manifest) describes each `plugin.json` field.

## Commands

| Command                   | Description                                       |
| ------------------------- | ------------------------------------------------- |
| `pnpm build`              | Builds the plugin (`abinest build`)               |
| `pnpm dev`                | Rebuilds on change (`abinest watch`)              |
| `pnpm run pack`           | Produces `out/<id>-<version>.tgz` and `.sha256`   |
| `pnpm test`               | Generates the Prisma client, runs the tests       |
| `pnpm lint` / `typecheck` | ESLint / type check                               |
| `pnpm changeset`          | Adds a changeset                                  |
| `pnpm changeset:version`  | Bumps the version and CHANGELOG, syncs `plugin.json` |
| `pnpm release`            | Creates the `X.Y.Z` tag and pushes it to `origin` |

Use `pnpm run pack`, not `pnpm pack`: the latter is pnpm's own command and builds an npm tarball.

## Setup

The `@abinest/*` packages are on GitHub Packages. To install locally, sign in with a token that has `read:packages`:

```sh
export NODE_AUTH_TOKEN=<token>
echo "//npm.pkg.github.com/:_authToken=\${NODE_AUTH_TOKEN}" >> ~/.npmrc
pnpm install
```

See [Packages](https://abinest.github.io/docs/reference/packages) for details.

## Release

1. Add a changeset with `pnpm changeset`, pick the bump type and write the summary. Commit the generated file.
2. Run `pnpm changeset:version`. It updates `package.json` and `CHANGELOG.md`, and sets the `plugin.json` version to the same value.
3. Commit: `git commit -am "Release X.Y.Z"`. The working tree must be clean.
4. Run `pnpm release`. It stops if the `package.json` and `plugin.json` versions differ, then creates the `X.Y.Z` tag and pushes `HEAD` and the tag.
5. [`release.yml`](./.github/workflows/release.yml) calls the shared workflow in [`abinest/gh-actions`](https://github.com/abinest/gh-actions). It compares the tag with the `plugin.json` version and attaches the archive and its checksum to the GitHub Release.

Files of a published release are never overwritten. If something goes wrong, fix it with a new patch version. See [Releasing](https://abinest.github.io/docs/plugins/releasing).

## License

[Apache-2.0](./LICENSE)
