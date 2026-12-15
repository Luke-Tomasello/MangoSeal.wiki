# Changing a vault's password (rekey)

`rekey` changes the password on a sealed vault **without unsealing it first**. The vault stays sealed
the whole time; when it finishes, the old password no longer opens it and the new one does.

```
mangoseal rekey <sealedTree|glob> [--new-password "value"] [--strength ...] [--no-verify] [--yes]
```

- `<sealedTree>` — one sealed tree (a directory with a `mango.db` at its root). You can also give a
  **glob** (e.g. `"C:\Vaults\*"`) to rekey every matching sealed vault in one pass with the same old
  and new password; MangoSeal checks the old password against **every** vault before it re-encrypts any,
  so a wrong password changes nothing. See
  [Sealing, unsealing, or rekeying many folders at once](Getting-Started#sealing-unsealing-or-rekeying-many-folders-at-once).
- The **old** password is given exactly as you would to [`unseal`](Getting-Started#unseal-a-folder):
  with `--password`, piped on stdin, or by answering the prompt (it is never a positional argument).
- `--new-password "value"` — the replacement password. If you leave it off, MangoSeal asks for the new
  password twice (no echo) and checks the two entries match. When input is piped, stdin carries only
  the **old** password, so the new one **must** be given with `--new-password`.

```
> mangoseal rekey "I:\Vault\Photos"
Enter password:              (the old one)
Enter NEW password:
Confirm NEW password:
[MangoSeal] Re-encrypting sealed tree with a new password:
[MangoSeal] Verifying re-encrypted tree...
[MangoSeal] Verification successful: 12 directories, 403 files.
[MangoSeal] Commit successful.
[MangoSeal] Rekeyed tree: I:\Vault\Photos
```

## What it does, and why it re-encrypts everything

In MangoSeal the password is the **root of the whole key tree** — every file key and every encrypted
name is derived from it (see the [Security Model](Security-Model)). There is no separate "master key"
to re-wrap, so changing the password means re-encrypting every file and name map and re-tokenizing the
whole tree. `rekey` does this as a **single streaming pass directly from the old ciphertext to the
new** — each file is decrypted and re-encrypted one ~1 MiB chunk at a time, so no plaintext is ever
written to disk and memory stays flat even on huge files. The **on-disk format does not change**: a
rekeyed vault is an ordinary sealed vault that every existing version of MangoSeal can open.

It is transactional, like `seal`/`unseal`: the re-encrypted tree is built and verified off to the
side, then swapped in atomically. If anything goes wrong the original vault is left untouched, and if
the process is interrupted mid-swap the next `rekey` restores the original automatically.

## KDF cost

By default `rekey` keeps the vault's existing Argon2id cost. Since it is re-encrypting anyway, you can
raise the cost at the same time with `--strength balanced|strong|paranoid` (or the raw
`--kdf-mem`/`--kdf-time`/`--kdf-lanes`), exactly as on [`seal`](Getting-Started#seal-a-folder).

## When it refuses

- **Wrong old password** → nothing is changed (exit `4`).
- **Not a sealed vault** (a plain folder) → nothing to rekey (exit `3`).
- **Damaged vault** (incomplete/unreadable metadata) → refused and left for recovery (exit `2`).
- **Files added after sealing** → like `unseal`, `rekey` refuses (exit `2`) rather than silently drop
  them; move them out of the sealed tree first.

`--no-verify` skips the post-build verification pass (faster, but the re-encrypted tree is not proven
before it replaces the original). Verification is on by default.

Exit codes: `0` success · `1` usage/fatal · `2` operation failed · `3` already in that state · `4` wrong password.
