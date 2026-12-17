# Changelog

All notable changes to **pve-bindsnap** are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Versioning

`pve-bindsnap` is an installed Proxmox overlay rather than a library, so its "public API"
is the operator-facing and on-disk contract: the opt-in keywords, the install/uninstall
behaviour, and the divert/wrapper layout. For a version `MAJOR.MINOR.PATCH`:

- `MAJOR` for a breaking change to that contract, such as a renamed or removed `BINDSNAP-*`
  keyword, a changed divert or wrapper layout, or anything that needs an uninstall and
  reinstall instead of a plain reinstall.
- `MINOR` for backward-compatible additions, such as a new keyword or opt-in, or a new
  pve-container build added to the known-good allow-list (more builds work, nothing breaks).
- `PATCH` for backward-compatible fixes, such as a corrected message, a documentation fix,
  an installer or packaging fix, or a build added to the known-bad deny-list.

## [1.12.2] - 2026-12-17

### Added

- pve-container 6.1.30 with libpve-guest-common-perl 6.0.15 is vetted: snapshot checksum `3c141d55950fdc319de4000a39077a8e31205a72641553d4e99493fdebc3689a`, clone checksum `fc4aac5335b399d4513c2ab21024ea6413fd3f26f13e65794b21d83db7f4b3a5` (clone variant `v6_1_25`), E2E-tested on PVE 9.3.1.

## [1.12.1] - 2026-11-28

### Added

- pve-container 6.1.29 with libpve-guest-common-perl 6.0.15 is vetted: snapshot checksum `3c141d55950fdc319de4000a39077a8e31205a72641553d4e99493fdebc3689a`, clone checksum `fc4aac5335b399d4513c2ab21024ea6413fd3f26f13e65794b21d83db7f4b3a5` (clone variant `v6_1_25`), E2E-tested on PVE 9.3.1.

## [1.12.0] - 2026-11-25

### Added

- pve-container 6.1.28 with libpve-guest-common-perl 6.0.15 is vetted: snapshot checksum `3c141d55950fdc319de4000a39077a8e31205a72641553d4e99493fdebc3689a`, clone checksum `fc4aac5335b399d4513c2ab21024ea6413fd3f26f13e65794b21d83db7f4b3a5` (clone variant `v6_1_25`), E2E-tested on PVE 9.2.38.

## [1.11.0] - 2026-11-24

### Added

- pve-container 6.1.27 with libpve-guest-common-perl 6.0.15 is vetted: snapshot checksum `5c15ad1356878f5c939ff7e7f641a8767d1c42d7690d47b839a36fc2ca7a730c`, clone checksum `fc4aac5335b399d4513c2ab21024ea6413fd3f26f13e65794b21d83db7f4b3a5` (clone variant `v6_1_25`), E2E-tested on PVE 9.2.38.

### Changed

- `tools/build-apt-repo.sh` with no arguments indexes only the deb of the checkout's own
  version (`$VERSION`, or `PKG_VERSION` as `tools/build-deb.sh` reads it) and names the other
  debs in `dist/` it leaves out; with none for that version it stops. It used to index every
  deb in `dist/`, so an apt index built after an earlier release could name a deb the new
  release does not carry. Explicit arguments are indexed as given.
- The tests check that README's release line names the module's version.

## [1.10.1] - 2026-11-22

The remaining items sasha-id raised in PR #2.

### Fixed

- A rollback of a bind-mount CT kept no `unusedN` entry for a managed volume that the CT's
  Notes excluded and the snapshot did not hold (one added after the snapshot was taken). The
  volume dropped out of the config while it stayed on storage, referenced by nothing. Rollback
  now keeps it as `unusedN`, as stock Proxmox does: the check that decides this touches no
  storage, so the exclude filter no longer applies there. A volume already dropped this way is
  found again by `pct rescan --vmid <vmid>`, which adds it back as `unusedN`.
- The install pre-flight (`install.sh` and the apt package's `postinst`) loads the overlay
  under `perl -T`, as the PVE daemons and `pct` do. An overlay that loads without taint mode
  but not with it used to pass the check, so the package reported the overlay active while the
  daemons ran stock. A failed check now also prints perl's own error, which names the cause.

### Changed

- Loading the overlay no longer runs `dpkg-query` for the pve-container version, which only
  labels messages. It is read when something prints it (a snapshot, or a daemon's activation
  lines), at most once per process, so a `pct` call that takes no snapshot runs no extra
  process.
- CI syntax-checks `lib/PVE/LXC/Config.wrapper.pm` as well, and the tests check that the
  known-bad tables of `docs/compatible-versions.md` mirror the module's.
- The header of `install.sh` names both modules it diverts.

## [1.10.0] - 2026-11-22

### Security

- A clone carries a bind/device mount only for `root@pam`. Up to 1.9.2 any user with
  `VM.Clone` on a container with a bind mount could clone it and get a container of their own
  with that host path mounted, although Proxmox lets only `root@pam` set a bind/device
  mountpoint. Any other user's clone is now refused with `unable to clone mountpoint 'mp0'
  (type bind) -- carrying a bind/device mount to a clone is only allowed for root@pam`. Clone
  as `root@pam` (`pct clone` on the node always runs as `root@pam`), or name the mount in
  `BINDSNAP-EXCLUDE` in the source's Notes (for a `--snapname` clone: in the Notes before the
  snapshot was taken, or in the description given when taking it); an exclusion is honoured whoever
  clones, and the clone then leaves the mount out. The test is the one Proxmox applies when
  setting a bind mount, so a `root@pam` API token counts as another user. Node operators
  whose non-root users have `VM.Clone` on bind-mount containers should update.
- A container whose `rootfs` is a bind/device mount is no longer cloned, not even by
  `root@pam`: it keeps Proxmox's own refusal `unable to clone mountpoint 'rootfs' (type bind)`.
  Up to 1.9.2 the clone got the same host directory as its rootfs, so the two containers
  shared one root filesystem.

Both found and reported by sasha-id in
[PR #2](https://github.com/bitranox/pve-bindsnap/pull/2); confirmed on a pve-container 6.1.26
test node before the fix and refused after it.

### Fixed

- Delete and rollback of a snapshot of a container without bind/device mounts reach every
  volume again, even when the snapshot's description carries a `BINDSNAP-EXCLUDE` line. Such a
  snapshot is taken stock with every volume, but the line was still applied, so rollback left
  the named volume unrewound and delete left its storage snapshot behind. A snapshot's
  directive now counts only when that snapshot's config has a bind/device mount; the task-log
  summary follows the same rule.
- A `--snapname` clone of a bind-mount container leaves out a managed `mpN` that the snapshot
  excluded, instead of asking the storage to clone a volume snapshot that was never taken. The
  summary names it and the task ends with `TASK WARNINGS`. A clone of the container itself
  (no `--snapname`) still clones every managed volume.

Both reported by sasha-id in [PR #2](https://github.com/bitranox/pve-bindsnap/pull/2).

### Changed

- The carry rule lives in one place, `_clone_disposition`, which every per-build `clone_vm`
  variant now calls instead of deciding on its own.
- The clone banner in the journal (and the activation lines `install.sh` prints) states the
  rule: bind/device `mpN` carried for `root@pam` only, a bind/device rootfs never cloned.
  `install.sh` now shows the newest snapshot and clone line instead of only the last line.
- `tools/gen-clone-variants.pl` run with no arguments renders the variants again from the
  committed fixtures, which a change to a hunk needs; before, only `--src` with every upstream
  build downloaded could rewrite them.

## [1.9.2] - 2026-11-21

### Changed

- The refusal for a snapshot on an untested build now names the two routes that run no overlay
  snapshot code and work on that build at once: one `zfs snapshot` of every managed volume (rootfs
  and each `mpN`) plus a copy of the CT config, when all managed volumes are on ZFS; and `vzdump`
  on any storage, which skips each `mpN` without `backup=1`. It links the design notes for the
  steps and offers both before `BINDSNAP-UNSUPPORTED`.
- The apt package's message for a failed pre-flight says what happens: the overlay is not active
  and Proxmox keeps its stock behaviour, also after pve-manager's trigger reloads the daemons. The
  old text said the daemons were not reloaded, which is not true when pve-manager's trigger runs.
- `docs/design.md`, "The zero-risk alternative", and the README snapshot every managed volume, not
  only `subvol-<vmid>-disk-0`, save the CT config, and state the rollback interactions: the CT
  must be stopped, `zfs rollback` refuses while newer snapshots exist, and `pct rollback` to an
  older Proxmox snapshot is refused while the raw snapshot exists.
- `docs/design.md` and the `proxmox-bindsnap` skill say that stock `vzdump` backs up a managed
  `mpN` only when it carries `backup=1`, how to check it in `pct config`, how to set it on a
  running CT with `pct set <vmid> -mpN <current value>,backup=1`, and which task-log line shows a
  volume left out (`excluding volume mount point mpN (...) from backup (disabled)`).
- `docs/compatible-versions.md` no longer counts how often upstream's clone method changed; the
  table below it lists every variant.

## [1.9.1] - 2026-11-20

### Changed

- The `proxmox-bindsnap` skill says what consistency `vzdump --mode snapshot` gives a RUNNING
  container: crash-consistent, the same as the freeze route, because the overlay hands vzdump's
  temporary `vzdump` snapshot to stock code, which freezes, snapshots each volume and thaws. A
  volume on storage that cannot snapshot makes vzdump fall back to suspend mode. The choice between
  the two routes is speed and rollback against storage coverage. No code change.

## [1.9.0] - 2026-11-20

### Added

- pve-container 6.1.26 with libpve-guest-common-perl 6.0.12 is vetted: snapshot checksum `b6dbfe355052a818ecd0b1aed9b1c226833603e3e06e55a196b35ce032fe1353`, clone checksum `41ef73fa8a4cfe206e160672243395625ed06a242d93bfc49a68c7b5359a7713` (clone variant `v6_1_25`), E2E-tested on PVE 9.2.30.

## [1.8.0] - 2026-11-20

### Added

- pve-container 6.1.24 with libpve-guest-common-perl 6.0.11 is vetted: snapshot checksum `b1033708527e095f14650daa0001b3eeb02ec5612576aaaf3bea6c7f32742015`, clone checksum `e307ed89228aa05acd5b37968734ce8651c285141ea877fec440d412ed4d3b8d` (clone variant `v6_1_24`), E2E-tested on PVE 9.2.30.

### Fixed

- The known-good list in the snapshot refusal messages now lists rows with the same
  pve-container version in a fixed order (by checksum). One build can have two vetted snapshot
  checksums when a libpve-guest-common-perl release changes `PVE/AbstractConfig.pm`, and
  before this fix the two lines came out in a different order from run to run.

## [1.7.0] - 2026-11-20

### Added

- pve-container 6.1.25 with libpve-guest-common-perl 6.0.12 is vetted: snapshot checksum `6107126d5f13980f3dc2d7ce4f5840da6a372b4b0ecf930f8db4c76e5be47ef6`, clone checksum `41ef73fa8a4cfe206e160672243395625ed06a242d93bfc49a68c7b5359a7713` (clone variant `v6_1_25`), E2E-tested on PVE 9.2.30.

### Changed

- The `proxmox-bindsnap` skill's safety snapshot on a build the guard refuses also covers a
  RUNNING container whose managed volumes are all on ZFS: one script on the node maps the managed
  volumes, copies the CT config, freezes the container with `lxc-freeze`, takes ONE `zfs snapshot`
  of every volume and thaws it from an EXIT trap, the same freeze, snapshot and thaw stock
  `pct snapshot` does for a running container. The skill states it is crash-consistent (a
  truncate-then-write file was caught empty on a test node) and keeps `vzdump` for a managed
  volume on other storage. It also says the guard gates only creating a snapshot:
  `pct delsnapshot` and `pct rollback` of an existing snapshot run on any build. No code change.

### Fixed

- A deb install, upgrade or removal reloaded the PVE daemons twice about two seconds apart:
  once from this package's maintainer script and once from pve-manager's file trigger on
  `/usr/share/perl5/PVE`. The second reload could catch pveproxy mid-restart, and systemd then
  left it stopped, so the web GUI stayed down until pveproxy was started by hand. The scripts
  now leave the reload to pve-manager's trigger when it runs in the same dpkg run, and reload
  themselves only when it does not (no pve-manager, `dpkg-reconfigure`, a node without its
  cluster certificate, or install mode). The same applies when a pve-container upgrade fires
  this package's trigger. `install.sh` and `uninstall.sh` are unchanged: they restart the
  daemons once and fire no trigger.

## [1.6.0] - 2026-11-18

### Added

- pve-container 6.1.4 with libpve-guest-common-perl 6.0.2 is vetted: snapshot checksum `482996dd8c502b390dba6ba3205addf908bf27c9786af749c30c20e806a40eef`, clone checksum `b63d3fdda3cb82f35e3f221f85b47b4943eb907b959f3398fdfad1b58bbb1372` (clone variant `v6_1_3`), E2E-tested on PVE 9.1.1.
- pve-container 6.1.8 with libpve-guest-common-perl 6.0.3 is vetted: snapshot checksum `9edba4fe051f05bb8b2b3634e0aeb707649b8a8a987e88e443cbf58178a1e9dd`, clone checksum `8408885ec50809460948d25a9121be387ec7a01ef58c7a377403a01acf525198` (clone variant `v6_1_7`), E2E-tested on PVE 9.1.1.
- pve-container 6.1.12 with libpve-guest-common-perl 6.0.5 is vetted: snapshot checksum `29dc5ce7b561e9306a837380d372c7212690dd827611d09632988def1bce914f`, clone checksum `1ace1c4de506b79bf165f2c5aeaa8d8c4af35b6a9d91ce1ea24e5742f7e7afc7` (clone variant `v6_1_7`), E2E-tested on PVE 9.2.2.
- pve-container 6.1.18 with libpve-guest-common-perl 6.0.6 is vetted: snapshot checksum `3c7e8deb78600666b7462529721d00054b7a41b3b506c798c21a17351ff48998`, clone checksum `ed915d4f9d205a460379a0f0746434eba6cbaf331759eeb76202e47a5caf1947` (clone variant `v6_1_7`), E2E-tested on PVE 9.2.26.
- pve-container 6.1.19 with libpve-guest-common-perl 6.0.7 is vetted: snapshot checksum `e8f9640cb09157559a6a346f18398db298ab901d0408c75990be86c2ef041ca3`, clone checksum `ed915d4f9d205a460379a0f0746434eba6cbaf331759eeb76202e47a5caf1947` (clone variant `v6_1_7`), E2E-tested on PVE 9.2.22.
- pve-container 6.1.24 with libpve-guest-common-perl 6.0.10 is vetted: snapshot checksum `0dc137fb56fac17c2bfe71dc2d51155dbabc2383f94fbdfb940d163c9e14940e`, clone checksum `e307ed89228aa05acd5b37968734ce8651c285141ea877fec440d412ed4d3b8d` (clone variant `v6_1_24`), E2E-tested on PVE 9.2.30.

## [1.5.0] - 2026-11-18

### Added

- pve-container 6.1.0 with libpve-guest-common-perl 6.0.2 is vetted: snapshot checksum `9573ba8f9b60dcf6394788a05f06b66a4039b3b6944240188e87895432f865c2`, clone checksum `53656e15e33c7ffc09b5c060a203fd007a51375d7878dfe88a866b1fa121911e` (clone variant `v6_0_19`), E2E-tested on PVE 9.1.1.
- pve-container 6.1.20 with libpve-guest-common-perl 6.0.8 is vetted: snapshot checksum `9d9b831ad204db6d4cf170a0938c42adb1be209a6a34b2a27886248987a7612e`, clone checksum `42679514db5091382e8d567212b3198542feb31d420b17edeab2fae73a5d2d43` (clone variant `v6_1_7`), E2E-tested on PVE 9.2.26.
- pve-container 6.1.23 with libpve-guest-common-perl 6.0.9 is vetted: snapshot checksum `a76ef78dd01ce9519ebf666684bd2ce5a7d7662748411ec6f9667958cc253ac9`, clone checksum `62001c402f1c714d59a6d67c7a4b041f3cd1bb6a8d16f855a0ea905ea4767106` (clone variant `v6_1_7`), E2E-tested on PVE 9.2.30.

## [1.4.3] - 2026-11-18

### Added

- `tools/add-known-good.pl` adds a vetted pve-container build to both guard tables in
  `lib/PVE/LXC/BindSnap.pm` and to their mirror in `docs/compatible-versions.md`: a new checksum
  gets a new row, a checksum that already has one gets the version merged into its label. It
  refuses a checksum on a known-BAD table and a clone row that disagrees with
  `t/fixtures/clone_vm/builds.tsv`, and never writes the bad tables. Tested by
  `t/11-add-known-good.t`.
- `tools/gen-clone-variants.pl --add DIR` merges new builds into the committed `builds.tsv` and
  fixtures without dropping or renaming a row or variant: a build whose `clone_vm` body is known
  joins that body's variant, and only a new body gets a new variant. Tested by
  `t/12-clone-variants-add.t`.
- `t/13-version-sync.t` checks that `plugin.json` and the version `tools/build-deb.sh` stamps into
  the .deb both equal the module's `$VERSION`.

### Changed

- `tools/gen-clone-variants.pl` renders every variant before it writes any file, so a missing hunk
  anchor stops the run with the committed files untouched, and an unchanged file is not rewritten.
- The README, `docs/checksum-guard.md` and the `proxmox-bindsnap` skill name no vetted range: they
  point at `docs/compatible-versions.md`, and the skill says a node accepts only the rows its
  installed pve-bindsnap release holds. No change to the overlay's behaviour.

## [1.4.2] - 2026-11-17

### Changed

- The `proxmox-bindsnap` skill offers a safety snapshot on a build the guard refuses
  (`snapshot gated -- pve-container <ver> is untested`): for a STOPPED container whose managed
  volumes are all on ZFS, a raw `zfs snapshot` of every managed volume plus a copy of the CT
  config, with what it costs (not in `pct listsnapshot` or the GUI, manual rollback, and how it
  interacts with `pct rollback`); `vzdump` for every other case. Its description now names that
  refusal, so the skill loads when it appears. No code change: the overlay behaves as in 1.4.1.

## [1.4.1] - 2026-11-16

### Fixed

- The `proxmox-bindsnap` skill now says a pve-container build newer than the compatible-versions
  list is not untested on that ground alone: the overlay matches the checksum of the guarded
  files, each guard on its own, so a later build whose guarded files did not change validates
  as `checksum-validated` with no new row. Judge a node from its journal line, never by
  comparing its version with the list. No code change: the overlay behaves as in 1.4.0.

## [1.4.0] - 2026-10-31

### Added

- A Debian package, `pve-bindsnap`, and `install-apt.sh`, which adds its signed apt repository
  (key trusted for that repository only) and installs it. Installed that way pve-bindsnap is
  updated with Proxmox through the GUI or `apt-get upgrade`, and a dpkg trigger reports the new
  guard state after a `pve-container` upgrade. `install.sh` stays; the package takes over a node
  installed with it, and `install.sh` / `uninstall.sh` refuse while the package is installed. See
  [install with apt](docs/install-apt.md).
- `tools/build-deb.sh` (reproducible build) and `tools/build-apt-repo.sh` (flat signed repository).

### Changed

- Clone runs each build's own upstream `clone_vm`. 1.3.0 installed one copy, taken from 6.1.10,
  on every build, so 6.0.18 to 6.1.6 ran 6.1.10's method (a different error text, one extra
  task-log line, and the SDN IPAM call keyed on the new CT id). pve-bindsnap now ships one
  variant per distinct upstream `clone_vm` (four in 6.0.17 to 6.1.16), each verbatim outside
  its marked hunks and checked byte for byte by the tests, and the clone checksum picks the
  variant. `tools/gen-clone-variants.pl` makes them from the pve-container packages.

## [1.3.0] - 2026-10-30

### Added

- Every guard state from pve-container **6.0.18 to 6.1.16** joins both known-good tables (11
  snapshot and 9 clone checksums, up from 2 each), covering Proxmox VE 9.1 and 9.2. A guard
  state is a pve-container build with the libpve-guest-common-perl version it shipped with; the
  same build beside another guest-common version can hash differently and is then untested.
  Each state ran the full [test plan](docs/testing.md) on its own nested PVE node: 15 nodes, every case
  passing, see [test results](docs/test-results.md). A source diff against 6.1.10 came first:
  the snapshot surface differs only by two freeze/thaw log lines (guest-common 6.0.2), and the
  copied `clone_vm` is byte-identical from 6.1.7 on.
- On 6.0.18 to 6.1.6 the clone override runs the 6.1.10 `clone_vm` copy, which differs from
  those builds' own method in an error text, one task-log line and the SDN IPAM owner id (the
  new CT id, as upstream from 6.1.7). Documented in
  [compatible versions](docs/compatible-versions.md).
- A table label may name several builds (`6.1.15, 6.1.16`) when they share a checksum.

### Fixed

- The known-good list in refusal messages is ordered by version, not as a string (which put
  6.1.10 before 6.1.2).

## [1.2.4] - 2026-10-30

### Documentation

- The `proxmox-bindsnap` skill also triggers on the CLI refusal `snapshot feature is not
  available`. Overlay code unchanged.

## [1.2.3] - 2026-10-30

### Documentation

- The `proxmox-bindsnap` skill names `vzdump --mode snapshot` as the safety net on a pve-container
  build the checksum guard refuses: a backup snapshot passes through to stock and leaves the bind
  mounts out. Overlay code unchanged.

## [1.2.2] - 2026-08-27

### Documentation

- The `proxmox-bindsnap` skill attributes the `unable to clone mountpoint` error to `pct clone`, not
  `pct snapshot`. Overlay code unchanged.

## [1.2.1] - 2026-08-03

### Documentation

- The `proxmox-bindsnap` skill now names the vetted builds (pve-container 6.1.10 and 6.1.12 as
  of 1.2.0) while pointing at the journal line and
  [docs/compatible-versions.md](docs/compatible-versions.md) as the authority, and notes that
  `AbstractConfig.pm` comes from `libpve-guest-common-perl`, so an upgrade of either package can
  put a node into TEST mode. Overlay code unchanged.

## [1.2.0] - 2026-08-03

### Added

- pve-container **6.1.12** joins both known-good tables: the snapshot guard (combined
  sha256 `29dc5ce7...1bce914f`, with libpve-guest-common-perl 6.0.5) and the clone guard
  (`1ace1c4d...f7e7afc7`). Bind-mount containers on that build now snapshot and clone with
  no keyword. Validated on a PVE 9.2.6 node across the full matrix, and preceded by a
  source diff against 6.1.10 confirming the wrapped surface is unchanged (the snapshot
  helpers and the copied `clone_vm` body are byte-identical; 6.1.12 touches only
  `with_checked_volid` in the hotplug/pending paths and a permission check in `create_vm`).
  See [docs/test-results.md](docs/test-results.md).

### Documentation

- [docs/checksum-guard.md](docs/checksum-guard.md) spells out that `AbstractConfig.pm`
  ships in `libpve-guest-common-perl`, so the snapshot checksum is a pair: an update to
  that package also moves the combined hash and puts the build back into TEST mode.

## [1.1.0] - 2026-06-26

### Added

- Clone LXC containers that carry bind-/device-mounts, which stock Proxmox refuses with
  `unable to clone mountpoint '<mpN>' (type bind)`. The managed volumes (rootfs and
  `volume`-type `mpN`) clone exactly as stock; each bind/device mount is carried to the new
  container unchanged (same host path/device). A container without bind/device mounts clones
  stock on any build.
- `BINDSNAP-EXCLUDE` now also drives clone: a named bind/device mount is dropped from the
  clone instead of carried (the mirror of its snapshot behaviour, where it drops managed
  volumes). Read from the source CT Notes, or a snapshot's frozen description for a
  `--snapname` clone.
- Clone loads via a second dpkg-divert, of `PVE::API2::LXC`, with its own eval-guarded
  wrapper. The override replaces the registered `clone_vm` method's code in place (via
  `map_method_by_name`), since it is a `register_method` closure with no named sub to wrap.
- An independent clone checksum guard (`%KNOWN_GOOD_CLONE_CHECKSUMS` /
  `%KNOWN_BAD_CLONE_CHECKSUMS`, sha256 of `PVE/API2/LXC.pm`), seeded with pve-container
  6.1.10. Because the override installs a copy of `clone_vm`, it is install-gated: on an
  unvetted build it is simply not installed and `pct clone` keeps stock behaviour (bind
  clones refused), so there is no regression and no stale copy is ever run.
- A clone task-log summary (cloned / carried / excluded volumes) and a `TASK WARNINGS` when
  bind mounts are carried, noting they share the source's host paths and how to drop them.
- Test suite grows to 221 (from 195): a clone wiring test (`t/08-clone-wiring.t`) plus the
  clone summary/warning helpers. Verified live on Proxmox VE 9.2 / pve-container 6.1.10
  (baseline failure reproduced, clone carry + `BINDSNAP-EXCLUDE` + version-change fallback;
  see [docs/test-results.md](docs/test-results.md)).
- A bundled Claude Code skill, `proxmox-bindsnap` (`skills/proxmox-bindsnap/SKILL.md`), so an LLM
  agent can install, verify, configure and operate pve-bindsnap on a node. The repo is now also a
  single-plugin Claude Code marketplace (`.claude-plugin/marketplace.json` + `plugin.json`,
  `source: "."`): install via `/plugin marketplace add bitranox/pve-bindsnap` or copy
  `skills/proxmox-bindsnap` into a skills directory. Also published in the bitranox-skills
  marketplace. Adds `.gitattributes` (LF) and a CI JSON-manifest validation step.

## [1.0.1] - 2026-06-10

### Changed

- The routine "overlay active" load banner is now restricted to the long-running PVE
  daemons (`pvedaemon`/`pveproxy`/`pvestatd`). Because the install diverts
  `PVE::LXC::Config`, every process that loads it used to print the banner; on a non-PVE
  loader (a hookscript, or a third-party VM manager such as an openvmm helper) that line
  was just noise in an unrelated log. It now prints only in the daemon journal, where it
  confirms the overlay is live. The per-snapshot/rollback/delete summaries and all refusals
  and `TASK WARNINGS` are unchanged, so GUI and CLI snapshots still report fully.
- Test suite grows to 195 (from 183): coverage for the daemon-only banner gate.

## [1.0.0] - 2026-06-07

Initial release.

### Added

- Snapshot LXC containers that carry bind-/device-mounts (`mpN` -> host paths), which stock
  Proxmox greys out. Managed volumes (rootfs and `volume`-type `mpN`) are captured; bind and
  device mounts are skipped and their host data is left untouched. `vzdump` is unaffected.
- Loads by dpkg-diverting `PVE::LXC::Config` and installing a thin, eval-guarded wrapper, so
  it covers the GUI, the API and every `pct` invocation under `perl -T` (taint). It delegates
  to the live upstream methods; the only logic it owns is a thin bind/device filter around
  `foreach_volume_full`.
- A content-checksum guard (combined sha256 of `Config.pm` and `AbstractConfig.pm`) with a
  tested-good allow-list and a known-bad deny-list, seeded with pve-container 6.1.10. Only
  bind-mount containers are gated; the rest snapshot stock on any build.
- Opt-in keywords, read from the snapshot name or description (per snapshot) and from the CT
  Notes (a standing directive):
  - `BINDSNAP-FORCE-RUNNING` to snapshot a running container (it takes the brief filesystem
    freeze).
  - `BINDSNAP-UNSUPPORTED` to snapshot on an untested build. A deny-listed build is
    hard-blocked and this does not override it; a standing `BINDSNAP-UNSUPPORTED` is flagged
    risky in the task-log summary.
- A `BINDSNAP-EXCLUDE: <mpN list>` directive to keep named managed volumes out of a snapshot,
  set in the CT Notes, overridable per snapshot, and frozen into each snapshot so rollback
  and delete stay consistent.
- A multi-line summary written to the task log for every snapshot, rollback and delete
  (wrapped to stay readable in the task viewer); refusals print the full multi-line
  explanation there and exit with a short one-line status.
- A snapshot taken on an untested build (allowed by `BINDSNAP-UNSUPPORTED`, per-snapshot or
  standing) finishes as a yellow Proxmox `TASK WARNINGS` rather than a silent `TASK OK`, with
  a `WARN` line nudging you to report the build so it can join the known-good list.
- `install.sh` and `uninstall.sh` with a pre-flight load check before any daemon restart, an
  EXIT-trap rollback that restores stock on any failure after the divert, and standalone
  `curl | bash` operation.
- 183 unit tests (`perl -c`, `prove`, `shellcheck`, `shfmt`; CI runs all four), including an
  off-node wiring test that drives the redefined snapshot methods. Verified live on Proxmox
  VE 9.2 / pve-container 6.1.10 (see [docs/test-results.md](docs/test-results.md)).

[1.1.0]: https://github.com/bitranox/pve-bindsnap/releases/tag/v1.1.0
[1.0.1]: https://github.com/bitranox/pve-bindsnap/releases/tag/v1.0.1
[1.0.0]: https://github.com/bitranox/pve-bindsnap/releases/tag/v1.0.0
