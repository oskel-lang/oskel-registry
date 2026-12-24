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

`oskelp publish` writes to a directory, never to a Git URL: publishing has no
authentication model yet, so the tool refuses to push. The flow is a clone, a
publish and a commit:

```sh
git clone https://github.com/oskel-lang/oskel-registry
cd <your-package>
oskelp publish --registry ../oskel-registry
cd ../oskel-registry
git add . && git commit -m "osklog 0.1.0" && git push
```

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
oskelp yank <name> --version <v> [--undo] --registry <clone>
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