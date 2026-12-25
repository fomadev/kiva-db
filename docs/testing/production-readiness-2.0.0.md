# KivaDB 2.0.0 — production readiness audit

Audit of `main` after 2.0.0-rc.10 (`ed26356`), the fixes of this audit
included, then done again on `main` before the tag of 2.0.0, with the
fixes of [#176](https://github.com/fomadev/kiva-db/pull/176) and
[#177](https://github.com/fomadev/kiva-db/pull/177) (section 1.1). The
crashes inside the commit: [transaction-crash-audit.md](transaction-crash-audit.md)
and [transaction-crash-matrix.md](transaction-crash-matrix.md).

Each criterion is **PASS** (checked, by the test or the check named),
**FAIL** (a defect that stays), or **NOT TESTED** (not checked here: what it
would take is said). A PASS covers what its test covers, and nothing more.

## Decision

**READY for 2.0.0**, on `main` with #177. The condition set by this audit, the continuous
integration passing on Windows, Linux and macOS, is met (criterion 19). Every blocking criterion
below is PASS on Windows; the defects this audit found (sections 1 and
1.1) are fixed, each with a test that fails without its fix (for E2, a
`cargo audit` that finds nothing; E3 was in a test). The second
pass found one defect that the first missed, in every release since
1.5.0 (encrypted transactions, 1.1): 2.0.0 should not be tagged from a
commit before #177. What stays NOT TESTED is a
limit of what a test can prove here (power cut, crash of the operating
system), documented in [17.2](../../DOCUMENTATION.md#172-what-survives-what)
and section 4, or a check left to the owner (manual tests on Windows of the
release built from this branch).

This is not a promise that KivaDB loses nothing on every machine: it
promises what section 4 says, and these tests check it.

## 1. Defects found by this audit, and fixed

The recovery at start took two kinds of damage for a write cut short by a
crash, and deleted what it cut. Reproduced on throwaway homes, 2.0.0-rc.10:

| # | Damage | 2.0.0-rc.10 | Now |
|---|---|---|---|
| P1 | The commit record of the last transaction, whole, one bit changed | The acknowledged transaction left out, its 92 bytes deleted; the start said `incomplete log discarded` | The workspace is not opened; the file is unchanged; the error names byte and damage |
| P2 | One bit of the size field of the first record of a file of 54 keys | The file cut to its 16-byte header: **every key lost**, no copy, an `[INFO]` line | Not opened, file unchanged; `kivadb doctor` FAIL `damaged at byte 16` (it said `a write was interrupted`) |
| P3 | Any cut at start | Bytes deleted; beyond 4 MiB a whole-file copy, over the previous `store.kiva.bak` | The bytes cut are copied first to `store.kiva.cut-<ms>` (created only if absent, synced, folder synced); a start that cannot copy cuts nothing |
| P4 | `check repair` | Its copy replaced the copy of an earlier repair | `store.kiva.bak-<ms>`, never replaced; a compaction that leaves damaged records out keeps one of the whole file first |

The rule chosen with the owner of the release: **a start opens a file only
when what it reads after the last clean stop is whole, or ends in a write cut
short.** Everything else is refused without changing the file
(`ERR_DATA_CORRUPTED: <file> is damaged at byte <n>: <what>. KivaDB did not
open it and changed nothing in it ...`): a whole record whose checksum does
not match, the last one included; an encrypted record that fails its
authentication; a header no record could have; a header whose size runs past
the end of the file although a valid record follows it. A mid-file record
with a wrong checksum was skipped before and is refused now as well. A
damaged collection does not stop the others; a damaged `default` collection
or system database stops the start. Storage format unchanged.

**The limit of the format, documented, not hidden.** It has no marker that
tells a write cut short from damage. A cut write is recognised as: a record
missing bytes with nothing valid after it, or an end of zeros (allotted,
never written, as after a power cut). The one damage that looks the same:
the size field of the **very last** record made larger, nothing valid after
it. It is cut as a crash would leave it, the transaction it ends left out,
and its bytes kept in the copy named at the start
(`a_damaged_last_header_that_looks_cut_is_cut_and_kept`). Removing that
limit needs a format change; not done for 2.0.0.

**Recovery of a refused file.** None is built in: restore a backup, keep the
damaged file. A tool that extracts the verifiable records into a new home,
reading the original only, is left for later; the refused file keeps every
byte for it.

## 1.1 Found by the second pass, and fixed

| # | Defect | Since | Now |
|---|---|---|---|
| E1 | In an encrypted workspace, the last record of every transaction failed its authentication: it was sealed, then given its commit marker, which the tag covers. Reading the key answered `ERR_DATA_CORRUPTED`; `check` listed it damaged and `check repair` left it out; a start without the hint file refused the whole workspace (`damaged at byte ...`) | 1.5.0, to 2.0.0-rc.10 (the write was fixed after rc.10, the records already on disk were not) | [#177](https://github.com/fomadev/kiva-db/pull/177): such a record is read with the header it was sealed with. `an_encrypted_transaction_of_rc10_reads_back_with_and_without_its_hint`, on a home written by the rc.10 release; fails without the fix |
| E2 | `serde_json` 1.0.154: three advisories (RUSTSEC-2026-0649, -0650, a stack overflow on untrusted input, -0659); `serde` 1.0.229 and `pin-project-lite` 0.2.17 yanked | the lock file of rc.10 | `serde_json` 1.0.157; `cargo audit`: no vulnerability, two warnings (`chrono`, `chrono-tz` unmaintained, no fix published) |
| E3 | Test F13, `batch.before_sync`: expected 40 to 43 transfers, a run found 44 | the test, not the engine | The other clients go on committing after the point writes its mark: at least 40 kept, every answered one there ([#176](https://github.com/fomadev/kiva-db/pull/176), #177) |

**E1, what it means for the owners of encrypted homes.** No byte was
lost by the defect itself: the record is whole and its tag is that of the
header without the marker, which is what 2.0.0 now checks. What could lose
it is an action taken on its answer: a `check repair` run with an earlier
version leaves such records out of the compacted file (its copy,
`store.kiva.bak-<ms>` in 2.0.0, `store.kiva.bak` before, keeps them). The
CHANGELOG says so. The cost of the fix: the commit marker of an encrypted
record is not covered by its tag, as up to rc.10; someone who can write the
file without the key can set it, which only changes whether a transaction
counts as committed, and is no worse than before.

**Left for 2.1.** `kivadb doctor` checks the checksums of the records, not
the authentication of encrypted ones: it said `every checksum matches` on
the homes of E1. Running `check` with the key is what tells.

## 2. Criteria

| # | Criterion | Result | Evidence |
|---|---|---|---|
| 1 | Atomicity of a transaction after a crash of the process | PASS | Test F, F1–F12 (`tests/crash.rs`), CI of rc.10 on the 3 systems |
| 2 | No answered transaction lost in silence: damaged commit record at the end (P1) | PASS (fixed) | `a_damaged_commit_record_at_the_end_is_not_taken_for_a_cut_write`; fails on rc.10 |
| 3 | No data cut away on a damaged header in the middle (P2) | PASS (fixed) | `a_damaged_header_in_the_middle_stops_the_start_instead_of_cutting_the_rest`, with `kivadb doctor`; fails on rc.10 |
| 4 | Bytes cut at start kept first, never over another copy (P3) | PASS (fixed) | `a_log_cut_in_the_middle_of_a_transaction_keeps_what_it_cuts`, F11 (a copy per attempt, the same bytes) |
| 5 | `check repair` keeps the original, never over an earlier copy (P4) | PASS (fixed) | `bit_rot_is_detected_and_repaired` (two repairs, two copies, the first equal to the file before) |
| 6 | A refused file is not changed; the error names file, byte and damage | PASS | `refused()` in `tests/txn_recovery.rs` compares the file byte for byte; R1–R3, E, M |
| 7 | A damaged collection does not stop the others | PASS | `a_damaged_collection_does_not_stop_the_others` |
| 8 | A write cut short is still mended without asking | PASS | R4, Z (zeros), F2, F11, F13c, `a_torn_final_write_is_discarded` |
| 9 | Concurrent commits stopped by a crash (F13) | PASS | 4 clients on a server, stopped at the 40th batch after the write, before a group fsync (`sync_writes`), and halfway through a write: 40, at least 40 (40 to 44 seen: the other clients go on, E3), 39 transfers, every answered one there |
| 10 | Isolation as documented (13.7): conflicts on the keys written, write skew allowed | PASS | `concurrent_transfers_lose_no_update`, `only_the_keys_written_are_checked_at_commit` |
| 11 | Homes of 1.7.1 open, nothing lost or moved | PASS | `tests/compat.rs` and the fixtures (plain, compressed, encrypted, indexes, TTL, HNSW, accounts), rc.2, rc.3, rc.4 |
| 12 | Backups and restores | PASS | `tests/backup.rs` (two backups at once, never over a file, damaged archive refused) |
| 13 | Indexes, TTL, schemas, queries, typed values | PASS | `tests/queries.rs`, `schemas.rs`, `native*.rs`, `expire_events.rs`, `typed_literals.rs`, `numeric_keys.rs` |
| 14 | Replication and failover | PASS | `tests/failover.rs`, `network.rs` (`replication_and_failover`, `replication_covers_every_workspace`) |
| 15 | Node.js and Python drivers | PASS | Workflows `Node.js driver` and `Python driver`, green on rc.10; `tests/driver_parity.rs` |
| 16 | Authentication, grants, TLS, errors | PASS | `tests/network.rs` (logins), `collections.rs` (grants, refusals that hide data), `tls.rs`. Second pass: the changes since rc.10 to `auth.rs`, `http.rs`, `tls.rs`, `config.rs` read; the hierarchy is behind its own settings, off by default, and a user of 1.x without its new field gets one derived at load |
| 17 | No crash point in the production executables | PASS | rc.10 release: 0 occurrence in the 3 archives, SHA-256 checked; the CI now checks the release executable of each system before archiving it |
| 18 | Full suite on Windows | PASS | Second pass, `main` with #177: `cargo test --features crash-points`, 543 passed, 0 failed, 7 ignored; `cargo fmt --check`, `cargo clippy --all-targets -D warnings` with and without the feature (first pass: 441 passed, 6 ignored) |
| 19 | Full suite on Linux and macOS | PASS | CI of [#177](https://github.com/fomadev/kiva-db/pull/177): 29 checks passed (formatting, lint, tests and crash points on Windows x64, Linux x64, macOS arm64; drivers). One not: `Build for macos (arm64)`, whose tests and crash points passed, stopped at the installation script, which downloads the release already published (`Could not resolve host: github.com`); its three reruns got no macOS runner. First pass: CI of [#154](https://github.com/fomadev/kiva-db/pull/154), 30 checks passed |
| 20 | No performance regression | PASS | [stable.md](../benchmarks/stable.md): 20 000 documents, 3 rounds, medians within 3 % but one (+5 %). Second pass on a busy machine, 3 then 5 rounds: no case slower in both runs, server CPU time, memory and disk the same ([checked again](../benchmarks/stable.md#checked-again-on-main-before-200)) |
| 21 | Durability against a power cut or a crash of the operating system | NOT TESTED | Section 4: a limit of what these tests prove, documented |
| 22 | Recovery of the verifiable records of a refused file | NOT TESTED | Not built; a backup restores; the refused file keeps every byte |
| 23 | Manual tests on Windows (backup, restore, transactions, a kill) of the build of this branch | NOT TESTED | Left to the owner of the release |
| 24 | Documentation: migration, CHANGELOG, release notes, compatibility | PASS | Chapter 33 (stop cleanly, `check` first), 17.2, 17.4, 19.2, 13.7; CHANGELOG (Upgrading, Fixed, Added); section 3 here |
| 25 | Encrypted transactions written by 1.5.0 to rc.10 read back (E1) | PASS (fixed) | `an_encrypted_transaction_of_rc10_reads_back_with_and_without_its_hint` (home of the rc.10 release, with and without its hint, `check` clean); fails without #177 |
| 26 | No known vulnerability in the dependencies (E2) | PASS | `cargo audit` on the lock file of #177: 0 vulnerabilities, 2 warnings (unmaintained, no fix published) |

## 3. Compatibility

| From | Opens in 2.0.0 | Back to it |
|---|---|---|
| Home of 1.7.1 (plain, compressed, encrypted, indexes, unique index, TTL, HNSW, workspaces, accounts) | Yes, accounts migrated at first start, nothing else written | Yes while no workspace holds a `date`/`time`/`datetime` (format 2) or a native document (format 3); accounts read with the rules of 1.x |
| Homes of 2.0.0-rc.2, rc.3, rc.4 | Yes | rc.2 refuses format 3 |
| `.kva` exports of 1.7.1, rc.2, rc.3, rc.4 | Yes | — |
| Replication 1.x ↔ 2.0 | Refused before the snapshot, data kept | — |
| Node.js driver 1.3.0, Python driver 1.1.0 | Against 2.0.0 | — |

Storage formats: 1 (1.x and 2.x), 2 (dates and times, 2.x), 3 (native
values, 2.0.0-rc.3 and later). This audit changes none. The fixtures of
`tests/fixtures` are opened by every run of the suite; the upgrade step by
step is [Chapter 33](../../DOCUMENTATION.md#chapter-33--upgrading-from-kivadb-1x-to-20).

## 4. Durability: what is proved, and what is not

| Event | Promise | Proved by |
|---|---|---|
| Crash or kill of the process | An answered commit is kept; a write cut short is left out whole | Test F: F1–F13, on Windows, Linux, macOS |
| Crash during the recovery | The next start finishes it, same result | F11 |
| Damage on the disk after the last clean stop | Not opened, nothing changed | P1, P2, R1–R3, E, M |
| Power cut, crash of the operating system | Up to one second lost by default; nothing with `sync_writes = true` | **NOT TESTED.** Code read: `sync_data` on the data file before the answer with `sync_writes`, group commit (F13b), folder synced after a rename on Linux and macOS. Proving it needs a machine stopped at random or a file system that drops what was not synced |
| A disk that lies about its fsync, or loses sectors | None can be made | — |

## 5. To run again

```
cargo test
cargo test --features crash-points --test crash --test txn_recovery
cargo clippy --all-targets -- -D warnings
cargo clippy --all-targets --features crash-points -- -D warnings
cargo audit
```
