# Working in this repository

This is where GNUstep fixes live until they are upstream. Several projects
used to carry their own copies; they consume this one instead. If you are
about to add a `.patch` to another repository, add it here and have that
repository apply it from here.

## The shape of a fix

One directory per fix, under the upstream project it belongs to:

```
<upstream-project>/<fix>/0001-<fix>.patch   a complete commit: subject, body, diff
<upstream-project>/<fix>/<repro>.m         only when no test is possible
<upstream-project>/<fix>/NOTES.md          only when there is more to say
```

The patch is a mailbox-format commit, not a bare diff, because the unit of
upstreaming is a branch:

```sh
git checkout -b fix/<name> master
git am /path/to/gnustep-patches/<project>/<fix>/0001-*.patch
git push fork fix/<name>
```

Record the pull request in `STATUS.md`'s Carried table. When it merges,
delete the fix from here *and* from every repository the table lists as
carrying a copy, and move its row to "Gone upstream", in the same pass.
STATUS.md says what is, not what happened: no dated narrative of sends and
merges (the git log has that).

## The order of work

Reproduce first, in the container, with a program or a test that fails.
Until the fault is in front of you, a fix is a guess, and every one of these
patches that turned out to matter started from a reproduction that could be
run again afterwards. Then write the fix, then turn the reproduction into a
test in the project's own suite and keep them in one commit.

When the fix is ready it is pushed here, to `gnustep-patches`
(`github.com/ashalkhakov/gnustep-patches`), and the consuming projects pick
it up from here by pinned commit. Upstreaming happens from here too, one
branch per fix; nothing is sent from the project that found the bug.

Gershwin's projects (`gershwin-desktop/*`, Eau among them) merge only into
`dev`, never into `main`, which is their default branch. Write and check
their patches against `dev`, branch from `dev`, and open the pull request
with `--base dev`. A pull request against `main` also builds with an older
toolchain that fails for unrelated reasons, and gets closed. The other
projects take `master`.

## Writing one

**The reasoning goes in the commit message, not in comments.** Maintainers
read the message once and then want the diff to show the change; a patch
that adds several lines of narrative beside each changed line is a patch
that gets asked to shrink. Keep at most a single short line where the code
alone would baffle a reader. This is the opposite of the house style in our
own repositories, and the difference is the audience.

**Ship the test in the same commit.** Both libs-base and libs-gui have their
own suites — `Tests/base/<Class>/*.m` and `Tests/gui/<Class>/*.m`, run by
`gnustep-tests`, using `PASS(...)`, `PASS_EQUAL(...)`, `START_SET`/`END_SET`.
A patch that adds a failing-before test in the maintainer's own harness is a
much easier yes than one that points at a program in another repository.
Adding a file needs no build-file change; the harness discovers it.
libobjc2 is the exception: its tests are single files listed in
`Test/CMakeLists.txt` (a name ending in `_arc` is compiled with ARC), built
with `cmake .. -DTESTS=on` and run by `ctest`, and each runs in a plain, an
optimised and, for most, a legacy-ABI build. They use `Test.h`'s root class
and `assert`, not Foundation.

**Prove the test both ways.** A test that passes with and without the fix is
worse than no test. Revert the source file in a built checkout, rebuild,
run, and see it fail; restore, rebuild, run, and see it pass. Where that is
impossible — a use-after-free the allocator hides, a fault only valgrind
sees, a fixture only Interface Builder can produce — keep the reproduction
program instead and say in the commit message why there is no test.

**Check whether the bug is still there, not just whether the patch applies.**
A patch can apply cleanly to a project that has already fixed the bug
another way, because it is a different edit to the same area. That happened
here: `2db1f1802` fixed the tableau expression lifetime upstream while our
patch still applied on top. Reverse-apply is the quick check
(`patch -p1 -F0 -R --dry-run`, and `-F0` matters — with its default fuzz,
`patch` will cheerfully report that an already-applied fix still applies).

## The test environment

GNUstep is built and tested in docker, in a container of your own, started
from this repository's image: `Docker/Dockerfile` builds the whole stack,
unpatched, into `/w/build` from checkouts in `/w/src`. Do not borrow another
project's container: `ois-dev` is ODataKit's, and `cdci` is CI's; leave both
alone.

```sh
cd /Volumes/ExtraSSD/Projects/gnustep-patches
docker build -f Docker/Dockerfile -t gnustep-patches:latest .
docker run -d --name gp-dev gnustep-patches:latest sleep infinity
```

```
/w/build                 the prefix: the whole GNUstep stack, installed
/w/src/<project>         source trees at the commits the image was built from,
                         unpatched - where you apply, rebuild and test
/w/gnustep-patches       a copy of this repository, refreshed by you
```

The stack is built unpatched on purpose: a test must be seen failing
without its fix. Upstream master moves, so before writing a fix, bring the
project's tree to it (`git -C /w/src/<project> pull`) and rebuild that one
library; a patch is written against master.

Copy this repository in before using it, since the container's copy goes
stale the moment you edit a patch:

```sh
cd /Volumes/ExtraSSD/Projects/gnustep-patches \
  && COPYFILE_DISABLE=1 tar cf - --exclude .git . \
  | docker exec -i gp-dev bash -lc 'rm -rf /w/gnustep-patches \
      && mkdir -p /w/gnustep-patches && tar xf - -C /w/gnustep-patches'
```

Apply, build, install and test:

```sh
docker exec gp-dev bash -lc '/w/gnustep-patches/Scripts/apply-patches.sh libs-base /w/src/libs-base'
docker exec gp-dev bash -lc 'cd /w/src/libs-base && . /w/build/System/Library/Makefiles/GNUstep.sh \
    && make -j4 && make install'
docker exec gp-dev bash -lc 'cd /w/src/libs-base && . /w/build/System/Library/Makefiles/GNUstep.sh \
    && gnustep-tests Tests/base/NSPredicate'
```

Rebuilds are incremental, so reverting one source file and rebuilding costs a
compile and a link, not a stack. That is what makes proving a test both ways
cheap.

For libs-gui, wrap the run in `xvfb-run -a`. Tests that need a display use
the suite's own guard — `[NSApplication sharedApplication]` inside
`NS_DURING`, then `SKIP("No display available")` — so copy that shape from
`Tests/gui/NSMenu/performAction.m`.

## Traps, all of them met here

- `docker exec` without `-i` swallows stdin, so a heredoc or a pipe into it
  silently does nothing.
- A shell redirect runs even when the command before it fails:
  `docker exec gp-dev cat /tmp/x > patch` truncates `patch` when the container
  has no `/tmp/x`. Write to a temporary file, check it, then move it.
- `git am` needs a committer identity: export `GIT_COMMITTER_NAME` and
  `GIT_COMMITTER_EMAIL`, or every apply fails with "Committer identity
  unknown".
- `git checkout -B` fails on a dirty tree; `git reset --hard` and
  `git clean -fd` first, or you will apply a patch onto a previous one.
- `GNUstep.sh` reads `$ZSH_VERSION` unguarded, which is an error under
  `set -u`. Relax it around the source.
- In the test harness, `PASS(...)` is a macro, and the preprocessor splits
  on commas that square brackets do not protect. Any message send with two
  arguments inside `PASS` must be wrapped in its own parentheses.
- The image has valgrind, for the faults that have no test (a use-after-free
  the allocator hides).
- The container is disposable: what it holds beyond the image is your work in
  progress, so `docker commit gp-dev` before anything drastic, and when it is
  in doubt, remove it and start a fresh one from the image.
- On this machine plain HTTP from ports.ubuntu.com arrives altered ("Hash Sum
  mismatch", "File has unexpected size"), and no apt setting cures it; the
  image fetches its packages over HTTPS instead (see the Dockerfile for how it
  gets its first CA certificates).
- macOS `tar` writes an AppleDouble `._name` beside every file it carries
  metadata for, so a tree piped into the container arrives with a twin of
  each file — and the twins keep the extension, which means anything that
  works by one picks them up. A test that reads every `*.rdl` in a directory
  read 171 bytes of resource fork as a report and failed on the far side of
  the copy, in code that was innocent; the same suite passed from a git
  checkout, where no such file exists. Copy with `COPYFILE_DISABLE=1 tar`
  (or `--no-xattrs`), and when something fails only in the container, check
  `find . -name "._*"` before suspecting the platform.
