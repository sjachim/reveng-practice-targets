# delphi-target-1-runecage — RuneCage (native capstone)

An authorized reverse-engineering **practice target** (see
[../LICENSE](../LICENSE)) and the set's native capstone. A hardened Free
Pascal (Lazarus/Delphi) book-catalog CLI — a stripped, statically-linked
Linux x86-64 ELF. Recover the flag `ctf{runecage_v1_...}`.

## Run

```
./runecage
```

(`--marker` prints the practice-target marker.) The password gate is
`cage` (the gate is not the challenge — it just lets you explore the
running app).

## Objective

Recover the flag. It is **not** printed in normal use, and the binary
contains no flag, no magic command, and not even the constants of the
routine that computes it — those live only inside an encrypted image.
This is native RE: expect to dump from memory and defeat a layer of code
virtualization (a bespoke VM) to get the flag.

Reverse engineering is explicitly authorized — see [../LICENSE](../LICENSE)
and the `PRACTICE_TARGET_MARKER` string in the binary.
