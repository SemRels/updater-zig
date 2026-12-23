# updater-zig

[![Latest Release](https://img.shields.io/github/v/release/SemRels/updater-zig?label=version&color=blue)](https://github.com/SemRels/updater-zig/releases/latest)
[![CI](https://github.com/SemRels/updater-zig/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/updater-zig/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/updater-zig)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/updater-zig/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/updater-zig)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/updater-zig)](https://api.reuse.software/info/github.com/SemRels/updater-zig)

Updates the package version in `build.zig.zon`, the manifest file for
[Zig](https://ziglang.org)'s build system and package manager.

This plugin is distributed as the standalone Go binary
`semrel-plugin-updater-zig`. semrel starts the binary and talks to it over the
semrel gRPC plugin protocol (see [Protocol](#protocol)). Install the binary in
`~/.semrel/plugins/` or anywhere on your `$PATH`.

## Protocol

This plugin speaks **only** the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
built on [hashicorp/go-plugin](https://github.com/hashicorp/go-plugin) with the
[semrel-api SDK](https://github.com/SemRels/semrel-api)). It requires a semrel
core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)). It serves the
`FilesUpdaterPlugin` service; the release context (version, dry-run, ...)
arrives in the `ReleaseContext` of each call, and `args` from `.semrel.yaml`
arrive as its `config`.

The legacy env/stdout/exit-code protocol is no longer supported. Running the
binary directly prints a hint and exits with code `2`; `--version` prints the
plugin version.

## Versioning concept

`build.zig.zon` does not look like `Cargo.toml`, `package.json`, or
`pubspec.yaml`. It is written in
[ZON](https://ziglang.org/documentation/master/#Zig-Object-Notation) (Zig Object
Notation) — the whole file is a single anonymous struct literal, and there are
no `[section]` headers to scope a field to "the package" the way TOML does.
Designing a safe, semver-aware updater for it means understanding four fields
defined by the [official manifest
documentation](https://github.com/ziglang/zig/blob/master/doc/build.zig.zon.md):

| Field | Required | Mutability on release | Purpose |
| --- | --- | --- | --- |
| `.name` | Yes | **Never changes** | Enum-literal key other packages use in their `dependencies` table. |
| `.fingerprint` | Auto-generated | **Never changes** | A 64-bit value (32-bit id + 32-bit checksum) that, together with `.name`, forms the package's permanent identity. Zig uses it to detect that one package is an *update* of another — regenerating it is only correct when hostile-forking an abandoned project. |
| `.version` | Yes | **Updated on every release** | A [semver](https://semver.org) string, max 32 bytes. This is the field semrel manages. |
| `.minimum_zig_version` | Optional | Managed separately | Advisory semver floor for the Zig toolchain; not currently enforced by the compiler and out of scope for this plugin. |

The versioning concept therefore has three rules, enforced by
`internal/plugin/updater.go`:

1. **Only the top-level `.version` field is a release version.** Everything
   nested inside `.dependencies = .{ ... }` describes *other* packages this one
   depends on (each with its own `url`/`hash` or `path`), not this package. The
   updater tracks brace depth (`{` / `}`) while scanning the file line by line
   and only rewrites a `.version = "..."` match at depth 1, i.e. a direct child
   of the root struct. This keeps the plugin forward-compatible even if a future
   Zig release adds per-dependency version metadata.
2. **Identity fields are immutable during a release.** `.name` and
   `.fingerprint` are what let Zig's package manager recognize "this is a newer
   version of the same package" instead of "this is an unrelated package with a
   similar name." The updater never touches them — it only ever rewrites the
   quoted string after `.version =`.
3. **The `v` tag prefix is stripped, the semver value is not reformatted.**
   semrel resolves tags like `v1.4.0`; the plugin trims a leading `v` before
   writing, since `build.zig.zon` expects a bare [semver](https://semver.org)
   string (`"1.4.0"`), consistent with how Zig's own tooling
   (`zig build --fetch`, `zig init`) reads the field.

This mirrors the same pattern already used by sibling plugins in this monorepo
(`updater-cargo` for `Cargo.toml`, `updater-pubspec` for `pubspec.yaml`, etc.):
find the one authoritative version field for *this* package, leave every other
field — including nested dependency metadata — untouched, and fail loudly if no
version field is found rather than silently doing nothing.

### Example

Given:

```zon
.{
    .name = .my_lib,
    .version = "1.2.3",
    .fingerprint = 0xdeadbeefcafef00d,
    .minimum_zig_version = "0.13.0",
    .dependencies = .{
        .foo = .{
            .url = "https://example.com/foo-1.0.0.tar.gz",
            .hash = "1220abcdef...",
        },
    },
    .paths = .{
        "build.zig",
        "build.zig.zon",
        "src",
    },
}
```

Releasing version `v1.3.0` rewrites only the top-level
version:

```zon
.{
    .name = .my_lib,
    .version = "1.3.0",
    .fingerprint = 0xdeadbeefcafef00d,
    ...
```

`.name`, `.fingerprint`, and everything under `.dependencies` are byte-for-byte
identical.

## Testing

Unit tests cover `updateContent`'s brace-depth tracking directly. The gRPC
tests and an additional end-to-end suite (build-tag `e2e`) compile the real
`semrel-plugin-updater-zig` binary and start it over the gRPC plugin protocol,
the way semrel core does, against fixture `build.zig.zon` files — asserting the
on-disk file, the execution report, dry-run behavior, and error messages:

```bash
task test   # unit and gRPC tests
task e2e    # end-to-end: builds the binary, calls it over gRPC
```

## Installation

```sh
semrel plugin install @semrel/updater-zig
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/updater-zig/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/updater-zig:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/updater-zig:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/updater-zig/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Configuration

```yaml
plugins:
  - uses: "@semrel/updater-zig"
    phase: pre-tag
    args:
      file: "build.zig.zon"
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. You can
also set the environment variable shown in the table (for example in your CI
environment) instead of using `args`; `args` take precedence over the
environment variable.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `file` | `SEMREL_PLUGIN_FILE` | Optional | Path to the `build.zig.zon` manifest to update. | build.zig.zon |

## Release context used

The plugin reads these fields of the gRPC `ReleaseContext` (not process
environment variables):

| Field | Description |
| --- | --- |
| `version` / `next_version` | Release version to write; a leading `v` is stripped. |
| `dry_run` | In dry-run mode the plugin returns a unified diff in the report and does not modify the file. |

## Testing locally

Call the plugin through semrel instead of running the binary directly:

```sh
# dry run: prints the diff, leaves the file untouched
semrel plugin call ./semrel-plugin-updater-zig --phase pre-tag \
  --arg file=build.zig.zon --version 1.2.0 --dry-run

# real update
semrel plugin call ./semrel-plugin-updater-zig --phase pre-tag \
  --arg file=build.zig.zon --version 1.2.0
```

## Example behavior

The plugin rewrites the top-level package version in the selected manifest file
to the next release version, leaving `.name`, `.fingerprint`,
`.minimum_zig_version`, and `.dependencies` untouched. In dry-run mode it
reports the change without writing the file.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/updaters/updater-zig/
