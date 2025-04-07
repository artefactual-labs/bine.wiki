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
- [x] Add root `--cache-dir` option to isolate env from tests
- [ ] Add test workflow and protect branch
- [ ] Add acceptance tests and auto-merge
- [ ] Logging library

### SHOULD

- [ ] Include checksum in the version stamp
- [ ] Add `-force` flag to force download
- [ ] Add `-progress` flag to show download progress bar
- [ ] Add `-debug` flag to print additional information to stderr
- [ ] Add `bine list` to list them all
- [ ] Add `bine install` to install them all
- [ ] Add `bine outdated` to list outdated bins
- [ ] Add `bine config --from=make` to generate config 
- [ ] Add `bine export -envs` to generate a document with env vars (see [link](https://stackoverflow.com/questions/44628206/how-to-load-and-export-variables-from-an-env-file-in-makefile))
- [ ] Add `bine export -make` to generate a `tools.mk` document listing tools and targets for Makefile users
- [ ] Optionally update go.mod if requested, e.g. you want to use the same version in .bine.json and go.mod for toos like ariga.io/atlas.
- [ ] Support MacOS (signatures, tests, etc)