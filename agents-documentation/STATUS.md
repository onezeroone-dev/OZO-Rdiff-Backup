# Status: resume here

Last handoff: 2026-12-21 (Debian package tests added 2026-12-22; 2.1.0 prepared 2026-12-22)

**Contesta's official pre-release run (2026-12-22): Green.** unit 85/85, RPM EL9+EL10 40 PASS, Debian 54/54 with and without OZO_DEBBUILD_PY; CT-M8 killed, CT-M5 to CT-M7 (version) and CT-M9 (licence) survived. `dpkg-parsechangelog` and `rpmspec -P` clean; built packages report 2.1.0 and GPL-3.0-only. Commela (final wording) and Lawra (licence switch, LICENSE hash checked against a gnu.org capture) reviewed the same day: no blockers.

## 2026-12-22: version 2.1.0 prepared; **released 2026-12-22** ([v2.1.0](https://github.com/onezeroone-dev/OZO-Rdiff-Backup/releases/tag/v2.1.0), PR #6, c5287f1)

Linny prepared 2.1.0 on `development` (uncommitted until the consultant
commits; no merge or tag yet). Approved by the human: Debian 13 package as the
new feature, with the central `ozo-rpmbuild.py` move and the README work
riding along, and the **licence switch to GPL-3.0-only** (past releases keep
GPL-2.0-only). Changed: `LICENSE` (unmodified GPL-3.0 text, sha256
`3972dc9744f6499f0f9b2dbf76696f2ae7ad8af9b23dde66d6af86c9dfb36986`), the
headers and SPDX lines of `ozo-rdiff-backup.sh` and `ozo-rdiff-reader`, spec
`License:` and `%changelog`, `debian/copyright` (`License: GPL-3`),
`debian/changelog` (2.1.0, trixie), CHANGELOG (2.1.0, 2026-12-22), README
License section, version 2.1.0 everywhere. **rpmlint:** EL10's 2.8.0 accepts
`GPL-3.0-only`; EL9's 1.11 warns `invalid-license GPL-3.0-only`, a warning
only (exit 0, the build goes on), so no filter (same as
OZO-OneZeroOne-Release). This supersedes step 6's GPL-2.0-only warning.
**Verified** 2026-12-22 on ozo-lab-alma10: unit 85/85; RPM package test exit
0 (40 PASS, EL10 and EL9); unsigned EL9 build with `ozo-rpmbuild.py` in
`almalinux:9`, exit 0; Debian package test 54/54 with and without
`OZO_DEBBUILD_PY`. Integration suite not rerun (script logic unchanged since
2.0.0; only comment lines changed). **Next:** Commela's final README pass
(the "coming" Debian callouts), then commit, merge-release v2.1.0, and the
human builds and signs the RPMs and DEB.

Version **2.0.1** is a packaging-only fix on top of
[v2.0.0](https://github.com/onezeroone-dev/OZO-Rdiff-Backup/releases/tag/v2.0.0)
(released 2026-12-07; history of the 2.0.0 cycle in [LOG.md](LOG.md) and
DECISIONS D2-D8). The script's behaviour and configuration are unchanged.

## 2026-12-21: RPM builds moved to the central ozo-rpmbuild.py

The human decided (OZO-RPMBuild DECISIONS.md D3) that one script,
`ozo-rpmbuild.py` in the private OZO-RPMBuild repository, builds every OZO
package. This repo's `ozo-rpmbuild.sh` and its build-script bats tests are
gone; `ozo-rpmbuild.json` (tarball files and rpmlintrc) is all that is left
here, checked by `tests/unit/ozo-rpmbuild-json.bats` (needs python3). The
package test now needs `OZO_RPMBUILD_PY` set to the path of
`ozo-rpmbuild.py`, and fails without it. Build on a host:
`./ozo-rpmbuild.py --clone-dir ~/Git/OZO-Rdiff-Backup` from the OZO-RPMBuild clone,
on a clean `main` level with `origin/main`. **Merge order:** `main` must
carry `ozo-rpmbuild.json` before the central script can build it; no
release is needed for that, so it can ride along with the next one.

**2026-12-22, Debian 13 package (Linny):** `debian/` and `ozo-debbuild.json`
(committed 2026-12-21) now have tests: `tests/unit/ozo-debbuild-json.bats`
(unit suite 85/85 on ozo-lab-alma10) and the opt-in Debian package test
`bash tests/package/deb-package-test.sh` (54/54 in a `debian:13` container, with and without
`OZO_DEBBUILD_PY`). README has a Debian 13 install section (marked "coming":
the APT repository at `https://repositories.onezeroone.dev/deb` isn't live
yet) and the new test commands; CHANGELOG has an Unreleased line. Details:
KNOWLEDGE.md, "Building the DEB". **Merge order:** `main` needs `debian/`
and `ozo-debbuild.json` before `ozo-debbuild.py` can build a signed package.

- **The bug:** the human's first real build of 2.0.0 on the AlmaLinux 10
  RPMBuild VM stopped at rpmlint:
  `E: non-standard-dir-perm /usr/share/doc/ozo-rdiff-backup 775` and the
  same for `/usr/share/licenses/ozo-rdiff-backup`. Not the human's umask
  (0022; rpmbuild forces `umask 022` anyway). The cause is the **default
  ACL** on `/srv/rpmbuild` (group `rpmbuild`, `default:group::rwx`), which
  the human set on purpose so group members share the tree; it overrides
  the umask. **Verified** with the human's `getfacl` on 2026-12-07.
- **The fix (D9):** `%defattr(-,root,root,0755)` at the top of `%files`.
  The deliberate 0700 on `/srv/ozo-rdiff` and 0750 on
  `/etc/ozo-rdiff-backup.conf.d` are explicit `%attr` lines and unchanged.
- **Regression test:** `tests/package/run-package-test.sh` gives the new
  RPM's build tree a default ACL; `install-upgrade-remove.sh` checks the doc
  and licence directories are `755:root`. Details in KNOWLEDGE.md.

**Contesta's official run (2026-12-07): Green and sound.** Unit 90/90 on
ozo-lab-alma10 and ozo-lab-debian13; package test 40/40 (20 each on EL10
and EL9); rpmlint 0 errors. The new test fails on the 2.0.0 spec and on
2.0.1 with only `%defattr` removed (rc=64), and the container checks fail on
their own without rpmlint. Integration suite not rerun (script unchanged
apart from its version comment).

## Blocker

None.

## Next steps

- **Linny, next cycle (Contesta's gaps, 2026-12-22):** Rdiff: a version-agreement unit test modelled on OZO-MariaDB-Backup `tests/unit/lint.bats:25` (spec, both script headers, CHANGELOG.md, spec %changelog); a licence-agreement unit test (spec `License:` equals each script's SPDX line; `debian/copyright` says `GPL-3` and names common-licenses/GPL-3; LICENSE is version 3). Optional: the RPM lifecycle test checks the installed version.
1. **Done 2026-12-07:** 2.0.1 released
   ([v2.0.1](https://github.com/onezeroone-dev/OZO-Rdiff-Backup/releases/tag/v2.0.1), PR #5); the human built the RPMs on
   both RPMBuild VMs and published them; the 2.0.0 RPMs were removed from
   the public server as superseded (the human, 2026-12-07). **The human's process:** pull
   `main` and run `./ozo-rpmbuild.sh` from the clone, not from a release
   tarball; agents don't use the build hosts.
2. **Done 2026-12-07:** the human's `getfacl /srv/rpmbuild` confirmed
   the default ACL. It stays (deliberate); the spec's `%defattr` handles it.
   Only this tool failed because only its `ozo-rpmbuild.sh` lints the built
   RPM; the other three lint only the spec and shipped 0775 doc directories.
3. **Linny, minor test gaps (Contesta 2026-12-07):**
   - `tests/package/install-upgrade-remove.sh:68`: after the fresh install,
     check the doc and licence directories (`755:root`) too, not only
     `/srv/ozo-rdiff`.
   - `mode_is` (`install-upgrade-remove.sh:25`) checks `%a:%U`; make it
     `%a:%U:%G` so group root is asserted as the descriptions say.
5. **Comment fix, next cycle (Commela 2026-12-07):** `tests/package/run-package-test.sh`'s header says it exits 1 on failure; a failed build exits with the failing command's status (rpmlint gives 64). Use ozo-mariadb-backup's wording.

6. **Superseded 2026-12-22 by the GPL-3.0-only switch in 2.1.0 (see top); EL9 now warns `invalid-license GPL-3.0-only`, a warning only.** Was (the human, 2026-12-07): the RPM build warns
   that `GPL-2.0-only` is not a valid licence. The human thinks both
   hosts warn (to check), so it isn't only EL9's older rpmlint; the
   licence list each rpmlint uses is a **Hypothesis**. Get the exact
   message from each host, then either filter it in `ozo-rdiff-backup.rpmlintrc` for 1.x only or
   use the identifier each release expects; keep the licence itself
   GPL-2.0-only. Linny, with Lawra on the wording.

## Done but unverified

- The central `ozo-rpmbuild.py` with signing on the real build hosts (tested with a throwaway key only).
- An EL9 build host with rpmlint 1.x under a default ACL (only EL10 with
  rpmlint 2.8.0 was tested; the container checks catch the bug either way).
- rdiff-backup 2.2.7 end to end; remotes with util-linux older than 2.36,
  sshd without PAM, Ubuntu, rdiff-backup outside `/usr/bin`.

## Open questions

- R5 (Low): publish `ozo-rdiff-reader` with a checksum, or ship it in the
  RPM for operators to copy.
