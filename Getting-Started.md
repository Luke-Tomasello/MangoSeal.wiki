# Getting Started

## Install

Download the self-contained Windows (x64) build from the
[Releases](https://github.com/Luke-Tomasello/MangoSeal/releases/latest) page — no .NET
install required — or [build from source](Download). The program is a single executable,
`mangoseal.exe`.

## Seal a folder

```
mangoseal seal "C:\path\to\MyFolder" [password]
```

MangoSeal encrypts the folder **in place**: every file's contents are encrypted and every
file and folder name is replaced by an opaque token. When it finishes, the folder has the
same shape but none of its names or contents are readable, and a small `mango.db` sits at
the root (it holds the public salt and the key-derivation settings — never your password).

If you omit the password, MangoSeal prompts for it without echoing.

## Unseal a folder

```
mangoseal unseal "C:\path\to\MyFolder" [password]
```

This restores the original tree exactly — same names, same bytes. `unseal` needs no
strength flags: it reads the settings stored in the sealed tree.

## Choosing strength

On **seal** you can dial the Argon2id key-derivation cost:

```
mangoseal seal "C:\path\to\MyFolder" --strength paranoid
```

| Preset | Memory | Passes | Lanes | Roughly (modern desktop) |
|--------|--------|--------|-------|--------------------------|
| `balanced` | 64 MiB | 3 | 2 | fastest |
| `strong` *(default)* | 64 MiB | 4 | 2 | a fraction of a second |
| `paranoid` | 256 MiB | 4 | 4 | ~half a second to a second |

The cost is paid **once per operation** (not per file), so it stays negligible even on huge
trees. Power users can set raw parameters instead: `--kdf-mem <MiB>`, `--kdf-time <passes>`,
`--kdf-lanes <n>`.

## Skipping verification (faster, less safe)

By default MangoSeal verifies the new tree before committing: after building it, every file is
decrypted and byte-compared against its source. That safety costs a **second crypto pass** over
all your data, so it roughly doubles the run time. On **seal** or **unseal** you can skip it:

```
mangoseal seal "C:\path\to\MyFolder" --no-verify
```

This does one crypto pass per file instead of two (≈ half the time), but the committed tree is
not cryptographically proven before the original is replaced. Leave verification on unless speed
is critical and you have backups.

## Exit codes

For scripting: `0` success · `1` usage/fatal error · `2` operation failed · `3` already in
the requested state · `4` wrong password.

## Important

**There is no password recovery and no back door.** If you lose the password, the data is
unrecoverable — that is the point. Keep it safe. Because MangoSeal is
[transactional](Security-Model#transactional-safety), an interrupted run never leaves you
with a half-converted folder: the original stays intact until the new tree is verified.
