# java-target-1-keycage — KeyCage

An authorized reverse-engineering **practice target** (see
[../LICENSE](../LICENSE)). A hardened JVM credential-vault CLI. Recover the
flag `ctf{keycage_v1_...}`.

## Run

Needs a JRE (built and tested on Java 21):

```
java -jar keycage.jar
```

The password gate is `cage` (the gate is not the challenge — it just lets
you explore the running app).

## Objective

Recover the flag. It is **not** printed in normal use and is **not** a
plaintext string in the JAR — you must reverse-engineer the hardening
(encrypted class archive decrypted in memory by a custom class loader,
plus a dump-resistant twist) to get it.

Reverse engineering is explicitly authorized — see [../LICENSE](../LICENSE)
and the `PRACTICE_TARGET_MARKER` string in the JAR.
