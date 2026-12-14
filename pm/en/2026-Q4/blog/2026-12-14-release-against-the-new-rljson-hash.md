<!--
@license
Copyright (c) rljson

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Release against the new @rljson/hash

## Motivation

- `@rljson/validate` depends on `@rljson/hash` with `^0.0.22`.
- For a `0.0.x` version a caret range allows exactly that one version:
  `^0.0.22` matches `0.0.22` and nothing else.
- `@rljson/hash` gets a new patch release. Without a release of its own,
  `validate` would keep pinning the old `hash`, and a package that uses
  both would resolve two different versions of `hash`.
- Goal: `validate` follows `hash` to its new version, so everything that
  uses both shares one `hash`.

## Strategy

- Change no code in `validate`.
- Point the dependency on `@rljson/hash` to the new version.
- Release `validate` as a patch: its API and behaviour stay the same.

## Implementation

- `package.json` names the new `@rljson/hash` version in place of
  `^0.0.22`; `pnpm-lock.yaml` follows.
- The tests run unchanged against the new `hash` and pass with full
  coverage.

## Dependency updates

- `@rljson/hash`: the tests now run in the `prebuild` script instead of
  in `build`, and the JSON types are imported as types only. Neither
  changes how `validate` calls `hash`: the hashing functions and their
  results are the same.

## Open Points

- As long as the rljson packages are on `0.0.x`, every patch of a
  dependency needs a release of each package that uses it. A version
  `0.1.0` or higher would let a caret range accept patches again.
