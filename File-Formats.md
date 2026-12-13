# File Formats

MangoSeal writes three kinds of artifact into a sealed tree. All multi-byte integers are
little-endian unless noted.

## `mango.db` — per-tree metadata

One file at the root of a sealed tree. It holds the **public** key-derivation inputs — never
the password or any key.

```
magic      "MSDB" (4 bytes)
version    1      (1 byte)
kdfTag     1      (1 byte)  -> 1 = Argon2id (readers reject anything else)
saltLen    4 bytes          -> 128
tweakLen   4 bytes          -> 128
timeCost   4 bytes          Argon2id passes
memoryKiB  4 bytes          Argon2id memory, in KiB
lanes      4 bytes          Argon2id lanes (= threads)
salt       128 bytes
tweak      128 bytes
```

`salt` feeds Argon2id; `tweak` separates the name-key from the file-key (see
[Security Model](Security-Model#key-hierarchy)).

## `MS01` — a sealed file

Every encrypted file (including each `.mango.map`) begins with this header, followed by the
chunked body:

```
Header:
  magic      "MS01" (4 bytes)
  flags      1 byte          bit 0 = path bound into the subkey; readers reject unknown bits
  fileSalt   16 bytes        random; salts this file's HKDF subkey
  chunkSize  4 bytes         plaintext bytes per chunk (default 1 MiB)
  origSize   8 bytes         original plaintext length

Body: one record per chunk, until origSize is consumed
  ciphertext (chunkSize bytes, less for the final chunk)
  tag        16 bytes        AES-256-GCM authentication tag
```

Per-chunk nonce = a 64-bit counter; per-chunk additional authenticated data = the chunk index
and a final-chunk flag. An empty file still emits exactly one empty, final chunk. This framing
is what makes truncation, reordering, and cross-file splicing fail authentication.

## `.mango.map` — per-directory name map

One `.mango.map` per directory, stored as an `MS01` file. Decrypted, it is a JSON array
mapping each token back to its real name:

```json
[
  { "Token": "ABCDEF...20chars", "Original": "report.pdf", "IsDir": false },
  { "Token": "GHIJKL...20chars", "Original": "Invoices",   "IsDir": true  }
]
```

The JSON property names (`Token`, `Original`, `IsDir`) are part of the on-disk format.

## Filename tokens

```
token = Base32-no-padding( HMAC-SHA256(nameKey, parentPath || "/" || name)[:12 bytes] )
```

12 bytes (96 bits) render to 20 filesystem-safe Base32 characters. If two names in one
directory ever produced the same token, MangoSeal appends `~1`, `~2`, … The real name is
always recovered from the `.mango.map`, not by reversing the token.
