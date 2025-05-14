Welcome to the bine wiki!

## TODOs

### MUST

- [x] Publish binaries with GoReleaser
- [x] Support Go tools without precompiled binaries
- [x] Document variable expansion
- [x] Support other hosts, e.g. releases ariga
- [x] Refactor main to be testable
- [x] Build subcommands with ffcli
- [x] Check binary integrity
- [x] Try in the wild (CCP, Enduro, ...)
- [x] Add `bine sync` to install them all
- [x] Add root `--cache-dir` option to isolate env from tests
- [x] Add `bine list --installed`
- [x] Add `bine list --outdated`
- [x] Add integration tests with testscript
- [x] Add test workflow and protect branch
- [x] Disallow "latest" version
- [x] Always ensure version matches

### SHOULD

Ranked by priority, highest first:

- [x] Add `--verbosity=N` with logger
- [x] Add `bine upgrade` to upgrade outdated binaries
- [x] Reconsider `checksum` attr (not portable)
- [x] Include checksum in the version stamp

### COULD

Ranked by priority, highest first:

- [ ] Add `bine upgrade --dry-run`
- [ ] Add config example with renovatebot and `regexManagers`
- [ ] Add `bine env --shell=X` to update PATH
- [ ] Add GitHub action to cache binary store
- [ ] Add `-progress` flag to show download progress bar
- [ ] Add support for MacOS and Windows
- [ ] Add `bine self update` (see github.com/creativeprojects/go-selfupdate)
- [ ] Keep go.mod in sync

## Feature analysis

### Add `bine upgrade` to upgrade outdated binaries

As a developer, I want a single `bine upgrade` command that picks up the outdated dependencies (discoverable via `bine list --outdated`), fetches their latest versions (and regenerates any declared checksums), and updates my configuration file in one step by default - with an optional --dry-run flag to preview the exact version and checksum changes - so that I can simplify dependency maintenance and reduce manual editing of the config file.

Question: should we also support something like `bine get -latest`

### Add `bine env --shell=X` to update PATH

This would save the user from having to maintain something like this: https://github.com/artefactual-sdps/enduro/tree/main/hack/activate.

Usage:

```
# bash/zsh
eval "$(bine env)"

# fish
bine env | source
```

`--shell=X` is optional, bine should be able to detect the shell.

### Update go.mod

In Go projects, it's not uncommon to need both a binary like ent but also its counterpart library in `go.mod`. Other examples: goa, atlas... it is right now up to the user to keep then in sync. The question is whether `bine` can assist the developer in this scenario.