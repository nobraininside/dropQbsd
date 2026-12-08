# dropQbsd v0.4.0 -- SHELLCHECK

**Release date:** 2026-12-08
**Revised:** 2026-12-08

## Shellcheck 

version: 0.11.0

Run from the repository root; no root required. Expected output: none.

```sh
shellcheck -s sh libexec/wrapper installer/install.sh installer/update.sh installer/lib/*
shellcheck -s ksh sbin/* admin/* libexec/*
```

| File:line | Code | Reason |
|---|---|---|
| `sbin/qattach:237` | SC2329 | `cleanup` invoked from the EXIT/HUP/INT/TERM traps |
| `sbin/qattach:288` | SC2016 | `su -c` payload must not expand in the caller |
| `sbin/qattach:519` | SC2016, SC2086 | `su -c` payload; `$DEST_MENU` is a list of Xdialog items, splitting intended |
| `sbin/qattach:600` | SC2016 | `su -c` payload must not expand in the caller |
| `sbin/qcontrol:278` | SC2034 | `read` sink; the value is intentionally discarded |
| `sbin/qcontrol:280` | SC2034 | `read` sink; the value is intentionally discarded |
| `libexec/run_app_impl:452` | SC2329 | `cleanup` invoked from trap |
| `libexec/run_app_impl:575` | SC2016 | `su -c` payload must not expand in the caller |
| `libexec/indicator_de:128` | SC2009 | `pgrep` cannot reproduce the per-OS `ps` flags |
| `admin/upgrade_tru_fwall:197` | SC2329 | `cleanup` invoked from trap |
| `admin/upgrade_tru_fwall:223` | SC2086 | `$UPGRADE_ARGS` is an argument list; splitting intended |
| `admin/update_tru_fwall:176` | SC2329 | `cleanup` invoked from trap |
| `admin/patch_tru_fwall:175` | SC2329 | `cleanup` invoked from trap |
| `admin/patch_tru_fwall:210` | SC2086 | `$PATCH_ARGS` is an argument list; splitting intended |
| `admin/gen_fwall:60` | SC2001 | PD KSH has no `${var//}`; `sed` is required |
| `admin/pkg_tru_fwall:171` | SC2329 | `cleanup` invoked from trap |
| `admin/pkg_tru_fwall:210` | SC2086 | `$PKG_UPGRADE` is an option list; splitting intended |
| `admin/pkg_tru_fwall:214` | SC2086 | `$PKG_INSTALL` is an argument list; splitting intended |
| `installer/install.sh:87` | SC2034 | `USER_LIST` read by sourced modules; follows the final conductor name |
| `installer/lib/common:25` | SC2034 | file-level: constants consumed by the sourced modules |
| `installer/lib/firewall:131` | SC2034 | `FIREWALL_PENDING` read by the checklists |
| `installer/lib/firewall:192` | SC2034 | `FIREWALL_PENDING` read by the checklists |
| `installer/lib/ownership:53` | SC2034 | `MERGED_FILES` read by `preserve` |
| `installer/update.sh:69` | SC2034 | `LOG_FILE` read by `common`'s `log()` |
| `installer/update.sh:91` | SC2034 | `USER_LIST` read by sourced modules; follows the final conductor name |


## Syntax check

After ShellCheck, parse every script with the shell it actually runs
under. ShellCheck analyses; `sh -n` and `ksh -n` only parse, but they
catch a file that would fail before its first line executes.

Run from the repository root; no root required. Expected output: none.

```sh
for f in installer/install.sh installer/update.sh installer/lib/* libexec/wrapper; do
    sh -n "$f" || echo "SYNTAX: $f"
done
for f in sbin/* admin/* libexec/*; do
    ksh -n "$f" || echo "SYNTAX: $f"
done
```

