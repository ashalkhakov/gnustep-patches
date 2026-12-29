# gnustep-patches

Fixes to GNUstep and its neighbours, written while building applications on
top of them, held here until they are upstream.

Everything in this repository exists because several projects were each
carrying their own copy of the same thing: the same patches (three of them
byte-for-byte in two repositories, one in two revisions that had already
drifted apart), and the same few hundred lines of "build the GNUstep stack
from source" shell. One copy, consumed by all of them, is the point.

## Layout

```
<upstream-project>/<fix>/0001-<fix>.patch   a complete commit: subject, body, diff
<upstream-project>/<fix>/<repro>.m          a program that fails without it, where one exists
<upstream-project>/<fix>/NOTES.md           longer context, where there is any
STATUS.md                                   the fixes carried, their state, and those gone upstream
Scripts/apply-patches.sh                    apply one project's patches to a checkout
Scripts/build-gnustep.sh                    build the patched stack into a prefix
Scripts/packages-ubuntu.txt                 what building on it needs, on Ubuntu 22.04
```

The upstream projects are `libobjc2`, `libs-base`, `libs-gui`, `libs-opal`,
`libs-corebase` and `gershwin-eau-theme`.

Each patch is a mailbox-format commit rather than a bare diff, because the
unit of upstreaming is a branch, not a file. The subject and the rationale
are written for a maintainer who has never heard of the application the bug
was found in.

## Sending one upstream

Fork the project once, then per fix:

```sh
git checkout -b fix/predicate-equality-options master
git am /path/to/gnustep-patches/libs-base/predicate-equality-options/0001-*.patch
git push fork fix/predicate-equality-options
```

The commit message is already written. Attach the reproduction program to
the pull request, or better, port it to the project's own test suite first -
`libs-base` runs `Tests/base/<Class>/*.m` under `gnustep-tests`, and a pull
request that adds a failing-before test there is a much easier yes.

Record the pull request in [STATUS.md](STATUS.md). When it is merged, delete
the fix from this repository *and* from every repository the status table
lists as carrying a copy, and move its row to "Gone upstream", in the same
pass.

## The stack, published

The stack every application builds on is built here, once, and published as
an archive: a `v*` tag (the date, `v2026.10.13`; `v2026.10.13.1` for a second
the same day) attaches

```
gnustep-patches-<version>-ubuntu22.04-x86_64.tar.xz
gnustep-patches-<version>-ubuntu22.04-aarch64.tar.xz
```

to its release: `opt/gnustep`, unpacked at `/`. Ubuntu 22.04, the oldest LTS
in support, so that what is built on it runs on anything newer; every
component any application uses (libobjc2, libdispatch, tools-make, libs-base,
libs-gui, libs-back, libs-corebase, libs-opal, the Eau theme, tools-xctest
(Daniel Boyd's fork, at a release, for its `-host`), libs-xcode's
XCode.framework and buildtool, FreeCoreData's Core Data framework and its
model compiler, momc, at a release, and GSUpdater, the stack's own, in `Components/GSUpdater`), with the
patches applied. Core Data is the stack's, as it is the system's on a Mac, so
that an application and the plug-ins it loads (UDCode and its extensions)
link one copy of it. `/opt/gnustep/share/gnustep-patches` says what it
is: `VERSION`, `MANIFEST` (the commit of every component), the packages
building on it needs (`Scripts/packages-ubuntu.txt`) and `build-gnustep.sh`
(`--verify-only` checks it). An application names the version it builds on
in its `.github/pins.env` (`GNUSTEP_PATCHES_VERSION`), and
gnustep-release-actions unpacks it, so a fix here reaches every application
as one new version.

`.github/workflows/stack.yml` builds and checks it on every push, for both
architectures, and attaches it for a tag. (`Docker/Dockerfile` is an image for
trying a patch: unpatched, with its sources.)

## Building the stack

`Scripts/build-gnustep.sh` builds a patched GNUstep from source into a
prefix. It replaces the near-identical `dependencies.sh` that four projects
were each carrying, where the differences that mattered were drowning in
differences that did not.

```sh
PREFIX=$PWD/build Scripts/build-gnustep.sh
COMPONENTS="libobjc2 libdispatch tools-make libs-base" \
    PREFIX=$PWD/build Scripts/build-gnustep.sh         # Foundation only
PREFIX=$PWD/build Scripts/build-gnustep.sh --verify-only
```

What a consumer chooses: `COMPONENTS` (the default is the full desktop
stack; a Foundation-only project builds four things and skips the rest),
`PATCHES` (`all`, `none`, or named topics), `PREFIX` and `SOURCES`, and a
`<COMPONENT>_REF` to pin one project to a commit.

What it decides for everyone, because the answer never actually differed:
libdispatch is built before gnustep-base with its private headers, so that
base's configure finds the main-queue hooks - build it afterwards and a
main-queue context's `-performBlock:` silently never runs; `--with-config-file`
is asked of gnustep-make rather than guessed; the backend gets its version
fallback symlinks; on Linux a second backend, `libgnustep-headless`, is
installed beside it, which draws with cairo and needs no display (a server
that makes PDFs sets the default `GSBackend` to it); Opal builds `Source` only and gets its headers directory
created first; corebase gets the `-L` its Objective-C probe needs; the Eau
theme asks for `-lBlocksRuntime` only if there is one; on Windows the
prefix carries the ICU DLLs it was built with, and ICU's licence, in its
`bin`, so that it runs whichever ICU MSYS2 has moved on to.

Every build ends in a `verify` pass - the dispatch hooks, ICU linkage (and on Windows the ICU
DLLs in the prefix), the backend bundles - and `--verify-only` runs it against a prefix that came from
a cache, because a restored prefix can be wrong in exactly the same ways as
a fresh one.

In CI, use the recipe hash as the cache key so that editing a patch or
changing the component list invalidates the cache, which is the thing four
hand-maintained `hashFiles(...)` expressions kept getting wrong:

```yaml
- id: recipe
  run: echo "hash=$(gnustep-patches/Scripts/build-gnustep.sh --print-recipe-hash)" >> "$GITHUB_OUTPUT"
- uses: actions/cache/restore@v4
  with:
    path: ${{ env.PREFIX }}
    key: gnustep-${{ runner.os }}-${{ steps.recipe.outputs.hash }}
```

## Using the patches

To patch a checkout you already have:

```sh
Scripts/apply-patches.sh libs-base /path/to/libs-base
```

Patches apply with no fuzz, so a hunk that no longer matches is an error
rather than a guess. A patch that turns out to be already present is skipped
with a note - which is what a merged fix looks like in the window between
the merge and the deletion pass, and it must not break anyone's build.

## Checking a patch against today's upstream

```sh
git -C /path/to/libs-base checkout master && git pull
patch -p1 -F0 --dry-run -d /path/to/libs-base < libs-base/<fix>/0001-*.patch   # still needed
patch -p1 -F0 -R --dry-run -d /path/to/libs-base < libs-base/<fix>/0001-*.patch # already upstream
```

If the reverse dry-run succeeds, the fix has landed: delete it. If neither
succeeds, the patch has gone stale and needs rebasing before anyone sends
it. Do not use `patch` without `-F0` for this: with its default fuzz it
will cheerfully report that an already-applied fix still applies.
