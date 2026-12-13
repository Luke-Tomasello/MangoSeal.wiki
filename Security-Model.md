# Security Model

MangoSeal uses only well-established primitives from the .NET base class library (plus the
Argon2id reference implementation, compiled in from source). No custom ciphers.

## Key derivation: Argon2id

Your password is stretched into a 256-bit master key with **Argon2id**, a memory-hard
key-derivation function designed to resist GPU/ASIC brute-forcing. This runs **once per
`seal`/`unseal`**, not per file, so even a strong cost is negligible against a whole tree.

The per-archive cost parameters (memory, passes, lanes) are chosen on `seal` — see
[`--strength`](Getting-Started#choosing-strength) — and stored in `mango.db`, so `unseal`
reproduces them automatically. The salt is a random 128 bytes, also in `mango.db`.

## Key hierarchy

```
master   = Argon2id(password, salt)                              (once per run)
nameKey  = HMAC-SHA256(master, "name-key" || tweak)
fileKey  = HMAC-SHA256(master, "file-key")
perFile  = HKDF-SHA256(fileKey, salt = fileSalt,
                       info = label | flags | chunkSize | origSize | relativePath)
```

Every file gets its **own** subkey derived from a random per-file salt, so nonces never
collide across files, and the file's header fields and tokenized path are bound into the
subkey — relocating or tampering with a sealed file makes it fail authentication.

## File encryption: AES-256-GCM, streamed

Each file is encrypted with **AES-256-GCM** in fixed 1 MiB chunks. Each chunk is its own
authenticated record (ciphertext + 16-byte tag), with a counter nonce and the chunk index
plus a final-chunk flag bound in as additional authenticated data. Consequences:

- **Tamper-evident.** Any altered byte, a dropped or reordered chunk, a truncated file, or a
  chunk spliced in from another file all fail authentication; MangoSeal refuses the file
  rather than return forged plaintext.
- **Constant memory.** Files stream through a chunk at a time — a 2 GB file uses tens of MB of
  RAM — and there is no per-file size limit.

## Encrypted names

File and folder names are not stored. Each name becomes a token:

```
token = Base32( HMAC-SHA256(nameKey, parentPath || "/" || name)[:12 bytes] )   -> 20 chars
```

The mapping from token back to the real name lives in a per-directory `.mango.map`, which is
itself an encrypted `MS01` file. The sealed tree therefore reveals no names.

## Transactional safety

MangoSeal never edits your data in place. It:

1. Builds the complete encrypted (or decrypted) tree **out-of-place** in a working directory.
2. **Cryptographically verifies every file** — decrypts it and compares byte-for-byte.
3. Commits **atomically** by renaming directories; the original is moved aside, then removed
   only after the new tree is in place.

Any failure (bad password, a locked file, an I/O error, an interruption) rolls back and leaves
your original untouched. Before starting, MangoSeal also checks for files locked by other
processes and names the offending process.

## What is protected — and what is not

**Protected:** file contents and file/folder names (both encrypted and authenticated).

**Not hidden (metadata by design):** because the sealed tree mirrors the original's shape,
an observer can still see the **number of files**, the **directory nesting**, and the
**approximate size of each file** (ciphertext is the plaintext size plus small per-chunk
overhead). If hiding sizes and counts matters for your threat model, pack the folder into a
single container first and seal that.

**No recovery.** There is no password escrow and no back door. A lost password means
unrecoverable data.
