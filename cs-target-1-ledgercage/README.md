# cs-target-1-ledgercage — LedgerCage

An authorized reverse-engineering **practice target** (see
[../LICENSE](../LICENSE)). A hardened C#/Mono double-entry ledger CLI.
Recover the flag `ctf{ledgercage_v1_...}`.

## Run

Needs the Mono runtime:

```
mono ledgercage.exe
```

The password gate is `cage` (the gate is not the challenge — it just lets
you explore the running app).

## Objective

Recover the flag. It is **not** printed in normal use and is **not** a
plaintext string in the assembly — you must reverse-engineer the hardening
(an encrypted payload assembly loaded in memory, plus a dump-resistant
twist in how the flag routine is produced) to get it.

Reverse engineering is explicitly authorized — see [../LICENSE](../LICENSE)
and the `PRACTICE_TARGET_MARKER` string in the executable.
