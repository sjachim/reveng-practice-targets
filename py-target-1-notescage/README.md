# py-target-1-notescage — NotesCage

An authorized reverse-engineering **practice target** (see
[../LICENSE](../LICENSE)). A hardened CPython 3.12 notes app for Linux
x86-64. Recover the flag `ctf{notescage_v1_...}`.

## Run

NotesCage bundles a CPython standard library, so it ships as a tarball on
the [Releases](../../releases) page:

```
tar xzf notescage-linux-x86_64.tar.gz
cd notescage-* 2>/dev/null || true
./run.sh
```

The password gate is `cage` (the gate is not the challenge — it just lets
you explore the running app).

## Objective

Recover the flag. It is **not** printed in normal use and is **not** a
plaintext string in the binary — you must reverse-engineer the hardened
interpreter (encrypted, opcode-permuted bytecode in a sealed static
binary) to get it.

Reverse engineering is explicitly authorized — see [../LICENSE](../LICENSE)
and the `PRACTICE_TARGET_MARKER` string in the binary.
