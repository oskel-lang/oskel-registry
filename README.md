# oskel-registry

The public package registry for [Oskel](https://github.com/oskel-lang/Oskel).

There is no server. `oskelp` reads a registry as a plain directory tree, so a
Git repository **is** the registry: this repository's `main` branch is the
published set. A client clones it once into `.oskel/registry/<sha256>` and reads
that checkout exactly as it would read a local directory.

## Using it

```sh
export OSKEL_REGISTRY=https://github.com/oskel-lang/oskel-registry
oskelp add osklog
oskelp build
```

`oskelp add` resolves the newest release that satisfies the requirement, writes
`oskel.lock`, and materialises the package under `.oskel/deps/<name>/`. A normal
build reuses that checkout; `add`, `update`, `outdated`, `search` and `info`
refresh it first, so a published release is picked up without clearing a cache.

Pin the registry in the shell profile, or per project in CI. Without
`OSKEL_REGISTRY` a registry dependency fails with
`dependency '<name>' is a registry dependency; set OSKEL_REGISTRY to the
registry directory`.

## Layout

```text
<registry>/
  <name>/
    <version>/
      oskel.toml          the published manifest
      src/                the package sources
      .yanked             optional marker; hides the version from new selections
```

`<name>` is an Oskel identifier (`[A-Za-z_][A-Za-z0-9_]*`). `<version>` is a
semantic version, and the directory name is the version: there is no separate
index file, and nothing else describes a package. A version directory that is
missing, or whose manifest declares a different name or version, is an error at
resolution time, never a silent skip.

The published copy is the manifest plus `src/` (plus any annotation-processor
file the manifest names). `tests/`, `benches/`, `samples/`, `target/` and
`.oskel/` do not travel.

## Publishing

`oskelp publish` writes to a directory, never to a Git URL. Pushing is the
publisher's job because **the credentials are Git's**: `--commit` records the
write in your clone and `--push` sends it, so publishing is one command and
`oskelp` never asks for a token.

```sh
git clone https://github.com/oskel-lang/oskel-registry
cd <your-package>
oskelp publish --registry ../oskel-registry --push
```

`--commit` records exactly the version directory it wrote, so another change in
your clone stays uncommitted instead of riding along; the subject is
`publish <name> <version>` (`--message` names another). `--push` implies
`--commit` and pushes the clone's current branch to its upstream. Without the
flags the copy is written and left uncommitted, for a publisher who wants to
review it first.

`publish` runs the package's annotation processors first, so the published
`src/` carries the generated modules a consumer imports.

It refuses:

- an existing version (a release is immutable; publish a new one),
- a `path` dependency (the consumer would resolve that path inside the
  registry copy; publish the dependency and depend on its version),
- a package that depends on itself,
- an entry outside `src/`, or a missing `src/<name>/`.

A `git` dependency travels in the published manifest, so the consumer resolves
the same repository and commit and needs `git` and network access.

## Yanking

```sh
oskelp yank <name> --version <v> [--undo] --registry <clone> [--push]
```

`yank` writes the `.yanked` marker. New selections (`add`, `update`,
`outdated`) skip a yanked version, while a lockfile that already pins it keeps
building: withdrawing a release does not break an existing project.
`update --precise <yanked>` fails instead of choosing another version. The files
are never deleted, and both directions are idempotent.

## Resolution rules

A requirement is an exact version, `^`, `~`, `>=`, `>`, `<=`, `<`, `=`, `*`/`x`
wildcards, or a comma- or space-separated conjunction (`>=1.0.0 <2.0.0`). A
prerelease is selected only by an exact requirement for it, never by a range.

The namespace is **flat** and the resolver does **not** backtrack: one version
per package name. If two requirements cannot be satisfied at once, resolution
fails and names the version it already selected and the requirement that
rejects it. Publish a compatible release, or relax the requirements.

## Scaling

The cost of `oskelp add` used to grow with the number of packages published,
because the whole tree was cloned. `oskelp` now clones a registry **shallow,
blob-filtered and sparse** and reads its index from the Git tree itself, so
publishing more packages does not make a clone more expensive to *use*.

Measured on a registry of 300 packages x 3 versions (54.9 MB of source, one
commit):

| step | cost |
| --- | --- |
| clone as a reader | 371 KiB packed, 842 KB of working tree (the 900 manifests), 2 s |
| the same clone before the change | 424 KiB packed, 54.9 MB of working tree |
| objects downloaded | 3902 of 4802 — every tree and manifest, no source blob |
| `search` (list 300 packages) | milliseconds, no package content fetched |
| `add` one package | one version's sources, nothing else |
| refresh after a publish | incremental; the clone is reused, not rebuilt |

Two things are worth stating precisely, because they decide what to fix:

- The recurring cost is **not** the refresh: `git fetch` transfers only the new
  objects. The cost was the first clone and the working tree, which is why a CI
  job that resolves ten dependencies paid for all three hundred.
- The tree **is** the index. `git ls-tree` lists every package and version from
  tree objects alone — 301 packages in 3 ms with no file materialised and no
  blob downloaded. An `index.json` beside it would be derived state that a
  publisher has to regenerate, and a package published without regenerating it
  would be invisible. A tree cannot disagree with the content it describes.

**Readers are sparse, publishers are full.** A sparse clone carries the
manifests and the yank markers, not the package sources, so `oskelp publish` and
`oskelp yank` refuse it by name. Publishing is a normal `git clone` of this
repository plus `oskelp publish --registry <clone>`:

```sh
git clone https://github.com/oskel-lang/oskel-registry registry
oskelp publish --registry registry
git -C registry add -A && git -C registry commit -m "publish <name> <version>"
git -C registry push
```

A local `file://` registry honours the blob filter only when
`uploadpack.allowFilter` is set; without it Git answers a full clone, which is
slower but correct.

## Status

This registry is maintained by the Oskel project and is early. Known
limitations, all of them in the tool rather than here:

- **No descriptions.** `oskelp search` matches package *names*; there is no
  index, no keyword field and no summary. `oskelp info <name>` lists versions.
- **No signatures.** A release is authenticated by its Git history, not
  cryptographically.
- **No authentication.** `publish` and `yank` write a local clone, so pushing
  is your Git credentials' job.

Publishing is currently maintainer-driven: open an issue on the
[engine repository](https://github.com/oskel-lang/Oskel) to propose a package.

## License

Apache-2.0. Each published package carries its own license in its manifest
directory.