# dropQbsd -- design for v0.5.0

**Target, not commitment.** Two roadmap items, written down before any
code, so that what will be built and what will not can be argued about
separately. Any statement here that contradicts the code loses.

1. The stricter drop zone model.
2. X11 input isolation (`qsurf`).

## Principles

- **Domain = network identity.** One account per network posture. Never
  two names for one identity, never two identities for one account.
- **The viewer is not a domain.** No network, no home, no data: it is a
  conductor action, declared in `conductor.conf`, executed through the
  gate.
- **One path for files**, local and remote alike: `export_*` → atomic
  archive → `import_*`. The drop zone is a local bridge, never a network
  filesystem.
- **Trusted → exposed is manual. Exposed → trusted is automatic but
  inspected.**
- **Complexity is the enemy of security.** No new daemon, no new channel,
  no exception justified by "only for the remote case".

## 1. The stricter drop zone model

0.4.1 left the drop zone at `3770`: SGID for group inheritance, sticky so
that `unlink` is restricted to the entry's owner. That closed cross-domain
removal and replacement. Two things it does not close, and both are the
reason this section exists:

- **Self-replacement.** The domain that placed a file owns it, so it can
  delete it and publish different bytes under the same name. The sticky
  bit never applied: the attacker is the owner.
- **Filling the zone.** Any domain can create as many entries as it likes
  and hold them for the full 30 minutes before `enforce_drop` reclaims
  them. Disk, inodes and operator attention are all reachable.

There is a third, less obvious one: **the producer names what the consumer
reads.** The import path picks "latest" lexically, over names the producer
chose. 0.4.1 refuses future-stamped names; it cannot refuse a name stamped
today. A name is an authority, and today it sits on the wrong side.

The model below moves that authority to root. It does not add a daemon, a
socket, or a second file path: it makes the existing path's publication
step explicit.

### Layout

```
/home/drop/
  _quarantine/      750  root:wheel     operator-only, unchanged
  in/               0710 root:drop      traverse, no listing
  in/<role>/        700  <role>:<role>  one inbox per role
  ready/            2750 root:drop      root writes, domains read
  ready/.tickets/   750  root:drop      one ticket per entry
  mail_export/      750  root:drop      written by root, not the domain
  www_export/       750  root:drop      written by root, not the domain
```

`in/` is the one place where traverse without read is deliberate: a domain
must reach its own inbox and must not enumerate the others.

The root of the drop zone stays `2750 root:drop`: traversable, not
writable. **No domain writes a directory entry at the top level, ever.**
The only thing a domain can create is inside its own inbox, which no other
domain can list, read or enter. With group write gone the sticky bit up
here has nothing left to protect, and it is no longer the mechanism. It is
removed: `2750` needs no help from it, and a bit that protects nothing
invites the belief that it protects something.

`in/<role>` is keyed by **role resolved from the GECOS marker**, not by
account name -- the same rule the conductor already follows. A new domain
in `schema` gets an inbox without touching code.

### Promotion

`qcp` and `qmv` keep their semantics and change their destination: the
file lands in `in/<role>/`, not in the exchange area. The `.staging.*`
directory disappears from the shared root -- staging is now private by
construction instead of private by convention, and an interrupted copy
leaves garbage in the sender's own inbox, where it harms nobody.

Publication is a single root-run step, `qpromote` takes a role and a
basename, nothing else. It refuses any invoker that is not root
before it reads anything: in `sbin/` at `0755` anyone can execute it,
and a half-written promotion is worse than a refused one. The path is
built by the script from the two, so no domain-controlled string ever
becomes a path component: `../`, an absolute name, or a leading `-` is
refused before the first `stat`.

1. **Validate shape.** Regular file only (`-f`, not `-L`), link count
   exactly 1, basename only, no leading `-`, no control characters, size
   and count within the caps in `local.conf` `[drop]`. Refuse, do not 
   truncate.
2. **Copy, do not rename.** The destination inode is created by root. This
   is the step that ends self-replacement: the published file was never
   owned by a domain.
3. **Hash the destination**, not the source, so the ticket describes what
   was published rather than what was offered.
4. **Write the ticket** under a temporary name inside `ready/.tickets/`
   and rename it into place; then `chmod 0440`, `chown root:drop`, and
   only then unlink the inbox entry. The rename is the publication; a
   crash leaves either both or neither.
5. **Name it from root's clock**: `ready/<role>_<YYYYmmdd_HHMMSS>_<hex6>.dat`.
   The original filename lives inside the ticket. The consumer restores it
   on import, in its own `~/Downloads`, where it is the consumer's name
   again.

One implementation, two entry points:

- **`enforce_drop`** calls `qpromote --sweep` every minute: bounded work
  per cycle (a fixed budget, fair across roles), and it prunes orphaned
  tickets -- a ticket whose entry is gone. An entry with no ticket is never
  pruned: it is quarantined, which keeps the bytes and makes the event
  visible.
- **`qpromote <role> <basename>`** is the blocking path, a conductor
  action in `conductor.conf`: `qattach` needs the file published *now*,
  not within 60 seconds. Same code, separate log.

### Withdrawal`qpromote --withdraw <entry>` removes the ticket first,
then the entry.`qattach` uses it on cancel, where 0.4.1 removed only
the staged copy.The order is the safety property: a crash leaves an
entry with no ticket, which `enforce_drop` quarantines. The reverse
would leave aticket promising a file that does not exist.

The top level becomes **quarantine-only**: an entry found there is a policy
violation, not a work item, and `enforce_drop` quarantines it in the same cycle,
with the ticket it already writes for a wrong GID. No grace period: a grace
would hand a domain back the choice of name and moment of publication, which
is the authority this section moves to root. The 30-minute lifecycle table
in the README survives only for entries a 0.4.x installation left behind
during the upgrade. Because the top level is no longer where a file waits,
`qcp` and `qmv`say where it went: one `info` line naming `in/<role>/` and
the fact that promotion follows within a minute. An operator who does not
find the file in `/home/drop` must not conclude that dropQbsd lost it.

### Destination
`qcp` and `qmv` publish with `destination = any`: they are a bridge, not
an addressed delivery, and giving them an addressee would break the one-item
interface and the `nnn` plugins. `qattach` is the exception and moves its
promotion **after** the destination menu, so its ticket can name the role.
`qimport` refuses a ticket naming a role other than the caller's; `any` is
importable by any member of `drop` -- which is what 0.4.x did silently,
and what the ticket now records. This is a rule about `qimport`, not a
control on the file: `ready/` is group-readable, so a domain that copies
an entry directly still gets the bytes. The ticket makes the intended
path exact, not exclusive.

### Exports

The exporters stop writing into the export directories. The domain
archives into its own inbox; root publishes the archive into
`mail_export/` or `www_export/` (`750 root:drop`, root-owned entries,
root-chosen names) and writes the ticket. `enforce_drop` keeps retention,
as it already does.

Consequence for the importers: **selection is by the manifest, not by a
lexical sort**, and **by the ticket's destination role**. "Latest" becomes
a fact about root's timestamps instead of a fact about a string the producer
wrote. The same change retires the same-minute re-export edge of 0.4.x: two
archives cannot share a name because neither name was the producer's.
An archive's ticket names the role that imports it -- `userdoc` for
mailand www -- resolved from the marker, never `any`. Without that the role
check protects nothing in the one flow where an archive, not a singlefile,
is the payload.

### Caps, not quotas

`local.conf` gains a `[drop]` section: `max_file_mb`,`max_inbox_files`,
`promote_per_cycle`. They are site values, not portable policy -- the same
`domains.conf` must fit a laptop and a server with a different disk.
**These bound the damage; they do not prevent it** -- a compromised domain
can still fill its own inbox until the cap, and still fill the disk
until `/home` fills

### What is closed, what is moved

| Threat | State |
| --- | --- |
| Cross-domain removal or replacement of a transit file | **Closed** by root-only writes: no domain can create an entry at the top level at all; `3770` was the interim |
| A domain replacing a file it published itself | **Closed** -- the published entry is root-owned |
| The producer choosing the name the consumer reads | **Closed** -- root names it; the original travels in the ticket |
| Root reading a domain-controlled path during promotion | **Bounded** -- type, link count, name, size; not content |
| A domain reading another domain's inbox | **Closed** -- `0700` per role |
| Filling the disk, or its own inbox | **Bounded by caps, not closed** |
| Trojan content in an imported file | **Open by design** -- promotion validates shape, not intent; `qinspect` and the digest remain the human decision |
| The drop zone as a boundary between hostile users of one machine | **Open** -- not a goal, same as 0.4.1 |
| Names, timestamps and **bytes** of published entries readable by every domain | **Accepted, and it degrades `qimport` to discipline** -- `ready/` is group-readable by design ("one path for files"); the ticket's role check and the digest catch mistakes and imports, not a domain that copies the file and ignores them |

### Files to touch

| File | Change |
| --- | --- |
| `sbin/qcp`, `sbin/qmv` | write to `in/<role>` and print where the file went; no top-level publish, no `.staging.*` in the shared root |
| `sbin/qpromote` | new: the only publication path, root only |
| `sbin/qimport` | read `ready/` with its ticket; restore the original name |
| `sbin/qattach` | call `qpromote`; drop its own digest once the ticket carries one |
| `libexec/enforce_drop` | top level quarantine-only; sweep inboxes; prune tickets |
| `libexec/export_*_to_drop` | archive into the inbox; take no naming decision |
| `libexec/import_*_from_drop` | select from the manifest, not from a lexical sort |
| `templates/conductor.conf_for_etc` | one line: `qpromote` |
| `examples/system/local.conf.example` | `[drop]` caps |
| `templates/alias_for_etc` | `Qpromote`, if it is meant to be typed by hand |
| `installer/lib/{dirs,checklist}` | `in/` `0710 root:drop`, `in/<role>/` `0700 <role>:<role>`, `ready/` `2750 root:drop`, `ready/.tickets/` `0750 root:drop`, exports `0750 root:drop`; the checklist asserts each with `%Mp%Lp` |
| `README.md`, `INSTALL.md`, `INSTALL_MANUAL.md` | lifecycle table, risk model, roadmap |
| `RELEASE_NOTES_v0.5.0.md` | -- |

### Migration from 0.4.1

- The installer and updater create `in/`, `ready/` and `.tickets/`, and
  move the export directories from `3770` to `0750`. Entries already in
  transit stay readable and are cleaned by age as before.
- Aliases do not change. `Qcp`, `Qmv`, `Qimport` and the `nnn` plugins
  keep their names and their one-item-at-a-time scope.
- **The lifecycle table in `README.md` and the manual are rewritten in
  the same release**: a file placed in `/home/drop` by hand is a
  violation and goes to `_quarantine`, not a work item.
- **`Qcp` from the conductor fails with a clear message.** The conductor
  holds no data and gets no inbox; it reads `ready` and quarantines. This
  is a behaviour change and belongs in the release notes, not in a
  footnote.

### Open questions -- resolve before coding

1. **Ticket per entry, or one manifest?** Per entry costs inodes and
   survives crashes; one manifest is atomic in a single rename but
   rewrites on every promotion. This document assumes per-entry.
2. **What does `qimport` do if the digest does not match the ticket?**
   With `0440 root:drop` and no domain write access this means root or
   corruption. Refuse, report to the log, and do not delete -- but decide
   whether it is fatal for the entry or for the cycle.

## 2. X11 input isolation: `qsurf`

`userweb` keeps its name and its network policy -- 80/443 and DNS, RFC
1918 and the LAN blocked. What changes is the session (disposable, with a
persistent `www`), the way it is looked at (`qsurf`), and the fact that it
can point at a remote endpoint. The browser is the same domain; its
*location* is configurable.

On `dropQbsd-server` the web identity is `userclear`: same role, different
exposure context. Shared code knows neither name -- it reads the role from
the GECOS marker, as it already does for the conductor.

| | dropQbsd-desktop | dropQbsd-server |
| --- | --- | --- |
| **Domains** | conductor, userdoc, usermail, userweb | userclear (+ userp2p, suspended) |
| **Conductor** | yes (gate, GECOS marker, `wheel`) | no -- see open questions |
| **Display** | `:0` conductor; `:1` userweb | its own display, reached over RFB |
| **Network** | default-deny; `userweb` 80/443 only | `userclear` 80/443 only, no LAN |
| **Drop zone** | local bridge between the four domains | none |
| **Transport** | RFB + archive | RFB + archive, over WireGuard |

### Interface

```
Qsurf userweb            # start if absent, attach if present
Qsurf userweb --attach   # attach only; non-zero exit if no session
Qsurf --list             # active sessions and declared endpoints
Qsurf userclear          # explicit endpoint override
```

Never a "which identity?" prompt at every launch: it would teach that the
two are interchangeable, which is the failure mode being defended
against. The choice lives in configuration; the prompt does not exist.

### Configuration

`/etc/dropQbsd/display.conf`, project-owned and signed, same regime as
`attach.conf`: an update restores the shipped version, local edits need a
`Sign`.

```ini
[userweb]
endpoint = local      # in 0.5.0 "remote" is just another value
disposable = yes
www = /home/userweb/www
geometry = 1600x900

[userclear]
endpoint = local
```

Action registered in `templates/conductor.conf_for_etc`: one line,
`qsurf`.

### Lifecycle

1. `Qsurf` → `run_app qsurf <domain>`, the setuid gate, as with `qattach`.
2. `run_app_impl` verifies the caller against the exact GECOS match: no
   new exception to the model.
3. No session yet: start the disposable one (tmpfs, real `www`
   bind-mounted, dedicated X server), then an RFB server on **loopback
   only** (`127.0.0.1` or a Unix socket).
4. Attach the viewer **as conductor**, receiving `DISPLAY` and the cookie
   as arguments from the gate. No credential of the target crosses the
   boundary.
5. On viewer exit the session closes: "I looked" and "I left something
   running" stay separate.

### Security

- **Full input**, keyboard and pointer: it is the reason the tool exists.
- **Clipboard disabled on both sides.** It is the only data channel that
  runs the wrong way, and the classic injection path. Verify the actual
  flags of the `x11vnc`/`x0vncserver` and viewer versions in the ports
  tree; do not trust documentation from memory.
- **Tight binding:** loopback locally, the WireGuard interface remotely,
  never the public address.
- **`userweb`'s network policy is untouched.** Moving the browser to `:1`
  changes where it draws, not what it may reach. A rule that widens it is
  a regression, not a feature.

### Locking and marking

One lock per domain -- `userweb` and `userclear` share no data, and the
real risk is pasting a password into the wrong session, which no lock
prevents. Shape: `${XDG_RUNTIME_DIR:-/tmp}/qsurf.<domain>.<uid>.lock`,
PID in the object, reclaim on a dead PID, exactly as the enforcers do;
orphans collected by the existing `orphan_gc` pattern.

The endpoint appears in the window title (`qsurf:userweb @ local`) and in
a colour that cannot be mistaken: conductor black, root dark red, userdoc
dark green, usermail dark orchid, userweb dark blue, `userclear` amber.
The title is a claim by the client, not an enforcement -- but the client
is the conductor's own viewer, so the claim is his.

## Endpoint `:1` -- verified, and to be verified

- Two simultaneous X servers, one per VT, work; switching is
  `Ctrl+Alt+Fn`.
- **The second server is started by xenodm**, not by the domain: on
  OpenBSD X needs wsdisplay/DRM access. It is system configuration --
  `install.sh` puts it there, not the gate.
- **Input goes only to the active VT.** That is both the advantage and
  the cost: `:1` is not "the browser beside the document", it is two
  workstations that alternate. That is why `qsurf` exists.
- **Unverified on real hardware:** DRM/acceleration of the background
  server, and stability under wscons after many switch cycles. Do not
  promise it in the README before it has been tried.

## Files to touch

| File | Change |
| --- | --- |
| `libexec/run_app_impl` | new action `qsurf`; `is_domain()` reads the list from `display.conf`, not from three hardcoded names |
| `sbin/qsurf` | new script, no shebang, runs through the wrapper |
| `templates/conductor.conf_for_etc` | one line: `qsurf` |
| `templates/display.conf_for_etc` | new, project-owned |
| `templates/filelist_for_etc` | `display.conf` |
| `templates/alias_for_etc` | `Qsurf` |
| `installer/lib/{dirs,examples,checklist}` | session directory, config file, checks |
| `templates/xbindkeys_for_conductor`, `[qmenu]` | a `Qsurf` entry |
| `README.md`, `INSTALL.md`, `GDPR.md` | a `qsurf` section; the rule below |

## What is closed, what is moved

| Threat | State |
| --- | --- |
| An exposed domain injecting input into the conductor's display | **Closed** -- no credential for `:0` crosses the boundary |
| The clipboard as a data channel between compartments | **Closed** -- disabled on both sides |
| Keylogging the conductor from a domain | **Moved, not closed**: `usermail` and `userdoc` stay X clients on `:0`. A mail exploit sees what you type into the `qsurf` window, credentials included |
| Kernel exploit, local | **Open** locally; **closed for the browser domain** remotely |
| Conductor compromise | **Open, unchanged** -- it can launch applications in every domain |
| Files in transit in the drop zone | **Partially closed**: `3770` with the sticky bit stops cross-domain removal and replacement. Self-replacement and filling the zone remain open (section 1) |

> **Rule for the documentation:** no untrusted active content on `:0`.
> The browser is no longer the only way into the desktop, and the rule
> that is implicit today must be written down.

## Open questions -- resolve before the remote case

1. **Who starts the session on the server?** With no conductor there is no
   gate. Three roads: a start-up service (always up, therefore not
   disposable); a one-shot triggered from the desktop, which needs a root
   key from the desktop to the server -- a privilege path avoided so far;
   a minimal gate on the server, which contradicts "no conductor". None
   is free. The local case does not have this problem.
2. **How does a file reach the server with no conductor?** Every answer
   passes through an administrative shell. Decide whether to accept it
   and say so, or defer uploads to 0.6.0.
3. **What does "disposable" mean if a service keeps it up?** Settle it
   with point 1.
