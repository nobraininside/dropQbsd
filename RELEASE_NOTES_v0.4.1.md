# dropQbsd v0.4.1 -- Release Notes

**Release date:** 2026-12-11

## Overview

v0.4.1 hardens the drop zone. It is a single change of model, and
everything else follows from it.

The drop zone root and the two export directories move from `2770` to
**`3770`**: SGID stays, and the **sticky bit** is added. `unlink` in a
sticky directory is restricted to the entry's owner, so a compromised
domain can still add a file to the exchange area, but it can no longer
remove or replace another domain's transit copy. That was the one part of
the risk model that rested on nothing but the assumption that the members
of `drop` are the same operator.

Four consequences had to be handled in the same release, because each one
turns the sticky bit from a protection into an outage:

1. `enforce_drop` polices the mode itself, every cycle.
2. The export publish step survives the new `EPERM` on `rename`.
3. `qcp`/`qmv` no longer stage under a predictable name.
4. `qimport` and `qattach` bind the imported bytes to a digest.

No new file, no new dependency, no change to the C gate. `run_app` is
byte-identical to 0.4.0.

## Highlights

### Drop zone: SGID + sticky

- `/home/drop`, `usermail_export` and `userweb_export` are `3770
  root:drop`. A correct directory reads `drwxrws--T`; the capital `T` is
  the sticky bit set where others have no execute.
- **`enforce_drop` verifies the root mode every cycle** and restores it,
  counting the fix like any other. Before this release the mode of
  `/home/drop` itself was set once by the installer and never checked
  again, so a manual `chmod` silently undid the protection.
- The export directories are set to `3770` by the same script, in the same
  block that previously forced `2770`. Rotation still runs first, so a
  permission fix never resets an mtime and prevents an archive from
  ageing out.
- What this closes: cross-domain deletion and cross-domain replacement of
  a file in transit.
- What it does **not** close: a domain can still replace a file it placed
  itself, and can still fill the zone. Both are the subject of the
  stricter model on the roadmap.

### `enforce_drop`

- **`*.tmp` is excluded from the `chown` as well as from the `chmod`.**
  In 0.4.0 the publish-in-progress file kept its owner while its mode was
  protected; under the sticky bit that asymmetry broke the atomic publish:
  `enforce_drop` would hand a long-running `.tmp` to `root`, and the
  exporter's final `rename` would then fail with `EPERM`, because a
  domain cannot remove an entry it does not own.
- **The `.staging.*` skip now applies to directories only.** A *file* with
  that name is not staging and is policed like any other file; the old
  unconditional skip was a way to park an unpoliced file in the drop zone.
- Abandoned `.staging.*` directories are still collected by age (60 min).

### Exporters

- **Archive names carry the PID**: `mail_YYYYmmdd_HHMMSS_<pid>.tar.gz`,
  the same for `www_`. Two exports in the same second can no longer
  collide.
- **The publish `rename` is guarded.** A failure now prints that the name
  is held by another account, that this is the sticky export directory,
  and that `enforce_drop` reclaims foreign entries; the `.tmp` is removed
  if it is still ours. In 0.4.0 the same failure was indistinguishable
  from a genuine I/O error.
- Retention is unchanged and still lives in `enforce_drop`, not in the
  exporters.

### Importers

- **A name stamped in the future is refused.** The producer chooses the
  archive name and the "latest" selection is lexical, so a
  `mail_99991231_999999.tar.gz` won from now on, was imported, and -- for
  mail, which keeps one archive -- evicted the genuine one. The importer
  now parses the date field and exits 1 if it is ahead of today. Same
  check in `import_www_from_drop`.
- **The `mkdir` failure path no longer calls an undefined `log`.**
  `import_mail_from_drop` reported a real filesystem problem as
  `log: not found` and an opaque exit status; it now prints the message
  it meant to print.

### `qcp`, `qmv` -- staging

- **The staging directory is created with `mktemp -d`.** It used to be
  `.staging.$$.$(date +%s)`: a name predictable from `ps` and the clock,
  inside a directory that every domain can write to. A local domain could
  pre-create it, and `qcp` would die on `mkdir`; with mode `777`, the
  victim's file would be copied into the attacker's directory. Under the
  sticky bit the squat also became permanent for the victim, who can no
  longer remove another domain's directory. `mktemp -d` creates it with
  `O_EXCL` and mode `700`, so there is nothing to predict and nothing to
  pre-create.
- Directory entries published by `qcp`/`qmv` are still no-clobber: `ln`
  for a file, a re-check plus `mv` for a directory. A squatted name now
  also fails at the kernel (`EPERM`) rather than at the advisory check.

### `qimport`, `qattach` -- the digest

- **`qimport` accepts an optional third argument**: the expected SHA256 of
  what is about to be imported. If it is given, the digest is recomputed
  before the copy and a mismatch exits 1 without writing anything. Two
  arguments behave exactly as before -- aliases, `nnnqimport` and the
  `qprompt` path are untouched.
- **`qattach` computes the digest when the file is staged and re-verifies
  it immediately before `qimport`.** The old code re-checked symlinks and
  called it done, while its own comment said the source user can replace
  the staged entry during phase 2. Links were never the whole problem:
  the source *owns* the entry it placed, so the sticky bit does not stop
  it from deleting and re-publishing different bytes. The menu can stay
  open for minutes -- that is the window the digest closes.

### Installer and checklist

- `lib/dirs` sets `3770` on the drop zone and the export directories.
  `userdoc/Sync` is untouched: it is a private domain directory, not a
  bridge, and group-write for `drop` there would be a cross-domain write
  path.
- `lib/checklist` asserts `3770` with `%Mp%Lp`. `%Lp` is not usable for
  this check -- it reports the permission bits without setgid and sticky,
  so a correct directory reads `770`.
- `update.sh`, `install.sh` and `templates/` had nothing to change to land `3770`.

### Documentation

- `README.md`: the drop-zone bullets, the risk model and the roadmap
  describe `3770`; a new mitigation -- *a squatted name fails loudly* --
  and the honest limit that self-replacement is not closed by the sticky
  bit.
- `INSTALL_MANUAL.md`: section 2 and the directory reference show `3770`;
  the explanation of what SGID does, and what it does not do for `mv`, is
  preserved.

## Behaviour changes to expect

- **`qcp`/`qmv` can now fail where they used to succeed**: if the target
  name exists in the drop zone and is owned by another domain, the
  publish is refused with a non-zero exit. That was already true
  advisory-side in 0.4.0; it is now also enforced by the kernel.
- **An export can report a publish conflict instead of a generic error.**
  If a name is squatted in an export directory, the message says so and
  asks for a retry after the next enforcement cycle.
- **A future-stamped archive is no longer imported.** If one is found, the
  importer exits 1 and names it; delete it by hand or let rotation take
  it.

## Upgrade notes -- from v0.4.0

```sh
cd installer
./update.sh --dry-run
./update.sh
Sign
Verify
```

- The updater applies `3770` through `lib/dirs`. If you prefer to confirm
  before running it, the manual equivalent is:

```sh
# as root
chmod 3770 /home/drop /home/drop/usermail_export /home/drop/userweb_export
ls -ld /home/drop /home/drop/*_export      # drwxrws--T, root:drop
stat -f '%Mp%Lp %N' /home/drop             # 3770
```

- **`Sign` is not optional.** `enforce_drop`, `qcp`, `qmv`, `qimport`,
  `qattach` and the four export/import scripts are all monitored;
  until the manifest is re-signed, `verify_integrity` reports a violation
  every five minutes.
- `VERSION` becomes `0.4.1`.
- Nothing else in `local.conf`, `attach.conf` or `conductor.conf` needs to
  change.

### If an export fails right after the update

Read the message before the permission. A publish conflict is *not* a
broken firewall or a full disk: the name it prints is held by an entry
owned by another account, and the next `enforce_drop` cycle removes an
abandoned one.

## Known limitations

Unchanged from v0.4.0, with one addition:

- **The drop zone still trusts the operator's own compartments.** The
  sticky bit limits what a compromised domain can do to *another*
  domain's transit copy. It does not make the drop zone a boundary
  between honest and hostile users of the same machine.
- **The path is the producer's choice.** The importer refuses
  future-stamped names, but a name stamped today is still accepted. The
  structural fix is a name and a manifest chosen by root at promotion
  time -- the `ready/` model on the roadmap, not a 0.4.x change.
- All v0.4.0 limitations stand: X11 input isolation, shared kernel,
  NetBSD, global `qfile` F1-F5, no packages installed by the installer,
  no deletion by the updater, `dzen2` exit noise, `qinspect`'s TRANSIT
  verdict being a snapshot.

## Testing

The five drop-zone tests were run on the reference platform, each with
its expected output:

1. **A long export survives enforcement.** Create a `*.tmp` in an export
   directory owned by the domain, run `enforce_drop`, confirm the owner is
   unchanged and that the subsequent `rename` succeeds.
2. **Squat.** One domain places `r.pdf`; another domain's `qcp` of the
   same name exits non-zero, leaves the bytes untouched, and its `rm`
   fails with *Permission denied*. The entry ages out as `abandoned`.
3. **Future-stamped archive.** `mail_99991231_999999.tar.gz` is refused
   with exit 1, and the genuine archive is neither imported nor evicted.
4. **Digest mismatch.** `qimport` with a wrong third argument writes
   nothing and exits 1; with the right one it imports.
5. **Sticky is policed.** `chmod 2770 /home/drop`, one enforcement cycle,
   `3770` back, `perms_fixed=1` in the log.

Tested on OpenBSD 8.0 (laptop and desktop) and FreeBSD 15 desktop.
ShellCheck 0.11.0 (`-s ksh`, `-s sh` for the installer) re-run on every
touched script.


---

## Revision 2026-12-12

Installer and updater only. No change to the drop zone, the gate, the
firewall or the directory layout: what follows changes what the updater
*says* about the files it does not write.

Through 0.4.1 a per-home dotfile that already existed was left alone --
correctly -- and then appeared nowhere in the report: the only trace was
a line of scrollback at step 7, and the run ended with
`[OK] per-home dotfiles ensured` regardless. The mechanism that protects
the operator's configuration also hid it.

### Fixes

- **Stale per-home files are reported.** An existing dotfile is still
  never overwritten, but the update report names it, names the shipped
  copy to compare it with, and counts how many were left behind in its
  first lines.
- **Xfe seeds are compared by key.** The shipped `xferc`/`xfwrc` is a
  partial template and Xfe rewrites the live file in full on exit, so the
  byte comparison reported every seed on every update -- and offered a
  `cp` that would have replaced a complete file with a fragment. A
  **missing** key is reported and recorded; a key whose **value** differs
  is taken as yours and logged as information, never as a warning.
- **The update report always prints.** A failed verification no longer
  suppresses it: `VERSION` stays at the installed value, the report is
  printed, and the updater exits 1. The checklist used to exit before
  both, so the version never advanced and the migrations re-ran on the
  next attempt.
- **The report has six sections,** not three: files overwritten,
  per-home files refreshed, per-home files not refreshed, files obsolete,
  files left alone, preserved.
- **A copy is never suggested for a file that must be merged.** Each
  entry says which case it is: the whole file is yours and can be
  replaced, or copying would drop what the shipped copy does not carry --
  your keys (Xfe) or your `wm` line (the stubs).
- **Tree sync is idempotent.** `mc` skins, `nnn` plugins and the Xfe
  scripts are reported as refreshed only when a shipped file actually
  differs. Extra files in the destination no longer cause a "refreshed"
  line on every run; they are still never deleted.
- **One call to `install_conductor_xbindkeys`,** not two. The duplicate
  doubled the `~/.xbindkeysrc` entry in the report and the warning about
  a missing `xbindkeys`.

### Internal

- `lib/common`: `home_record`, `home_install_file`, `install_xfe_seed`,
  `seed_keys_missing`, `home_sync_tree`, `home_files_summary`. One
  declared policy per file instead of an implicit decision at each call
  site.
- `seed_keys_missing` is the only key-level comparator; it ignores
  comments and blank lines and respects `[section]` boundaries.
- `home_files_summary` is called by the two entry points, not by
  `install_user_dotfiles`: the installer runs that function (step 4)
  before `install_examples` (step 5), the updater in the opposite order.
  A summary printed by either function would be green before the other
  had run.
- `seed_or_report` and `DIVERGED_FILES` removed: no callers left.

### Documentation

- `README.md`, `INSTALL.md`: the update report is described as six
  sections, per-home files as reported rather than silently kept, and the
  backup path for overwritten dotfiles is corrected -- they go to the
  run's backup directory under a flat name, not to a `.bak` beside the
  file. The `.bak.<timestamp>` names are `.profile`/`.xsession` moved
  aside before the stub was installed.
- `DESIGN_v0.5.0.md`: the plan for the next two roadmap items, with the
  threat table separating what each closes from what it only moves.

### Upgrading

No manual step. `VERSION` stays `0.4.1`: this is a revision, not a new
release. Expect the first report to list the Xfe seeds only if a key the
template ships is genuinely absent from your file -- a value you changed
is no longer a warning.

---

## Revision 2026-12-14

Corrections to what v0.4.1 shipped, folded into this file rather than a
new release.

### Fixes

- **Desktop integration copied nothing on a fresh install.**
  `home_sync_tree` compared source and destination with `diff -rq` and
  filtered `^Only in` to ignore extra files in the destination. The line
  does not name its direction: files missing from the destination were
  discarded too. On a new installation every shipped file is "Only in"
  the source, the comparison came back empty, and the function reported
  `unchanged` -- so the mc skins, the nnn plugins and the Xfe scripts
  were never installed, while step 5 printed `per-home files ensured`
  and the end-of-run report counted nothing left behind. The comparison
  now covers the shipped files one by one with `cmp -s`; an extra file
  in the destination still does not count as a difference, and a refresh
  is reported only when a shipped file actually differs.
- **`qattach` passed the digest as the destination path.** The call
  passed `"$STAGED" "$STAGED_SUM"`, so `qimport` read the SHA256 as its
  destination directory, failed on a path that does not exist, and
  `qattach` exited before the confirmation popup -- with no message on
  screen, because `qimport`'s error went to the subshell's stderr. The
  call now passes `"$STAGED" "$DL" "$STAGED_SUM"`, the destination
  explicitly, and the sub-shell's stderr is appended to
  `/var/log/dropQbsd/qattach.log`, so a failure of this class is visible
  in the place one looks for it.
- **`indicator_de`: a domain is announced only after the same owner is
  seen on two consecutive polls.** Opening a terminal no longer produces
  two popups -- one for the new domain and one for the domain it replaced
  -- when focus returns to the previous window for the fraction of a
  second it takes the new one to map. Restart the indicator for the change
  to take effect; the script is in the filelist, so re-sign with `Sign`.

### Testing

- The sync regression is reproduced on any installation, new or existing,
  by removing **one** shipped file -- a single nnn plugin is enough --
  and re-running the installer: it must come back. A second run must
  report `unchanged` for all three trees and write nothing.
- `Qattach` end to end: the third popup appears and the file lands in the
  destination's `~/Downloads`; `tail -5 /var/log/dropQbsd/qattach.log`
  shows the import, not `error: qimport failed`.
