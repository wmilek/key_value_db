# Implementation design — L0 storage backends

Status: v1 · **Non-normative implementation design.** This document describes
how the two `blob_db_store` providers satisfy the L0 contract
(`doc/layers/l0_flash.md`), and what they cost. Everything here — file layout,
operation mapping, measured numbers, per-board configuration — may change as
long as the contract holds. Upper layers must not depend on anything in this
document (P6).

---

## 1. The seam

`blob_db` addresses storage as a flat byte offset into an array of
equally-sized blocks (`peb_index * peb_size + within`). The seam
(`lib/blob_db/blob_db_store.h`) is deliberately small — open/close/read/write/
erase plus a geometry struct — and carries one structural guarantee that lets
providers stay simple: **a byte range passed to read/write/erase never crosses
a block boundary**, because `blob_db` operates one bucket, master or scratch
block at a time. A provider may therefore translate an offset as
`peb = off / peb_size`, `within = off % peb_size` without handling spans.

I/O accounting (`CONFIG_BLOB_DB_IOSTATS`) is counted at this seam, so it covers
both providers and every caller uniformly. Note the consequence for UBI: the
counters sit *above* UBI's own header traffic and therefore undercount actual
flash operations there (`app_perf_blob_db/RESULTS.md`).

## 2. Provider a) — `flash_area`

`CONFIG_BLOB_DB_BACKEND_FLASH_AREA`, `lib/blob_db/blob_db_store_flash.c`
(~100 lines, all of it translation).

- Opens the `fixed-partitions` device-tree node labelled
  `CONFIG_BLOB_DB_PARTITION_LABEL` (default `storage`) and reports its geometry
  from `flash_area_get_sectors`. Nothing is hard-coded; on `native_sim` that is
  an 8 MB partition of 4 KB blocks (2048 blocks), and on the nRF5340-DK the
  MX25R64's 64 KB blocks.
- One block = one physical erase block, whole and unshared. Offsets are
  physical, which is what lets `tests/lib/blob_db` inject faults at known
  partition offsets — three of its four scenarios pin this backend for exactly
  that reason.
- Erase and write map straight onto `flash_area_erase` / `flash_area_write`.

**Wear.** There is no management: a block that wears out or arrives bad stays
in the addressable set, and an interrupted erase can leave the part needing
external recovery. Wear is spread only *incidentally* by L1 — writes append
within a block, sequential ids round-robin across all buckets, and only
compaction erases — with the hot spot in the two master blocks, which alternate
(double-buffering halves the wear) and are written only occasionally. That is
mitigation, not management, which is why this is no longer the default.

## 3. Provider b) — UBI (default)

`CONFIG_BLOB_DB_BACKEND_UBI`, `lib/blob_db/blob_db_store_ubi.c`, over the
[`zephyr-ubi`](https://github.com/kamil-kielbasa/zephyr-ubi) module, pinned
to a release tag in `west.yml`.

Each `blob_db` block maps 1:1 onto a **UBI LEB**; UBI maps LEBs onto physical
blocks through per-block headers and moves them for wear leveling and
bad-block avoidance. The three primitives map directly:

| seam | UBI |
|---|---|
| `blob_db_store_erase(peb)` | `ubi_leb_erase(lnum)`, then up to `CONFIG_BLOB_DB_UBI_RELOCATE_BUDGET` wear-leveling moves |
| `blob_db_store_replace(peb, …)` | `ubi_leb_change(lnum, …)` (atomic replace, the default), or the erase and write above |
| `blob_db_store_write(peb, off, …)` | `ubi_leb_write_at(lnum, off, …)`, in place |
| `blob_db_store_read(peb, off, …)` | `ubi_leb_read(lnum, off, …)`; an unmapped LEB reads as erased |

The in-place append is the reason UBI is attached at its own API rather than
behind a synthesized `flash_area` (`doc/layers/l0_flash.md` §1.1): blob_db's
write path appends a slot record at a growing offset inside an otherwise-erased
block, which is precisely `ubi_leb_write_at()` — no read-modify-write, no
whole-block rewrite. UBI requires those appends to rise within a block and to
be whole write blocks; blob_db's forward-only writes (`blob_db_internal.h`,
the scratch seal) and `write_align` already guarantee both.

**Erase is `ubi_leb_erase()`, not `ubi_leb_unmap()`.** An unmap writes
nothing: until a reclaim erases the block, the next attach maps it back with
the contents it had. blob_db's recovery reasons about erases that have
happened — compaction erases the scratch block to retire a sealed image — so
the backend asks for the durable erase, at one flash erase per call, which is
what the raw partition charges too.

**Atomic replace** (`CONFIG_BLOB_DB_UBI_ATOMIC_REPLACE`, on by default).
`blob_db_store_replace()` — "this block now holds exactly this image" — maps
onto `ubi_leb_change()`, which leaves the old contents or the new ones across
a power loss. blob_db then compacts a bucket in that one call instead of the
scratch-sector protocol (one erase instead of five), which pays off in
workloads that compact often (`app_cbor_persondb/RESULTS.md`), and it is what
lets `blob_db_maintain()` take the erase out of the call (see Maintenance
below). The replaced block is only queued for reclaim, so its old bytes stay on flash, and UBI
stands it back up at attach if the newest copy fails the checksum
`ubi_leb_change()` sealed it with. Nothing may therefore be written in place
over a replaced block: `blob_db_erase_all()`, which otherwise invalidates a
bucket by zeroing its magic, replaces the bucket with the zeroed header
instead. Every other in-place write is an append past what was replaced, which
the checksum does not cover.

Turning the option on for an existing store is safe: a store compacted
through the scratch sector is read the same way, and mount still recovers a
compaction that protocol left half done. `tests/lib/blob_db/src/power_cut.c`
cuts the power before every byte a compaction writes, inside
`ubi_leb_change()` on the default and inside the scratch protocol in
`lib.blob_db.ubi.scratch_compaction`.

Known shortcomings:

- **Turning it off again is not safe.** Without the option `erase_all` zeroes
  each bucket's magic in place. On a bucket last written by
  `ubi_leb_change()` that breaks the checksum the block was sealed with, and
  if the block it replaced has not been reclaimed yet, the next attach stands
  that older copy back up, with the blobs `erase_all` deleted. A build that
  disables the option has to format the store first.
- **`erase_all` costs a block per formatted bucket.** Each formatted bucket is
  replaced, not written four bytes into: a UBI header and the zeroed bucket
  header, on a fresh block, with the old block owed an erase. The call
  erases nothing itself while UBI has erased blocks to hand, and pays one
  erase per bucket once it has none. On `native_sim`, with 200 of 2 038
  buckets formatted, the call wrote 13.8 KB with no erase and left about 200
  blocks to reclaim; without the option it wrote 1.2 KB with 2 erases (the
  root bucket and a master) and left none. The function's job is to be the
  fast wipe, so this grows the wrong way with the store.
- **Erases move rather than vanish.** A replaced block is erased when a later
  write finds no free block, inside that write — blob_db does not run
  `UBI_MAINTENANCE_RECLAIM`. A compaction's one erase can therefore land on
  an unrelated later `update`.
- **Old contents outlive the replace.** The replaced block stays readable from
  raw flash until it is reclaimed. Neither path scrubs: a delete only appends
  a tombstone and `erase_all` only invalidates headers, so deleted payloads
  stay on flash until compaction either way; atomic replace only lengthens
  that window.
- **Untested crash points.** `power_cut.c` cuts the power once, during the
  compacting update. A second cut during the recovery that follows, and a
  cut during the deferred reclaim erase, are not exercised.

The first two have one candidate fix: a wipe counter in the master, stamped
into each bucket header at format, with a bucket whose counter is older read
as unformatted. `erase_all` then becomes one master write and the root
rebind, never writes into a bucket on either backend, and on UBI may unmap
the stale buckets so reclaim takes their erases — safe there, because a
block an attach maps back carries the old counter. It is an on-flash format
change (a major bump: an older build would read stale buckets as live) and is
listed in §7 (item 4).

**Volume.** A volume named `blobdb`, created on first mount from the device's
free LEBs less four spares (`BLOB_DB_UBI_SPARE_LEBS`), and found again by
name (`ubi_volume_find()`) afterwards. Its LEB count is read back from UBI
rather than re-derived, so it is identical on every boot — the contract's
geometry-stability requirement. The spares give relocation a block to move
onto and absorb blocks retired after a failed write, so neither turns into
`-ENOSPC` once every LEB is mapped.

**Geometry overhead.** Every LEB is smaller than its physical block by UBI's
two block headers, and UBI holds a few blocks back for its volume table, on
top of blob_db's four spares. Both are properties of the zephyr-ubi release
and its on-flash format; the exact figures are in its documentation.

The shrunken block is not cosmetic: a payload cap tuned for a 4096 B block can
become unreachable under UBI, and mount then refuses with `-ENOTSUP`. The
`LARGE_PAYLOADS` + UBI pair on 4 KB geometry is one such case, worked through
in `tests/lib/blob_db/testcase.yaml`.

**Authenticated metadata.** UBI seals its headers and volume table with
AES-CMAC under keys derived (HKDF-SHA256) from a PSA key handle, so the
backend selects `PSA_CRYPTO` (Mbed TLS, or TF-M where the build has it).
The key handle is acquired by the blob_db core, not by this backend
(`lib/blob_db/blob_db_protect.c`), once per open of the store, and handed to
UBI at attach: the same handle keys blob_db's own protection
(`CONFIG_BLOB_DB_PROTECT`), under separate HKDF salts and labels, so one
provisioned key covers both layers. `CONFIG_BLOB_DB_KEY` picks where it comes
from:

- `BLOB_DB_KEY_BUILTIN` (default) — a fixed key compiled into blob_db.
  The MAC then catches damage, not tampering: anyone can re-seal a forged
  header. It matches what the previous, unauthenticated UBI backend offered,
  and its bytes are the ones this backend imported before keying moved to
  the core, so existing devices still attach.
- `BLOB_DB_KEY_APP` — the application defines `blob_db_ikm_key()`
  (`<app/lib/blob_db_security.h>`) and returns a per-device key it
  provisioned. `BLOB_DB_UBI_KEY_APP` and `blob_db_ubi_ikm_key()` are kept,
  deprecated, for one release: the option makes `BLOB_DB_KEY_APP` the
  default, and a weak `blob_db_ikm_key()` calls the old hook.

UBI's events (a corrupt or tampered header, corrupt data) reach the
application through `blob_db_event()` with layer `BLOB_DB_EVENT_UBI`, beside
blob_db's own.

UBI also consults a state callback at attach and every
`CONFIG_UBI_STATE_CHECK_INTERVAL` writes, the place for rollback detection.
blob_db forwards it to `blob_db_ubi_state_check()`, whose weak default trusts
every device; an application with a trusted store (PSA ITS, a monotonic
counter) overrides it. A refusal fails the mount, or every later write, with
`-EROFS`. Application data is authenticated, and encrypted, only by blob_db's
own `CONFIG_BLOB_DB_PROTECT` (`doc/proposals/2026-10-15-blob-db-protection.md`):
UBI's MAC covers UBI's metadata, and blob_db does not rely on it.

**Maintenance.** zephyr-ubi has no background thread. A block it no longer
needs — the old copy `ubi_leb_change()` replaced, or one a device format left
blank — waits for `UBI_MAINTENANCE_RECLAIM`; a write that finds no erased
block free erases one of those itself, inline. Keeping erases out of blob_db's
calls is therefore a matter of reclaiming ahead of them:

| erase | where it happens | deferred by |
|---|---|---|
| bucket replace (compaction, master write, bucket format) | `ubi_leb_change()` takes a free block; the old one waits | `CONFIG_BLOB_DB_UBI_ATOMIC_REPLACE` (default y). Off, each is a `ubi_leb_erase()`, which erases at once |
| refilling the free pool | inline, in the write that finds it empty | `blob_db_maintain()`: one `RECLAIM` per step |
| wear levelling | `CONFIG_BLOB_DB_UBI_RELOCATE_BUDGET` moves after each replace | budget 0, and `blob_db_maintain()` runs `RELOCATE` once nothing is left to reclaim |

With atomic replace, budget 0 and `blob_db_maintain()` run while the system
is idle, no blob_db call erases until the free pool runs dry. Once every bucket
has been written the pool is the volume's spares,
`CONFIG_BLOB_DB_UBI_SPARE_LEBS` (default 4): that many replaces between idle
periods are erase-free, and the next one erases inline. A `blob_db_store_erase()`
is left only in `blob_db_format()` and in mount's recovery of a compaction torn
under the scratch-sector protocol.

`blob_db_maintain()` runs on the caller's thread, or on a work queue the
application names through `blob_db_maint_start()` (`CONFIG_BLOB_DB_MAINT_WORK`).
blob_db kicks that helper whenever a replace leaves a block waiting; the
helper takes one step per run and resubmits itself while work is left. When the
helper is on, `RELOCATE_BUDGET` defaults to 0.

Two operations stay outside `blob_db_maintain()`:

- `UBI_MAINTENANCE_REPAIR` runs to completion at every mount, which restores a
  degraded volume table and gives retired blocks another chance;
- `UBI_MAINTENANCE_DISCARD` is never run by blob_db. Blocks UBI keeps as
  `CORRUPT` (damage behind a valid erase-counter header) are reported at mount
  but kept: they may hold the only copy of something. UBI refuses to attach
  once they reach 1/20 of the device, so the application decides when to give
  them up, through `blob_db_ubi_maintenance(UBI_MAINTENANCE_DISCARD, …)`.
  `blob_db_ubi_device_info()` reports how many there are, with the free and
  reclaimable counts.

**Runtime cost.** The LEB→PEB indirection adds a small, fixed cost per flash
access and nothing per byte, so transaction-heavy paths pay most; the sector
erase that dominates writes is unchanged. The larger cost is footprint:
zephyr-ubi itself, PSA Crypto (whose AES tables Mbed TLS builds in RAM unless
`CONFIG_MBEDTLS_AES_ROM_TABLES` is set) and the heap UBI takes. The CMAC runs
only when a block header is written or verified — attach, an erase, a block's
first write — never on an ordinary read. Measured figures for the nRF5340-DK
are in `app_perf_blob_db/RESULTS.md` and `app_cbor_persondb/RESULTS.md`.

**Per-board configuration.** zephyr-ubi takes its handle, a scratch buffer
and per-erase-block bookkeeping from the system heap at attach, and a second
handle and scratch buffer during a format. `CONFIG_BLOB_DB_UBI_HEAP_SIZE`
reserves that. Its default sizes the per-block part as if the storage
partition were made of 4 KB erase blocks, the smallest NOR geometry, so a new
board needs no setting to work; a board with larger blocks may lower it, as
the DK board files do. Too little shows up as `-ENOMEM` from
`blob_db_mount()`, not at build time.

## 4. Cross-backend mounting

The two layouts are incompatible (`doc/layers/l0_flash.md` §4). What happens
when a build meets the other one is **asymmetric**: both directions refuse and
write nothing, but only one says why. Both rows below were observed on
`native_sim` by formatting a store with one backend and booting `app` on the
other (the UBI row also with a store
written by the previous UBI backend, `wmilek/ubi`):

| Build | Meets | Result |
|---|---|---|
| UBI | a `flash_area` store, or one the previous UBI backend wrote | **Clean refusal.** `ubi_device_init()` finds no UBI device it can read and returns `-ENODEV`. The partition is not blank, so the backend refuses with `-ENOTSUP` and `blob_db_mount()` never proceeds. The partition is left byte-identical; `blob_db_format()` discards it deliberately. |
| `flash_area` | a UBI store | **Refusal as corruption.** Both master blocks classify as *corrupt*, and mount, which formats only a partition whose masters are both blank, returns `-EIO` with nothing written. The classification is the observed part; the refusal follows from it and was not re-measured. With `CONFIG_BLOB_DB_AUTOFORMAT_ON_CORRUPT=y` (default `n`; observed when it defaulted to `y`) the partition is formatted instead, destroying the UBI volume. |

zephyr-ubi answers `-ENODEV` for a blank partition and for one holding
someone else's bytes alike, and documents `-ENODEV` as the one error that may
be met with a format. The backend tells the two apart itself — mount formats
only a partition that reads erased end to end, a scan that runs only on that
error path — and passes the rest to `blob_db_format()`, which tells the backend
it is discarding the store (`blob_db_store_open(…, discard)`). Errors that say
nothing about what the partition holds (a flash or crypto failure, no heap, a
refused state check) are returned on either path. `tests/lib/blob_db/src/ubi.c`
covers both rows of that decision.

The second row happens because detection order works against us. A master is
classified by checking the frozen compatibility prefix's CRC *before* comparing
its magic (`l1_bucketlog.md` §3.1). UBI's block headers are not blob_db masters
and fail that CRC, so they never reach the magic comparison that would have
classified them `FOREIGN` — they land in `CORRUPT`, the branch that exists to
recover from bit rot and cannot tell bit rot from a different substrate.

So D1's rule — distinct on-flash magic, mismatched mount fails cleanly with
`-ENOTSUP` — holds on the *allocator* axis, where a foreign store still carries
a parseable prefix, but does not reach the *backend* axis the seam introduced:
there the refusal is `-EIO`, which reads as damage rather than as a store of
the other kind — or, with `CONFIG_BLOB_DB_AUTOFORMAT_ON_CORRUPT=y`, no
refusal at all. Switching an existing device between backends therefore still
means erasing the partition deliberately.

The candidate fix — a backend-id byte inside the frozen prefix, so a substrate
mismatch classifies `FOREIGN` and is never formatted — is an L1 format change
and is tracked as `doc/impl/l1_bucketlog.md` §13.7.

## 5. Kconfig

```
choice BLOB_DB_BACKEND                        # in lib/blob_db/Kconfig
    BLOB_DB_BACKEND_FLASH_AREA                # raw partition
    BLOB_DB_BACKEND_UBI      (default)        # selects UBI, PSA_CRYPTO
        BLOB_DB_UBI_KEY_APP          (n)          # deprecated: BLOB_DB_KEY_APP
        BLOB_DB_UBI_RELOCATE_BUDGET  (1; 0 with MAINT_WORK)  # wear-leveling moves per replace
        BLOB_DB_UBI_ATOMIC_REPLACE   (y)          # replace and compact by ubi_leb_change()
        BLOB_DB_UBI_SPARE_LEBS       (4)          # blocks outside the volume: the erase-free burst
    BLOB_DB_MAINT_WORK               (n)          # blob_db_maintain() on a work queue
    BLOB_DB_UBI_HEAP_SIZE                     # heap for UBI, from the partition size
choice BLOB_DB_KEY                            # UBI backend, or BLOB_DB_PROTECT
    BLOB_DB_KEY_BUILTIN      (default)        # fixed development key
    BLOB_DB_KEY_APP                           # blob_db_ikm_key()
```

`BLOB_DB` selects `FLASH` and `FLASH_MAP` for either provider;
`BLOB_DB_BACKEND_UBI` additionally selects `UBI` and `PSA_CRYPTO`. UBI's own
options (`CONFIG_UBI_*` — wear-leveling threshold, verify-on-read, header
invalidation before erase, …) keep zephyr-ubi's defaults (§3).

## 6. Coverage

- `tests/lib/blob_db` runs its suite on both backends: three scenarios pin
  `flash_area` (raw-offset fault injection), and `lib.blob_db.ubi` runs the
  shipped default with those cases skipping themselves. Its `blob_db_ubi`
  suite covers the backend's own decisions (§4), and
  `lib.blob_db.ubi.app_key` adds the application hooks: a wrong key refused
  with `-EBADMSG` and the store intact, a refused state check at mount and at
  run time. `lib.blob_db.ubi.scratch_compaction` keeps the scratch-sector
  compaction covered on UBI with atomic replace turned off, and
  `src/power_cut.c` cuts the power during a compaction on every scenario
  (§3).
- The `blob_db_maint` suite runs on every scenario: maintenance drains and
  changes nothing a reader sees, and two threads interleaving calls under the
  library lock lose nothing. `lib.blob_db.maint_work` and
  `lib.blob_db.ubi.maint_work` add the work-queue helper on each backend.
  On UBI, `test_compaction_defers_its_erase_to_maintain` checks with UBI's
  erase counters that a compaction erases nothing itself and that
  `blob_db_maintain()` pays exactly the erases it left.
- Every other suite (`blob_db_contract`, `kvdb`, `rootreg`) runs on the
  default, i.e. UBI.
- CI builds `app` on both backends on both targets, and `app_perf_blob_db` and
  `app_perf_l0` on the DK so the benchmark binaries cannot rot.
- `app_perf_l0` measures the `flash_area` provider directly — no blob_db in
  the image — sweeping transfer size and erase span. The cost model fitted
  from it (`app_perf_l0/tools/l0_timing.py`) converts the seam's I/O counters
  into predicted wall-clock, which is what makes a `native_sim` run at the
  target's geometry a statement about the target.

## 7. Open items

1. **Foreign substrate classifies as `CORRUPT`** — §4; tracked in
   `l1_bucketlog.md` §13.7.
2. **`blob_db_iostats` undercounts on UBI** — the counters instrument the
   blob_db→store seam, above UBI's own header reads (§1). Either document the
   figure as blob_db-level only (it is, today) or push accounting into the
   provider. This now costs more than an inaccurate ratio: the L0 timing model
   consumes those counters, so a predicted time for a UBI build is a lower
   bound by exactly the traffic they miss.
3. **`-Werror` in zephyr-ubi.** The module compiles its sources with its own
   warning set as errors (`cmake/warnings.cmake`), so a new warning from a
   Zephyr header on `main` fails the build there first.
4. **Atomic replace: `erase_all` and the off switch** — §3. `erase_all` costs a
   block per formatted bucket, and turning the option off on an existing store
   can bring deleted blobs back. Candidate fix: a wipe counter in the master
   and bucket headers, an L1 format change.
