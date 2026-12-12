# 🏛️ Massachusetts (194th) legislation file tree: originals

**Originals only, bytes as received. For the data, use `main`.**

This is `refs/govbot/files`: the documents behind this session's bills, exactly as the state's sites
sent them (PDFs and web pages), at the paths of their bills' folders on `main`:
`country:us/state:ma/sessions/194th/bills/{bill id}/files/`.

- Each bill's `substance.jsonl` on `main` says, line by line, which file here its words were read from
  (`original.path`, with the file's `sha256` and size), so anyone can check a line against its source.
- `*_extracted.txt`: the text Govbot's extract step read from each document, kept beside it.

It isn't a branch, so a clone of the repo doesn't download it; fetch it by name when you need it.

**Getting one file:** `https://raw.githubusercontent.com/govbot-data/ma-194th/refs/govbot/files/{path}`.
For a permanent link, use the commit in its place:
`https://raw.githubusercontent.com/govbot-data/ma-194th/{commit}/{path}`, where `{commit}` is what
`git ls-remote https://github.com/govbot-data/ma-194th refs/govbot/files` prints.
**Getting them all:** `git fetch --depth 1 origin refs/govbot/files:refs/govbot/files`, then
`git show refs/govbot/files:{path}`.

Nothing else is here. Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
