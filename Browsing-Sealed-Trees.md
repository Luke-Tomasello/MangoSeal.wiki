# Browsing sealed trees (peek & open)

`peek` lets you look inside a sealed tree — see the real file and folder names, or search them —
**without decrypting any file contents and without changing anything on disk**. It needs only the
password.

```
mangoseal peek <dir|parent|glob> [--find "text"] [--flat]
```

- The target directory/glob is the only bare argument; everything else is a switch (`--name value`
  or `--name=value`).
- The password is given with `--password`, piped on stdin, or by answering the prompt (the prompt
  goes to stderr, so `--flat` output stays clean for piping); it is never a positional argument.
- With `--find` **and** `--flat` together, peek prints just the matching paths, one per line, with no
  banner or summary — so the result pipes cleanly.
- `<target>` may be **one sealed tree**, a **parent directory** holding several sealed trees, or a
  **glob** such as `"Vault\*"`. When it names more than one tree, peek opens each with the same
  password.

## List a tree

```
> mangoseal peek "I:\Vault\Photos"
Photos/
├── BBQ at Mikes/
│   └── IMG_0431.jpg
├── Vacation/
│   └── beach.jpg
└── index.txt

[MangoSeal] 1 tree(s), 2 folder(s), 3 file(s). Names only; nothing was decrypted to disk.
```

## Find which tree holds something

`--find` searches names (case-insensitive) across every matched tree and reports, per tree,
whether it matched — ideal when you have several vaults and need the one containing a given folder.

```
> mangoseal peek "I:\Vault" --find "BBQ"
[MangoSeal] 2 sealed tree(s). Searching names for "BBQ" (case-insensitive)...

  Documents/   — no match
  Photos/      — 1 match(es)
       Photos/BBQ at Mikes/

[MangoSeal] Found "BBQ" in 1 of 2 tree(s).
```

## Pipe it

`--flat` prints one relative path per line with no banner, so you can pipe it into a search:

```
> mangoseal peek "I:\Vault\Photos" --flat
Photos/BBQ at Mikes/
Photos/BBQ at Mikes/IMG_0431.jpg
Photos/Vacation/
Photos/Vacation/beach.jpg
Photos/index.txt

> mangoseal peek "I:\Vault\Photos" --flat | findstr /i bbq
```

## Interactive browsing (open)

`open` is the interactive form of `peek`. You enter the password once; MangoSeal reads the names of
every matched tree into memory and drops you into a small read-only shell. The keys are derived once
and kept for the session (then zeroed when you leave) so you can also `test` file contents from where
you stand. It is ideal for exploring — roaming folders, searching, and spot-checking integrity —
without re-entering the password or re-reading the disk each time. Nothing is ever written to disk.

```
mangoseal open <dir|parent|glob>
```

When `<target>` names more than one tree, each opens as a top-level folder under `/`:

```
> mangoseal open "I:\Vault"
[MangoSeal] Opened 2 sealed tree(s), 3 folder(s), 5 file(s) — read-only.
Nothing is written to disk. Type 'help' for commands, 'quit' to exit.
mango:/> ls
  Documents/
  Photos/
  2 folder(s), 0 file(s)
mango:/> cd Photos
mango:/Photos> ls
  BBQ at Mikes/
  Vacation/
  index.txt
  2 folder(s), 1 file(s)
mango:/Photos> find BBQ
  Photos/BBQ at Mikes/
1 match(es).
mango:/Photos> quit
```

Commands:

| Command | What it does |
|---|---|
| `ls [path]` | list the current folder (or a subfolder) |
| `cd <path>` | change folder — `..` goes up, `/` is the root, segments are split on `/` |
| `pwd` | show the current path |
| `tree [path]` | print the current folder (or a subfolder) as a tree |
| `find <text>` | search names under the current folder (case-insensitive) |
| `test [path]` | verify file contents under here — a subfolder, or `/` for the whole tree; add `--quick` for the fast structural check (see [Verifying sealed trees](Verifying-Sealed-Trees)) |
| `help` | list the commands |
| `quit` | leave (also `exit`, `q`, or end-of-input) |

Folder names with spaces need no quoting inside the shell — only `/` separates path segments
(`cd BBQ at Mikes` works). A wrong password fails before the shell opens (exit `4`).

## Notes

- **Read-only.** Neither `peek` nor `open` writes anything. `peek` decrypts only the `.mango.map`
  name catalog, in memory; `open`'s `test` also decrypts file contents in memory to check them, but
  discards the plaintext. To get a file back out to disk, use [`extract`](Extracting-Files) (or
  `unseal` the whole tree).
- A wrong password fails cleanly (exit `4`) and the tree is left untouched.
- `--find` and `--flat` are valid only with `peek`; using them with any other verb is an error.

Exit codes: `0` success · `1` usage/fatal · `2` no sealed tree found · `4` wrong password.
