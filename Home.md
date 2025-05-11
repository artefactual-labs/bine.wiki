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

### SHOULD

Ranked by priority, highest first:

- [x] Add `--verbosity=N` with logger
- [x] Add `bine upgrade` to upgrade outdated binaries
- [ ] Add `bine env --shell=X` to update PATH
- [ ] Reconsider `checksum` attr (not portable)
- [ ] Include checksum in the version stamp
- [ ] Add `-force` flag to force download
- [ ] Add `-progress` flag to show download progress bar
- [ ] Add `bine self update` (see github.com/creativeprojects/go-selfupdate)
- [ ] Add support for MacOS and Windows
- [ ] Add integration with task runners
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

### Integration with task runners

bine is often invoked from task runners like just, make or dagger. In enduros-sdps, we have some make glue in [`tools.mk`](https://github.com/artefactual-sdps/enduro/blob/main/hack/make/tools.mk). In just, I think that we lack some features like lazy loading, but it should be investigated further like leveraging [dotenv files](https://github.com/casey/just?tab=readme-ov-file#dotenv-settings). The goal is that the developer can invoke tools listed in bine without much effort or a lot of glue code.

### Update go.mod

In Go projects, it's not uncommon to need both a binary like ent but also its counterpart library in `go.mod`. Other examples: goa, atlas... it is right now up to the user to keep then in sync. The question is whether `bine` can assist the developer in this scenario.