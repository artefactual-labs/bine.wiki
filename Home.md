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
- [x] Share bine instance in the root config
- [x] Add force install (get --force, sync --force, reinstall)

### COULD

Ranked by priority, highest first:

- [x] Add `bine upgrade --dry-run`
- [x] Add a mechanism to update the system path
- [x] Add support for MacOS and Windows
- [x] Add internal library of deps for auto-config, e.g jq, etc
- [x] Support the TOML config format
- [ ] Add a GitHub action to install bine and/or cache binary store
- [ ] Implement a mechanism to periodically report oudated deps
- [ ] Add a self-update command
- [ ] Add a mechanism to upgrade related deps in `go.mod`

## Feature analysis

### Add a mechanism to update the system path

Something like `bine env --shell=X`. This would save the user from having to maintain something like this: https://github.com/artefactual-sdps/enduro/tree/main/hack/activate.

Usage:

```
# bash/zsh
eval "$(bine env)"

# fish
bine env | source
```

`--shell=X` is optional, bine should be able to detect the shell.

### Add support for MacOS and Windows

More users!

### Add GitHub action to install bine and/or cache binary store

This sounds like it could be useful.

### Implement a mechanism to periodically report oudated deps

A few options:
* An example of a nightly workflow that sends a notification or pushes a pull request,
* An option in the GitHub action proposed elsewhere,
* An integration with renovatebot (see `regexManagers`) or similar.

### Add a self-update command

Something like `bine self update`.

See https://github.com/creativeprojects/go-selfupdate, it shares some similarities with bine.

### Add a mechanism to upgrade related deps in `go.mod`

In Go projects, it's not uncommon to need both a binary like ent but also its counterpart library in `go.mod`. Other examples: goa, atlas... it is right now up to the user to keep then in sync. The question is whether `bine` can assist the developer in this scenario.