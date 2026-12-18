# BaltaDB

<a href="https://github.com/wmilek/key_value_db/actions/workflows/build.yml?query=branch%3Amain">
  <img alt="Build" src="https://github.com/wmilek/key_value_db/actions/workflows/build.yml/badge.svg?branch=main">
</a>
<a href="https://github.com/wmilek/key_value_db/actions/workflows/docs.yml?query=branch%3Amain">
  <img alt="Documentation build" src="https://github.com/wmilek/key_value_db/actions/workflows/docs.yml/badge.svg?branch=main">
</a>
<a href="https://wmilek.github.io/key_value_db">
  <img alt="Documentation" src="https://img.shields.io/badge/documentation-3D578C?logo=sphinx&logoColor=white">
</a>
<a href="https://wmilek.github.io/key_value_db/doxygen">
  <img alt="API Documentation" src="https://img.shields.io/badge/API-documentation-3D578C?logo=c&logoColor=white">
</a>

**BaltaDB** is a **crash-safe, layered key-value storage stack for
[Zephyr][zephyr]**, running on raw flash partitions or on a wear-leveled UBI
volume. The name covers the whole stack; `blob_db`, `rootreg`, the containers,
`kvdb` and `blobfs` are its components.

At the bottom sits `blob_db`: a store of blobs addressed by a stable `uint64_t`
id, where every visible operation is atomic against power loss. On top of it,
containers turn those ids into data structures and `kvdb` exposes the familiar
string-key / byte-value API:

```c
#include <app/lib/blob_db.h>
#include <app/lib/rootreg.h>
#include <app/lib/kvdb.h>

blob_db_mount();                       /* once, at boot */
rootreg_init();

kvdb_t db;
kvdb_open(&db, "config", NULL);        /* named store; created on first open */

kvdb_set(&db, "wifi.ssid", "home", 4);

char ssid[32];
size_t len;
kvdb_get(&db, "wifi.ssid", ssid, sizeof(ssid), &len);
```

Nothing is cached across a reboot and nothing is rebuilt at mount: every
structure is reachable from a single well-known integer (id `1`), so re-opening
a store after power loss is one flash read, not an index rebuild. The design
rationale for that — and for everything else — is in [`doc/`](doc/); this file
is the map.

The repository is packaged as a **Zephyr module plus a set of workspace
applications** ([West T2 topology][west_t2]), so it can either bootstrap its own
workspace or be added to an existing one.

## Building an application

`kvdb` above suits a few settings or one flat map. An application with its own
data model — several collections, a format that changes across firmware
versions, other applications on the same partition — should not be a set of
`kvdb` instances. BaltaDB does not enforce a model, but recommends:

1. **An access interface** that operates on the data model, the application's
   own L3; the application logic calls it and nothing below. i-nodes, hash keys
   and the like stay below it.
2. **One root registry item** per application: the superblock, which
   references every persistent object in use. Registry space is very limited,
   so one structure describes a whole usage or subsystem; independent ones in
   the same image, such as persondb and a certificate store, each get their
   own.
3. **CBOR**, if the rest of the system already uses it.
4. **A superblock ready for upgrade and downgrade**: at minimum a version field
   checked against the firmware; in more advanced cases, a way to add
   containers for an old → new upgrade.
5. **No start after a downgrade**: an old firmware does not start a data model
   newer than it.

[`doc/application_model.md`](doc/application_model.md) has the details and
further recommendations (a table directory with required / preserve / derived
tables). [`app_cbor_persondb/`](app_cbor_persondb) is the worked example.

[zephyr]: https://github.com/zephyrproject-rtos/zephyr
[west_t2]: https://docs.zephyrproject.org/latest/develop/west/workspaces.html#west-t2

## The stack

```
┌──────────────────────────────────────────────────────────────────────┐
│  L3  Access interfaces      kvdb · blobfs · settings-registry        │  enable interface(s)
│      what the firmware calls: keys, paths, records                   │
├──────────────────────────────────────────────────────────────────────┤
│  L2  Containers             seq · kvlist · kvhash · kvtree           │  choose backing container(s)
│      data structures wired out of i-nodes                            │
├──────────────────────────────────────────────────────────────────────┤
│  L1½ Root registry          owner of id = 1; key → structure root    │  tiny, always simple
│      where clients persist "where is my structure"                   │
├──────────────────────────────────────────────────────────────────────┤
│  L1  i-node allocation      blob_db: stable u64 id → blob            │  the always-present core
│      crash-atomic alloc_id/update/get/delete by id                   │
├──────────────────────────────────────────────────────────────────────┤
│  L0  Flash translation      UBI volume (default) · flash_area        │  swappable provider
│      erase blocks, alignment, (wear/bad blocks in FTL form)          │
└──────────────────────────────────────────────────────────────────────┘
```

Dependencies point strictly downward across narrow contracts:

```
L3 ──map_ops / seq_ops──► L2 ──blob_db API──► L1 ──blob_db_store──► L0
```

## Status

Contracts for L0–L3 are specified in `doc/layers/`; the code has landed
bottom-up. Modules marked *skeleton* are build-wired and Kconfig-gated
(`default n`) but not yet implemented.

| Layer | Module | Kconfig | State | Tests |
|---|---|---|---|---|
| L0 | UBI volume (wear-leveled) | `BLOB_DB_BACKEND_UBI` | implemented (**default**) | `tests/lib/blob_db` (`.ubi`, `.ubi.app_key` scenarios) + every other L1–L3 suite |
| L0 | raw partition (`flash_area`) | `BLOB_DB_BACKEND_FLASH_AREA` | implemented | `tests/lib/blob_db` (3 pinned scenarios) |
| L1 | `blob_db` | `BLOB_DB` | implemented | `tests/lib/blob_db`, `tests/lib/blob_db_contract` |
| L1 | large payloads (segmented objects) | `BLOB_DB_LARGE_PAYLOADS` | implemented (opt-in, `default n`) | `tests/lib/blob_db` (`.large_payloads`, with crash injection) |
| L1 | RAM slot index (id → newest slot) | `BLOB_DB_SLOT_INDEX` | implemented (opt-in, `default n`) | `tests/lib/blob_db` (`.slot_index*`), `tests/lib/{containers,kvdb,blobfs}` (`.slot_index`), every answer cross-checked against the walk |
| L1½ | `rootreg` | `BLOB_ROOTREG` | implemented | `tests/lib/rootreg` |
| L2 | `kvhash` (Map, O(1)) | `BLOB_CONTAINER_KVHASH` | implemented | via `tests/lib/kvdb` |
| L2 | `kvlist` · `kvtree` · `seq` | `BLOB_CONTAINER_*` | skeleton | — |
| L2 | shared intent helper | `BLOB_CONTAINERS_INTENT` | skeleton | — |
| L3 | `kvdb` | `BLOBDB_KVDB` | implemented (kvhash backend) | `tests/lib/kvdb` |
| L3 | `blobfs` | `BLOBDB_BLOBFS` | implemented (directories; rename within one) | `tests/lib/blobfs` |

`blobfs` registers with Zephyr's virtual file system when
`CONFIG_BLOBFS_FS_INTEROP=y`, so the stack is reachable through the ordinary
`fs_*` API — and through everything layered on it, the file system shell and
MCUmgr's `fs_mgmt` group included:

```c
static struct fs_mount_t mnt = { .type = BLOBFS_FS_TYPE, .mnt_point = "/blob" };

fs_mount(&mnt);                                            /* brings the stack up */
fs_open(&file, "/blob/wifi.ssid", FS_O_CREATE | FS_O_RDWR);
```

Its test suite runs Zephyr's own filesystem conformance bodies
(`tests/subsys/fs/common`) unmodified against a blobfs mount. Directories
nest (`mkdir`, `readdir` through the Map shape's `next`, `unlink` of an empty
one); `rename` stays within one directory (`-EXDEV` across), `statvfs`
reports `-ENOTSUP`, and `CONFIG_BLOB_DB_MAX_PAYLOAD_LEN` caps file size until
chunked bodies land.

`tests/lib/blob_db_contract` is the acceptance suite for the *model container
map* (`model_container_map`) of `doc/layers/l1_model_container.md`: an
unoptimized reference key/value structure built purely on the L1 contract,
with crash injection at every mutation step. It is the proof that the
`blob_db` contract is sufficient to carry the layers above. The same suite
drives the *model container list* (`model_container_list`,
`doc/layers/l1_model_container_list.md`), a doubly linked list whose inserts
and removes each write two existing i-nodes under one commit.

## Getting started

You need a working Zephyr development environment — follow the official
[Zephyr Getting Started Guide][getting_started] first.

[getting_started]: https://docs.zephyrproject.org/latest/getting_started/index.html

### Initialize a workspace

```shell
# initialize my-workspace for BaltaDB (main branch)
west init -m https://github.com/wmilek/key_value_db --mr main my-workspace
cd my-workspace
west update
```

`west update` clones Zephyr (only the modules this repo needs — see the
`name-allowlist` in [`west.yml`](west.yml)), Mbed TLS for PSA Crypto, and the
[zephyr-ubi][ubi] flash virtualization layer.

[ubi]: https://github.com/kamil-kielbasa/zephyr-ubi

### Build and run

From the workspace top directory:

```shell
# the blob_db demo, on the host simulator
west build -b native_sim key_value_db/app

# ...or on hardware
west build -b nrf5340dk/nrf5340/cpuapp key_value_db/app
west flash
```

`native_sim` binaries take a backing file for the simulated flash, so state
survives a restart the same way it does on a device:

```shell
./build/zephyr/zephyr.exe --flash=/tmp/blob.bin   # run again: the counter advances
```

Always pass `--flash=`, and give each app its own file. Every `native_sim`
binary here defaults to the same `./flash.bin`, and `app_cbor_persondb` writes
it in the DK's 64 KB-sector geometry that the other builds cannot read — a
store written by one app and then opened by another fails to mount.

The storage stack is exercised on two targets: `native_sim` (simulated flash,
where the test suites run) and `nrf5340dk/nrf5340/cpuapp`, whose
`storage_partition` sits on the on-board MX25R64 QSPI NOR — both are built by
CI. The `custom_plank` board and the `nucleo_f302r8` overlay come from the
example-application scaffolding. A debug configuration is available with
`-DEXTRA_CONF_FILE=debug.conf`.

#### Storage backend

`blob_db` stores blobs on a **wear-leveled UBI volume by default**. The builds
above get it with no extra flags. To opt out and store directly on the raw
partition — faster, but no wear leveling and no bad-block handling:

```shell
west build -b native_sim key_value_db/app -- -DCONFIG_BLOB_DB_BACKEND_FLASH_AREA=y
```

Two things to know before switching a real device:

- UBI takes its bookkeeping from the heap, which
  `CONFIG_BLOB_DB_UBI_HEAP_SIZE` reserves from the partition size
  assuming 4 KB blocks. A board with larger blocks may lower it.
- UBI authenticates its metadata with a key from PSA Crypto. The default is a
  fixed development key that detects damage but not tampering; a product
  provisions its own (`CONFIG_BLOB_DB_KEY_APP`, see
  [`blob_db_security.h`](include/app/lib/blob_db_security.h)). UBI does not
  protect the data itself; `CONFIG_BLOB_DB_PROTECT_*` does, on either backend.
- A UBI build refuses a partition holding anything but a UBI device it can
  read — a `flash_area` store, or one written by the UBI release used before
  zephyr-ubi v0.1.0 — with `-ENOTSUP`, and leaves it untouched;
  `blob_db_format()` discards it.
- The two layouts are **not interchangeable**. Mount refuses the wrong one
  without writing to it — `-ENOTSUP` from a UBI build, `-EIO` from a
  `flash_area` build, which cannot tell a UBI store from a corrupt one (with
  `CONFIG_BLOB_DB_AUTOFORMAT_ON_CORRUPT=y` it erases it instead). Erase the
  partition deliberately when switching. The measured behavior in both
  directions is in [`doc/impl/l0_backends.md`](doc/impl/l0_backends.md) §4.

### Test

The ztest suites all run on `native_sim`:

```shell
west twister -T key_value_db -p native_sim -v --inline-logs   # tests + samples + app builds
west twister -T key_value_db/tests -p native_sim              # tests only
west twister -T key_value_db/samples -p native_sim            # samples only
```

The samples are not only built but *run*: each one's console narration is
checked against the output it documents, so a sample cannot drift from the API
it demonstrates.

This is what CI runs ([`build.yml`](.github/workflows/build.yml)), plus an
app build on the non-default `flash_area` backend. At the merge gate it also
cross-builds for ARM: the demo on both storage backends and with `kvdb`
enabled, `samples/kvhash`, `app_perf_blob_db`, `app_diag`, and `app_cbor_persondb` in both of its
frontends — so the binaries that produce the hardware numbers cannot rot
between runs on real hardware.

## Samples

Start here if you are learning the API. Each sample in [`samples/`](samples) is
the smallest complete program that uses **one** API, narrating every call and
its return code on the console — no timing loops, no parameter sweeps, nothing
between you and the calls.

| Sample | Demonstrates |
|---|---|
| [`samples/kvhash/`](samples/kvhash) | the L2 Map shape (`kvhash_map_ops`): create / get / set / del over a persistent hash map, where its root id comes from, and the errors worth handling (`-ENOMEM` sizing, `-ENOENT`, the one-payload-per-bucket `-ENOSPC`) |

```shell
west build -p always -b native_sim samples/kvhash
./build/zephyr/zephyr.exe --flash=kvhash.bin --flash_erase
```

## Applications

Each application is a standalone Zephyr app. Unlike the samples, these exist to
*measure* and to *probe*: the measuring ones print their timings over the
console and keep hardware-measured reference numbers in a `RESULTS.md` next to
the source.

| Application | What it does | Reference results |
|---|---|---|
| [`app/`](app) | `blob_db` demo: a boot counter persisted at the root id, wiped with `blob_db_erase_all()` every 5th boot | — |
| [`app_perf_blob_db/`](app_perf_blob_db) | raw `blob_db` benchmark: list insert / read / update, large-object read / pread / pwrite, steady-state churn with compaction, and mount at several fill levels | [`RESULTS.md`](app_perf_blob_db/RESULTS.md) |
| [`app_perf_l0/`](app_perf_l0) | **L0 cost model**: raw `flash_area` timing, swept over transfer size and erase size as a matrix of µs/op, KiB/s and marginal cost — so whether the relationship is linear is read off, not assumed. Its output feeds a timing model that turns any `native_sim` run's I/O counters into predicted hardware wall-clock, and can be checked against the part's datasheet | [`RESULTS.md`](app_perf_l0/RESULTS.md) |
| [`app_perf_mc/`](app_perf_mc) | model-container benchmark (map and list) — the price of the full crash-safe mutation discipline | [`RESULTS.md`](app_perf_mc/RESULTS.md) |
| [`app_perf_kvdb/`](app_perf_kvdb) | `kvdb` demo + benchmark with **cross-reboot verification**: every value is predicted from a stored generation counter, so a rerun proves the previous run survived — and an interrupted run is detected and proven atomic. Also times kvhash's `count` and a full `next` walk, and proves the walk returns exactly the predicted set | [`RESULTS.md`](app_perf_kvdb/RESULTS.md) |
| [`app_cbor_persondb/`](app_cbor_persondb) | a CBOR person/credential database — 10 000 people over the L2 Map shape, with the access decision, crash safety and capacity planning a real product needs. Both a **worked example** of building on this stack and a **probe** of it | [`RESULTS.md`](app_cbor_persondb/RESULTS.md) |
| [`app_footprint/`](app_footprint) | **FLASH footprint**: a Zephyr image on the nRF5340-DK grown one layer at a time by each layer's own Kconfig symbol (flash driver, UBI, blob_db, rootreg, kvhash, logring, kvdb, blobfs), Kconfig toggles as deltas, and `app_cbor_persondb` as the finished app; every byte attributed from the linker map by `footprint.py` | [`RESULTS.md`](app_footprint/RESULTS.md) |
| [`app_diag/`](app_diag) | **diagnostics shell**: an app that only exposes the library and Zephyr shell commands (`blob_db`, `flash`, `kernel`, `device`) and mounts nothing on its own: `blob_db mount` and `blob_db format yes` (`CONFIG_BLOB_DB_SHELL_ADMIN`) do it when asked. On `native_sim` the store's flash is a partition image (`--kvdb=<file>`), so the same build inspects images offline. First step of [`doc/proposals/2026-11-02-kvdb-tools.md`](doc/proposals/2026-11-02-kvdb-tools.md) | — |

`app_perf_l0` is the one to reach for when a change moves flash traffic and
there is no board on the desk. It is the only app here that links none of the
stack — it measures `flash_area` itself — and the model fitted from one board
run turns the operation counters every other benchmark already prints into
predicted seconds on that board. A `native_sim` run carrying the target's
geometry reproduces the hardware's counters exactly (`app_perf_l0/RESULTS.md`
§2), which is what makes the prediction meaningful rather than arithmetic.

`app_perf_kvdb` is the one to reach for when validating power-loss behavior on
real hardware: cut power during its modify phase and the next boot classifies
the torn state, verifies that every key holds *one* of the two allowed values,
and heals.

`app_cbor_persondb` is the one to read before building something real on this
stack. Its [`README.md`](app_cbor_persondb/README.md) is fourteen practices,
each naming the failure it prevents and pointing at the code that applies it;
[`DESIGN.md`](app_cbor_persondb/DESIGN.md) carries the decisions behind them.
It ships a CI-sized configuration alongside the headline one, so the
fill → verify → mutate → re-verify cycle stays regression-tested even though a
10 000-person fill takes hours on real hardware.

## Configuration

Everything above L1 is à la carte: every module has its own Kconfig symbol,
disabled means zero flash and RAM, and selection flows downward — an L3
interface `select`s the container it needs, containers depend on `BLOB_DB`, and
`BLOB_DB` selects `FLASH`, `FLASH_MAP` and `CRC`. Invalid combinations are
unrepresentable.

| Use case | Enable | Image contains |
|---|---|---|
| String key/value store | `CONFIG_BLOBDB_KVDB=y` | blob_db + rootreg + kvhash + kvdb |
| Files, through Zephyr's `fs_*` API | `CONFIG_BLOBDB_BLOBFS=y` `CONFIG_BLOBFS_FS_INTEROP=y` | + blobfs and its VFS driver |
| Ids and blobs only, no containers | `CONFIG_BLOB_DB=y` | blob_db |
| Raw partition instead of UBI | `+ CONFIG_BLOB_DB_BACKEND_FLASH_AREA=y` | drops the UBI volume backend |
| Objects larger than one flash sector | `+ CONFIG_BLOB_DB_LARGE_PAYLOADS=y` | + segmented objects and partial access |
| Data authenticated on flash | `+ CONFIG_BLOB_DB_PROTECT_AUTH=y` | + AES-CMAC per slot and on metadata, via PSA Crypto |
| Data encrypted and authenticated on flash | `+ CONFIG_BLOB_DB_PROTECT_AEAD=y` | + AES-CCM per slot, AES-CMAC on metadata, via PSA Crypto |

Frequently adjusted options (see the module `Kconfig` files for the rest):

| Option | Meaning |
|---|---|
| `CONFIG_BLOB_DB_PARTITION_LABEL` | fixed-partition label to store blobs in (default `storage`) |
| `CONFIG_BLOB_DB_KEY_APP` | the key UBI's metadata MAC and `CONFIG_BLOB_DB_PROTECT_*` derive from comes from the application (`blob_db_ikm_key()`), not the built-in development key, which is not secret |
| `CONFIG_BLOB_DB_PROTECT_TAG_16` | 16-byte slot tags instead of 8 (protected stores) |
| `CONFIG_BLOB_DB_UBI_HEAP_SIZE` | heap reserved for UBI's bookkeeping; defaults from the partition size (UBI backend) |
| `CONFIG_BLOB_DB_AUTOFORMAT_ON_CORRUPT` | when no master is usable and the partition is not blank, erase it and start empty instead of returning `-EIO` (default `n`; destroys every blob) |
| `CONFIG_BLOB_DB_MAX_PAYLOAD_LEN` | largest blob payload; also caps the kvhash bucket directory |
| `CONFIG_BLOB_DB_SECTOR_BUF_SIZE` | upper bound on supported flash sector size (64 KB for mx25r64) |
| `CONFIG_ROOTREG_MAX_ROOTS` | how many structure roots the registry can hold |
| `CONFIG_BLOB_DB_IOSTATS` | count flash operations and bytes at the storage seam; for benchmarks and regression guards, off in production |

### Large payloads

Partial access — `blob_db_size()`, `blob_db_read()` and `blob_db_write()`, so an
object larger than available RAM is still usable — is always available. What is
bounded by default is the object itself: a payload must fit one slot, so it is
capped by `CONFIG_BLOB_DB_MAX_PAYLOAD_LEN`.

`CONFIG_BLOB_DB_LARGE_PAYLOADS=y` lifts that cap. An object too big for one slot
is stored as segment slots plus an index slot at the object's own id, written
last so the object appears atomically. Enabling it bumps the on-flash format
major, so a build without the option refuses such a store rather than misreading
an index record as data.

| Option | Meaning |
|---|---|
| `CONFIG_BLOB_DB_MAX_OBJECT_LEN` | largest object `update()` accepts (default 128 KB); mount refuses a build whose geometry cannot reach it |
| `CONFIG_BLOB_DB_MAX_SEGMENTS` | segments per object (default 128) — this is the RAM knob: two id tables at 8 B per segment, so 16 B each |
| `CONFIG_BLOB_DB_SEGMENT_LEN` | segment size; `0` derives it from the geometry |

## Documentation

Design documents live in [`doc/`](doc) and are split by intent: `doc/layers/`
holds **contracts** — everything an upper layer may rely on — while `doc/impl/`
holds **implementation designs**, which are feasibility proofs of those
contracts and must never be depended on from above.

| Document | Contents |
|---|---|
| [`doc/architecture.md`](doc/architecture.md) | the stack: layers, boundaries, composition model |
| [`doc/principles.md`](doc/principles.md) | binding design principles (P1–P8) for every layer |
| [`doc/layers/l0_flash.md`](doc/layers/l0_flash.md) | L0 — flash translation and the `blob_db_store` contract |
| [`doc/layers/l1_blob_db.md`](doc/layers/l1_blob_db.md) | L1 — `blob_db` contract & requirements |
| [`doc/layers/l1_model_container.md`](doc/layers/l1_model_container.md) | L1 — sufficiency proof + acceptance-test blueprint |
| [`doc/layers/l1_model_container_list.md`](doc/layers/l1_model_container_list.md) | L1 — second model container: doubly linked list, one commit + a repaired back link |
| [`doc/layers/l1_root_registry.md`](doc/layers/l1_root_registry.md) | L1½ — root registry: key → structure root |
| [`doc/layers/l2_containers.md`](doc/layers/l2_containers.md) | L2 — containers: seq, kvlist, kvhash, kvtree |
| [`doc/layers/l3_interfaces.md`](doc/layers/l3_interfaces.md) | L3 — access interfaces: kvdb, blobfs, settings |
| [`doc/application_model.md`](doc/application_model.md) | building an application on the stack: recommendations for its own data model |
| [`doc/impl/l1_bucketlog.md`](doc/impl/l1_bucketlog.md) | implementation design of the v1 bucket-log allocator |
| [`doc/impl/l0_backends.md`](doc/impl/l0_backends.md) | implementation design of the two L0 providers (`flash_area`, UBI) |
| [`doc/proposals/`](doc/proposals) | change proposals: analysis + design for a change spanning a contract and its implementation |
| [`doc/reviews/`](doc/reviews) | dated design-document reviews and their findings |

API reference lives in the public headers under
[`include/app/lib/`](include/app/lib) and is extracted by Doxygen.

**What the stack looks like from above** is documented separately, by the
application that hit it:
[`app_cbor_persondb/FINDINGS.md`](app_cbor_persondb/FINDINGS.md) is a register
of the stack's limitations as encountered while building a real dataset on it —
each entry with the measurement behind it, and marked `closed` rather than
deleted once `main` fixes it. It is the most direct answer to "what is
this stack still bad at".

### Building the documentation

```shell
cd doc
pip install -r requirements.txt
doxygen        # API docs   -> _build_doxygen/
make html      # design docs -> _build_sphinx/
```

Use the same Doxygen version as [CI](.github/workflows/docs.yml). Both outputs
are published together by the Documentation workflow.

## Repository layout

```
lib/
  blob_db/            L1  stable-id blob store (+ flash_area / UBI backends)
  rootreg/            L1½ root registry (owner of id = 1)
  containers/         L2  kvhash (+ seq / kvlist / kvtree / intent skeletons)
  kvdb/  blobfs/      L3  access interfaces (blobfs + its Zephyr VFS driver)
include/app/lib/      public headers — blob_db.h · rootreg.h · kvdb.h · blobfs.h
                      · blobfs_fs.h
                      · containers/{shape_map,shape_seq,kvhash}.h
samples/              API samples — smallest complete program per API (kvhash)
app/                  blob_db demo application
app_perf*/            benchmarks (+ hardware reference RESULTS.md)
                      app_perf_l0/ also carries the L0 timing model:
                      tools/l0_timing.py, models/, geometry/
app_cbor_persondb/    worked example & probe (README · DESIGN · FINDINGS · RESULTS)
app_footprint/        FLASH footprint by layer and Kconfig option (footprint.py)
app_diag/             diagnostics shell, on the device and on images (native_sim)
tests/lib/            ztest suites: blob_db · blob_db_contract · rootreg · kvdb
                      · blobfs
tests/support/        shared test shims (crash injection)
doc/                  design documents; Sphinx + Doxygen setup
boards/               out-of-tree boards
drivers/  dts/        out-of-tree drivers and devicetree bindings
scripts/              west extension and runner examples
```

The repository started from the [Zephyr example application][example_app] and
still carries its scaffolding — the `blink` and `example_sensor` drivers, the
`custom` library, the `custom_plank` board, and the custom west extension and
runner. They are unrelated to the storage stack and serve as working references
for out-of-tree Zephyr structure.

[example_app]: https://github.com/zephyrproject-rtos/example-application

## Zephyr version

The manifest tracks Zephyr `main`. The UBI layer is pinned to the
[zephyr-ubi][ubi] `v0.1.0` release, which targets Zephyr 4.4; the backend in
`lib/blob_db/blob_db_store_ubi.c` is written against that release's API and
on-flash format.

## License

Apache-2.0 — see [LICENSE](LICENSE).
