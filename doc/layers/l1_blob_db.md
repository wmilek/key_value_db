# L1 — `blob_db`: Stable-ID Blob Store — Contract & Requirements

Status: v4 (reserved root id, D7) · **Contract specification** — implementation-agnostic; everything
upper layers may rely on (P6) is in this document and nothing more.
· Part of the stack in `doc/architecture.md` · Governed by `doc/principles.md`
· Lower boundary: `doc/layers/l0_flash.md` · Consumed by: `doc/layers/l2_containers.md`
· Implementation design (feasibility, non-normative): `doc/impl/l1_bucketlog.md`

---

## 1. Scope

One Zephyr library module: **`lib/blob_db`** — an embedded **blob store with
stable identifiers** on top of the `flash_area` interface.

### What it is

`blob_db` stores opaque, variable-length **payloads** bound to **u64 ids**
obtained from the library (`alloc_id`). It does *not* know about strings,
keys, schemas, indexes, or queries. It promises one thing: **once content is
bound to an id, you can fetch it by that id** — across reboots, crashes, and
internal reorganization.

### What it isn't

Not a key-value store. Indexing (mapping user-meaningful keys to ids) is the
client's concern — see the container layer (`l2_containers.md`) and the model
container (`l1_model_container.md`).

```
┌──────────────────────────────────────────────────────────┐
│  Clients: containers, root registry, application         │
└──────────────────────────────────────────────────────────┘
              │   alloc_id / update / get / delete   (u64 id)
              ▼
┌──────────────────────────────────────────────────────────┐
│  blob_db  — stable u64 ids, never reused                 │
│             crash-atomic single operations               │
└──────────────────────────────────────────────────────────┘
              │   flash_area_*
              ▼
┌──────────────────────────────────────────────────────────┐
│  L0 provider (fixed partition today, FTL later)          │
└──────────────────────────────────────────────────────────┘
```

---

## 2. Stability contract

The load-bearing promise of the library — clients build on top of it, and may
rely on nothing beyond it.

| Property | Guarantee |
|---|---|
| **Id allocation** | `alloc_id` returns a u64 id never returned before in the lifetime of this DB — across all crashes — and strictly greater than every previously returned id. Allocation itself is a RAM operation, but it occasionally persists the id ceiling; when the store is not mounted or that write fails, it returns `BLOB_DB_INVALID_ID` (0), which never names a blob. |
| **Id lifecycle** | *allocated* (fresh from `alloc_id`, nothing on flash) → *bound* (first `update` writes content) → rebound (further `update`s) → *dead* (`delete`). After `delete` the id **ceases to exist**: `get`/`exists`/`delete` on it are defined (`-ENOENT`/false), but `update` on it is **undefined behavior** — a debug build may assert. Likewise UB: `update` on an id never allocated. |
| **Id stability** | A bound id refers to the same logical blob until `delete`d. `update` keeps the id; only the payload changes. |
| **Reorganization transparency** | Internal reorganization (garbage collection, compaction, moves) never changes an id. A blob you can `get` today is reachable by the same id afterwards. |
| **No reuse** | A dead id is never returned by `alloc_id` again. The next allocated id is strictly greater than every id ever seen. |
| **Atomicity of single operations** | Each `update`/`delete` is atomic with respect to crash: either it takes effect fully or it doesn't (on next mount). Partial writes are detected and discarded — never surfaced as data. |
| **No partial reads** | `get` either returns the complete payload that was committed at some point, or returns `-ENOENT`/`-EIO`. It never returns partial bytes from an in-flight write. |
| **Authenticity** (protected builds) | With `CONFIG_BLOB_DB_PROTECT`, `get` never returns bytes whose tag did not verify — bytes changed on flash, moved from another id, or taken from another store — and never reports `-ENOENT` for a blob in a bucket it cannot authenticate. Both answer `-EIO`. |

`-EIO` covers a flash I/O error, damage the implementation cannot recover
from, and — in a protected build — a failed authentication or a storage
region (a bucket) that was displaced or damaged. A client cannot and need not
tell these apart: in every case the blob is not available, and no other
blob's state is implied.

These together make ids usable as **persistent references** — foreign keys
for client-owned structures. What the contract means for a client — the call
ordering that makes multi-blob structures crash-safe, and which steps can
leave unreferenced blobs — is demonstrated operation by operation in
`doc/layers/l1_model_container.md` (the *model container*).

### Root convention

**Id = 1 is reserved and always present** (decision D7). Format — and
therefore the first mount of a virgin store — consumes id 1 internally and
binds it to an empty payload. After every successful `blob_db_mount()`:

- `blob_db_exists(1)` is `true`; `blob_db_get(1, …)` never returns `-ENOENT`
  (on a virgin store it yields the empty payload);
- `blob_db_alloc_id()` never returns 1;
- `blob_db_delete(1)` is **undefined behavior**: the root id stays live for
  the lifetime of the store.

The header exposes the constant as `BLOB_DB_ROOT_ID`.

```
First boot:  blob_db_mount()                     → id 1 bound, empty payload
             blob_db_update(1, root_payload, …)  ← the owner claims it
On mount:    blob_db_get(1, ...)                 ← always finds the root
```

One remembered integer bootstraps everything (P5), and no allocation step is
needed to obtain it — an empty payload at id 1 *is* the virgin state. The
only rule is that **exactly one component owns id = 1 in a given build**. A
minimal system may write id = 1 directly, as above. When the **root
registry** helper (`doc/layers/l1_root_registry.md`) is enabled — the
expected case in the full stack — the registry is that owner, and other
clients keep their roots in it under registry keys instead of competing for
id = 1.

---

## 3. Requirements

Any implementation of this contract must satisfy:

- **R1 — Steady-state RAM is O(1).** No per-blob RAM between calls, no
  caches, no mount-time index rebuild (P3).
- **R2 — `get` cost is independent of database size.** O(1) flash reads per
  lookup; no linear scan of the database.
- **R3 — Write operations are O(1) flash writes** amortized; occasional
  bounded maintenance (e.g. local garbage collection) is permitted, favoring
  reads over writes (P2).
- **R4 — Mount may read the whole partition** but must complete in bounded
  time and O(1) RAM; recovery after a crash is bounded and idempotent (P7).
- **R5 — Crash-safety per P7 must-tiers**: partial writes are never data;
  visible state flips atomically; internal residue is bounded and reclaimed
  by the implementation's own maintenance.
- **R6 — Scale target**: 100 000 blobs in an 8 MB partition; payload size cap
  is a Kconfig option; no structural limit other than partition size. The
  cap a geometry can sustain depends on the protection mode, which adds a tag
  and, when encrypting, a nonce to every stored payload: on 4 KB sectors
  2026 B unprotected, 2002 B authenticated, 1990 B encrypted (8-byte tags).
- **R7 — Transient buffers are stack-allocated and bounded** (≤ one erase
  sector; 4 KB target on `native_sim`).

---

## 4. Public API (`include/app/lib/blob_db.h`)

```c
#include <stdint.h>
#include <stddef.h>
#include <stdbool.h>

int      blob_db_mount(void);
int      blob_db_unmount(void);

/* The reserved root id — always live between mount and unmount (§2, D7).
 * Reference the macro, not the literal 1. */
#define BLOB_DB_ROOT_ID  ((uint64_t)1)

/* Allocate a fresh id: never returned before, strictly greater than every
 * previously returned id, across all remounts and crashes (contract §2).
 * Never returns BLOB_DB_ROOT_ID (= 1).
 * RAM operation; returns 0 when not mounted (0 is never a valid id). Clients
 * reserve ids before staging and name them in their intent; since an id is
 * never reissued, recovery may delete a named, never-bound id safely
 * (l1_model_container.md §4). */
uint64_t blob_db_alloc_id(void);

/* Bind (first write) or rebind (rewrite) the payload of an allocated id.
 * Returns -ENOSPC when out of space even after maintenance; -EINVAL if id
 * is 0 or was never allocated. UNDEFINED BEHAVIOR if id is dead (deleted):
 * the id no longer exists — a debug build may assert; release performs no
 * check. */
int      blob_db_update(uint64_t id, const void *payload, size_t len);

/* Defined on any id, dead or alive: -ENOENT / false when not bound. */
int      blob_db_get   (uint64_t id, void *out, size_t out_sz, size_t *out_len);
int      blob_db_delete(uint64_t id);
bool     blob_db_exists(uint64_t id);

size_t   blob_db_count(void);

/* Iterate all bound blobs; order unspecified. Intended for diagnostics and
 * fsck-like repair, not as a data path. Zephyr iterator convention: the
 * callback returns 0 to continue or non-zero to stop early — iterate
 * returns that value (0 if it ran to the end, or -EIO if it ran to the
 * end past a part of the store it could not read). The callback MUST NOT
 * mutate the store (alloc_id/update/delete): undefined behavior, a debug
 * build may assert. Supported pattern: collect ids in the callback,
 * mutate after iteration ends. */
typedef int (*blob_db_iter_cb_t)(uint64_t id,
                                  const void *payload, size_t len,
                                  void *user);
int      blob_db_iterate(blob_db_iter_cb_t cb, void *user);

/* Partial access. Reports and reads a payload without a buffer for the whole
 * of it, so a payload larger than available RAM is still usable. Defined for
 * every payload, inline or segmented; cost is independent of `offset`. A read
 * at or past the end succeeds with *out_read = 0, and one overlapping the end
 * is shortened — a short read, not an error. */
int      blob_db_size (uint64_t id, size_t *out_size);
int      blob_db_read (uint64_t id, size_t offset, void *out, size_t len,
                       size_t *out_read);

/* Overwrite part of a payload, extending it (zero-filling any gap) if the
 * range runs past the end. Atomic in the same sense as `update`. Touches only
 * the storage the range covers, so changing a few bytes of a large object does
 * not rewrite all of it. -EFBIG when growing an INLINE payload past a single
 * slot: promote it with get + update, which is cheap while it is still that
 * small. */
int      blob_db_write(uint64_t id, size_t offset, const void *buf, size_t len);

/* Format the partition (erase all blobs, reset the id counter to 1). For
 * factory reset / tests. */
int      blob_db_format(void);

/* ---- Batch operations (optional; CONFIG_BLOB_DB_MULTI, default off) -------
 * A batch is an UNORDERED SET of independent single operations (decision D6):
 * each element is individually atomic per §2 and carries its own result,
 * with NO atomicity across elements — a crash may leave any subset applied.
 * The caller's array is never reordered; result fields stay index-aligned.
 * Duplicate or conflicting ids within one batch are undefined behavior.
 * Each call returns the count of elements whose result is 0, or a negative
 * errno if the batch could not be processed at all (-ENODEV, -EINVAL). */

struct blob_db_read_req {
    uint64_t id;        /* in                                              */
    void    *out;       /* in: caller buffer                               */
    size_t   out_sz;    /* in                                              */
    size_t   out_len;   /* out: payload length (bytes written; or required */
                        /*      size when result == -ENOMEM)               */
    int      result;    /* out: 0 | -ENOENT | -ENOMEM | -EIO               */
};
int blob_db_multi_get   (struct blob_db_read_req *reqs, size_t n);

struct blob_db_write_req {
    uint64_t    id;      /* in                                             */
    const void *payload; /* in                                             */
    size_t      len;     /* in                                             */
    int         result;  /* out: 0 | -ENOSPC | -EINVAL  (dead id: UB, D3)  */
};
int blob_db_multi_update(struct blob_db_write_req *reqs, size_t n);

/* out_present[i] / results[i] correspond to ids[i]. */
int blob_db_multi_exists(const uint64_t *ids, bool *out_present, size_t n);
int blob_db_multi_delete(const uint64_t *ids, int  *results,     size_t n);
```

Errors: `-ENOENT`, `-ENOSPC`, `-ENOMEM`, `-EINVAL`, `-EIO`, `-ENODEV` (not
mounted), `-EALREADY` (double mount), `-ENOTSUP` (foreign on-flash format, or a
write to data this build cannot read).

**Mount never destroys a store it does not understand.** A partition whose
master sectors read as *erased* is virgin and is formatted. A partition
carrying a format this build cannot read — another version of this
allocator, a feature this build does not know, a store laid out for a larger
payload cap or another geometry, or a different allocator (§5.1) — yields `-ENOTSUP`
with nothing written; discarding it is the caller's decision, expressed by
calling `blob_db_format()`. Distinguishing the two is a property of the
on-flash format, not a heuristic: every version stamps a version-and-identity
record that any other version can parse and verify, and records what a reader
must understand in it. The v1 allocator's format is versioned by a major
number plus feature sets (`doc/impl/l1_bucketlog.md` §3.1), so a store gains
abilities without becoming unreadable to builds that do not use them. A store
formatted with a smaller payload cap is raised to the build's at mount rather
than refused, keeping its blobs (`doc/impl/l1_bucketlog.md` §3.1). Consequently a caller must treat mount failure as a real
outcome — the pre-v1 behaviour of silently reformatting anything unparseable
is gone.

**Concurrency contract:** every call holds one library-wide recursive
`k_mutex` for its whole duration, so calls may come from any thread and run
one at a time. The lock makes each call atomic, not a sequence of calls.
What client recovery relies on — at most one container mutation in flight
per database (`l1_model_container.md` §6) — is therefore still the caller's
to provide, as under v1: a mutation spanning several calls, and the shared
scratch buffers of the containers above, need the caller to serialize them.

**Maintenance:** `blob_db_maintain(budget, &result)` does up to `budget`
steps of the erases an implementation can do ahead of time — at most one
erase each — and reports whether any are left. What a step is belongs to the
implementation; the contract is that it changes nothing a reader sees, so an
application may run it whenever it has idle time, until nothing is left, to
keep those erases out of its real operations. It replaces `blob_db_prepare(n)`,
which left the caller to guess `n` and was called only by benchmarks.

**Planned extension** (specified, not yet part of the header): pread-style
partial access, implementable by any allocator — see decision D4 (§5.4).

---

## 5. Design decisions (contract-level, with rejected alternatives)

### 5.1 D1 — One interface, exchangeable allocators

The layer boundary is **only** the API (§4) plus the stability contract (§2).
The storage strategy behind it — v1's *bucket-log* (`doc/impl/l1_bucketlog.md`),
a future FAT-like or extent-based allocator — is an implementation selected at
build time:

```
choice BLOB_DB_ALLOCATOR
  BLOB_DB_ALLOC_BUCKETLOG   # v1
  BLOB_DB_ALLOC_FAT         # future
  BLOB_DB_ALLOC_EXTENT      # future
endchoice
```

**Swap policy:** on-flash formats are mutually incompatible; changing the
allocator means a reformat — all stored data is lost, code above L1 is
unaffected. Each allocator uses a distinct on-flash magic so a mismatched
mount fails cleanly with `-ENOTSUP`. Every allocator must uphold §2 and §3 in
full — in particular id monotonicity across crashes, which client recovery
(model container, root registry) is built on.

### 5.2 D2 — Payloads are mutable

An id is the stable name of a **logical** blob; `update` replaces content
under the same id. Consequence: a mutation that does not change the reference
graph collapses to a single atomic `update` (`l1_model_container.md` §3.4).

Rejected alternative: immutable blobs + a mutable root register (git/ZFS
model). It would buy one-live-version-per-id simplicity, create-only
atomicity, torn-free partial reads, and lock-free readers — but write
amplification lands on the most common operation (an in-place value change
becomes path-copy-to-root), and ids would name *versions*, not logical
objects, destroying the foreign-key property clients build on. Revisit if a
multi-chunk allocator with partial reads lands, or a concurrent v2 wants
lock-free readers.

### 5.3 D3 — No resurrection: writes to dead ids are UB

`delete` is final: the id ceases to exist. There are deliberately **no**
defined semantics for writing to a dead id (no "unbind/rebind" model). A
stale write is a client bug; the narrow contract lets debug builds assert on
it (fail-fast) without obligating release builds to pay an existence check.
Reads of dead ids stay defined (`-ENOENT`) because recovery and self-healing
legitimately probe stale ids.

### 5.4 D4 — Payload chunking lives at L1 (amended); pread is part of the API

**Amended.** D4 originally kept L1 payloads single-chunk and chained large data
at L2 (`seq` container). That is now reversed: **L1 chunks transparently** when
`BLOB_DB_LARGE_PAYLOADS` is enabled, and the partial-access pair this decision
reserved is part of §4 rather than a future extension.

The reversal was decided on **orphan reclaim**. Chunks written above L1 are
ordinary blobs carrying no mark of what they belong to, so a crash between
writing them and committing the index leaks blobs that no generic mechanism can
identify — only a client that remembers its own intent can, making
mark-and-sweep (`l1_model_container.md` §4) an obligation for every client that
stores a large value. Inside L1 each segment records its owner, so one
idempotent sweep that no client participates in reclaims after any crash, and
P7's "no permanent leak (must)" is structural. Secondary: chunks stay invisible
to `count`/`iterate`, and the mechanism is written once instead of per client.

The commit rule this decision already stated is unchanged and is what preserves
§2: a multi-chunk write commits by writing the id's index record **last**, so
"atomicity" and "no partial reads" hold with no new primitive — the single slot
append that makes a small write atomic makes a large one atomic.

L2 keeps what L1 cannot do: `logring` for bounded logs, and `seq` for *many*
separately replaced values addressed by index (`l2_containers.md` §4.1) —
neither is a way to store one large value.

Writes are no longer whole-blob only: `blob_db_write` touches just the storage
a range covers, so a small change to a large object costs O(chunk) rather than
O(object). That is what makes a filesystem viable on this layer — a four-byte
`blobfs_write` into a 256 KB file writes one segment, not the file.

The whole-object checksum a full `update` records is **not** maintained across a
partial write: recomputing it would mean reading the entire object, which is the
cost the operation exists to avoid. Every byte stays covered by its own slot's
CRC; a flag in the index record marks the whole-object value stale so a future
fsck can tell "not maintained" from "mismatch".

### 5.5 D5 — Iteration is read-only: mutation from the callback is UB

**Decision: mutating the store (`alloc_id`/`update`/`delete`) from inside a
`blob_db_iterate` callback is not allowed — it is undefined behavior.** A
debug build may assert; release performs no check. The supported pattern is
collect-then-mutate: gather ids in the callback, mutate after iteration ends.

Iteration is a diagnostics / fsck-like-repair facility, not a data path, and
those callers run at startup where RAM for collected work-lists is plentiful.
Rejected alternative — a mutation-tolerant iterator — was declined because it
taxes the *common* write path to subsidize the rare diagnostic one: the
iterator must survive compaction rewriting the sector under it (re-location
needs RAM ∝ visited items, against P3), or writes must be blocked/fixed-up
while iterating (`-EBUSY` coupling), and the promise would bind every future
allocator (D1) to iteration-stability. Same narrow-contract shape as D3.

### 5.6 D6 — Batch operations: allowed as optimization, never as transaction

Batch variants (`multi_get` / `multi_exists` / `multi_update` / `multi_delete`)
**may** be added as pure optimizations. Their semantics are fixed now so the
implementation room exists without contract growth:

> A batch is an **unordered set of independent single operations**: each
> element individually atomic per §2, per-element result codes, **no
> atomicity across elements** — a crash may leave any subset applied.
> Duplicate or conflicting ids within one batch: undefined behavior.

What this buys the implementation: freedom to service the batch in any order
for locality — visit each touched bucket once, or switch to a single full
pass when the batch is large (min(k, N) sector reads instead of k) — and,
for future table-based allocators (D1), coalescing of shared index-sector
reads. Primary consumers are the bulk workloads D5 creates: fsck-style
verification of collected id lists and mark-and-sweep existence checks. The
unordered-set semantics compose with the model container unchanged, because
the prepare and cleanup phases are order-independent by construction; the
commit remains a single `update` and is never batched.

The four entry points are defined in §4 (`multi_get` / `multi_update` /
`multi_exists` / `multi_delete`), behind `CONFIG_BLOB_DB_MULTI` so they cost
nothing when unused (P4). Their contract is fixed: unordered set, per-element
result, no cross-element atomicity, no reorder of the caller's array,
duplicate ids UB. Reads are the strongest beneficiary in the bucket-log
allocator; writes coalesce only for the rare ids that share a bucket (impl
notes: `doc/impl/l1_bucketlog.md`).

Rejected: an *atomic* multi-update (a transaction API). It would require an
internal journal with mount-time redo — the intent mechanism moved into the
library, made mandatory for all clients and binding every allocator (D1).
Multi-op atomicity remains client discipline per the model container.

### 5.7 D7 — Reserved root id: the library binds id = 1 at format

**Decision: id 1 is consumed and bound (to an empty payload) by format
itself; it is never returned by `alloc_id`, and `delete(1)` is UB.** Callers
get an unconditional anchor: `get(1)` / `exists(1)` / `update(1, …)` need no
pre-check and no bootstrap sequence, and "virgin store" is detected by id 1
holding an empty payload — a plain read, not an allocation race.

Rejected alternative: the client-bound convention (the very first `alloc_id`
after format returns 1 and the owner binds it). It required every id = 1
owner to run a bootstrap protocol whose failure mode was "store is not
virgin — refuse", and it depended on the id counter recovering to exactly 1
after a crash between the client's `alloc_id` and its bind — a property the
durable leading id ceiling (impl §13.1) deliberately does not provide, since
the persisted ceiling never lowers. Reserving the id in the library closes
that window structurally: there is no state in which id 1 is allocated but
unowned.

Consequences: `blob_db_count()` is 1 (not 0) after a fresh format — the root
blob counts. The concrete value of the first allocated id is deliberately
**not specified**: clients may rely only on "never 0, never 1, strictly
increasing" — ids are opaque.

---

## 6. Companion documents

| Document | Role |
|---|---|
| `doc/layers/l1_model_container.md` | The client contract in executable form: mutation discipline, crash tables, recovery — normative for every L1 client. |
| `doc/layers/l1_root_registry.md` | Owner of id = 1; where clients persist their structure roots. |
| `doc/proposals/2026-10-15-blob-db-protection.md` | Authenticated and encrypted storage (`CONFIG_BLOB_DB_PROTECT`): threat model, formats, keys, and what is out of scope. Integration hooks in `<app/lib/blob_db_security.h>`. |
| `doc/impl/l1_bucketlog.md` | Feasibility/implementation design of the v1 allocator: on-flash format, algorithms, crash recovery mechanics, costs, open implementation items. **Non-normative** — upper layers must not depend on anything in it. |
