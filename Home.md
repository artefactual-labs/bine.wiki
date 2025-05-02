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
- [ ] Add test workflow and protect branch
- [ ] Add acceptance tests and auto-merge
- [ ] Honour `--verbose` (with slog?)

### SHOULD

Ranked by priority, highest first:

- [ ] Include checksum in the version stamp
- [ ] Add alternative to `activate` script to update PATH
- [ ] Add `-force` flag to force download
- [ ] Add `-progress` flag to show download progress bar
- [ ] Add `bine self update` (see github.com/creativeprojects/go-selfupdate)
- [ ] Add support for MacOS and Windows
- [ ] Add integration with task runners
- [ ] Keep go.mod in sync

## Feature analysis

### Add `bine list`

Often you want to look up what's in the config file and discover outdated dependencies or see if something has not installed yet.

What we could try:

- `bine list` lists entries in the config file
- `bine list --installed` lists entries already installed
- `bin list --outdated` lists outdated entries

### Integration with task runners

bine is often invoked from task runners like just, make or dagger. In enduros-sdps, we have some make glue in [`tools.mk`](https://github.com/artefactual-sdps/enduro/blob/main/hack/make/tools.mk). In just, I think that we lack some features like lazy loading, but it should be investigated further like leveraging [dotenv files](https://github.com/casey/just?tab=readme-ov-file#dotenv-settings. The goal is that the developer can invoke tools listed in bine without much effort or a lot of glue code.

### Update go.mod

In Go projects, it's not uncommon to need both a binary like ent but also its counterpart library in `go.mod`. Other examples: goa, atlas... it is right now up to the user to keep then in sync. The question is whether `bine` can assist the developer in this scenario.