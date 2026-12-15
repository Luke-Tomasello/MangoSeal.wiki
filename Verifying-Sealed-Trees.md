# Verifying sealed trees (test)

`test` checks that a sealed tree is intact and readable **without extracting anything** — the same
idea as the **Test** command in WinRAR or 7-Zip. It never writes to disk.

```
mangoseal test <sealedTree> [--quick]
```

The sealed tree is the only bare argument; the password is given with `--password`, piped on stdin,
or by answering the prompt (never positionally). Switches accept `--name value` or `--name=value`.

Just opening a tree with [`peek` or `open`](Browsing-Sealed-Trees) already proves the password is
right and that every folder/file *name* decrypts (the name catalog is authenticated). `test` adds the
other half: it verifies the **file contents**.

## Two levels of check

**Full (the default)** decrypts every file to nothing and verifies each chunk's AES-GCM
authentication tag. Because the tag covers all of a file's data, this reads every byte — so it
catches a wrong password, a truncated file, a bad header, and **any corruption or tampering inside a
file**. The cost is about the same as an `extract`, minus the writing.

```
> mangoseal test "I:\Vault\Photos"
[MangoSeal] Tested 128 file(s): 128 ok, 0 failed.
```

**Quick (`--quick`)** checks only each file's MS01 header and that its on-disk length matches the
framing the header implies. It's fast (it doesn't decrypt), and it catches missing, truncated, or
wrong-header files — but it does **not** verify the authentication tags, so it won't detect bit-rot
or tampering in the middle of a file. Use it for a fast "does this look structurally intact" sweep;
use the default when you need a real integrity guarantee.

```
> mangoseal test "I:\Vault\Photos" --quick
[MangoSeal] Checked 128 file(s): 128 ok, 0 failed.
```

## When something is wrong

Each failing file is reported, and the exit code is `2`:

```
> mangoseal test "I:\Vault\Photos"
  FAIL  Vacation/beach.png - authentication failed (corrupt or tampered)
  FAIL  index.txt - truncated (file ended early)
[MangoSeal] Tested 128 file(s): 126 ok, 2 failed.
```

Common reasons: `authentication failed (corrupt or tampered)` (full only — a byte changed inside the
file), `truncated (file ended early)`, `size mismatch (...)` (the quick check's version of a
truncation/padding problem), `file missing`, and `not a MangoSeal file (bad magic)`.

## Testing from inside `open`

Because [`open`](Browsing-Sealed-Trees) keeps the keys for the session, you can navigate to a folder
and `test` just what you're standing in — handy for spot-checking one album without walking the whole
vault:

```
mango:/Photos> cd Vacation
mango:/Photos/Vacation> test
  Tested 34 file(s) under /Photos/Vacation: 34 ok, 0 failed.
mango:/Photos/Vacation> test / --quick       # the whole tree, structural check
  Checked 128 file(s) under /: 128 ok, 0 failed.
```

Inside `open`, `test` with no argument checks the current folder's subtree; a path checks a subfolder
(or `/` for the whole tree); `--quick` works the same as on the command line. A clean result means
*that scope* is clean — the summary names the scope it checked.

## Notes

- **Read-only.** The sealed tree is byte-identical afterward; `test` only reads it.
- **What it proves.** A full `test` that passes means the archive would `extract`/`unseal` correctly:
  every file's ciphertext is exactly what was sealed. It does not — and cannot — prove the *plaintext*
  is what you intended to seal; that's the same guarantee WinRAR's Test gives.
- The top-level `mangoseal test` verb works on a **single** sealed tree. Point it at a parent of
  several and it will tell you how many it matched and stop; open the parent with `open` to `test`
  across them from `/`.
- `--quick` is valid only with `test`; using it with another verb is an error.

Exit codes: `0` every file passed · `1` usage/fatal (incl. more than one tree matched) · `2` one or
more files failed, or nothing to test · `4` wrong password.
