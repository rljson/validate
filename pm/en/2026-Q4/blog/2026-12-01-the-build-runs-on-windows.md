<!--
@license
Copyright (c) rljson

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# The build runs on Windows

## Motivation

- `pnpm run build` ended with `cp README* dist && mkdir dist/src && cp
  src/example.ts dist/src`.
- On Windows, pnpm runs scripts with `cmd.exe`. It knows no `cp`, and its
  built-in `mkdir` refuses `dist/src` with a syntax error.
- `pnpm publish` runs the build in `prepublishOnly`, so the package could
  not be packed, let alone published, on a Windows machine.
- Setting pnpm's `script-shell` to a Bash does not help there: `pnpm
  publish` ignores it for its lifecycle scripts.

## Strategy

- Copy with Node, which runs the same everywhere, instead of shell
  commands
- Use the script the repo already holds: `scripts/copy-readme-to-dist.js`
  copies the READMEs into `dist` and `src/example.ts` into `dist/src`, and
  creates `dist/src` itself

## Implementation

- `build` is now `npx vite build && tsc && node
  scripts/copy-readme-to-dist.js`
- `dist` holds the same files as before: the READMEs at its root and
  `src/example.ts` under `dist/src`
- Checked with `pnpm publish --no-git-checks --dry-run` in PowerShell: the
  tests pass, the files are copied, and the tarball lists
  `dist/README.md` and `dist/src/example.ts`

## Changelog

- The sections released earlier got their versions: the DNA 0.4.0 entry
  under `0.0.17`, the update to `@rljson/rljson` 0.0.92 under `0.0.18`

## Open Points

- The `vite.config.mts` still uses `__dirname`; Vite warns that a future
  major version will not support it with its native config loader
