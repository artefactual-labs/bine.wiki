Welcome to the bine wiki!

## TODOs

### MUST

- [x] Publish binaries with GoReleaser
- [x] Support Go tools without precompiled binaries
- [x] Document variable expansion
- [ ] Support other hosts, e.g. releases ariga
- [ ] Refactor main to be testable
- [ ] Build subcommands with ffcli
- [ ] Add `bine download` and `bine download [NAME]`
- [ ] Integrity checks
- [ ] Logging library
- [ ] Try in the wild (CCP, Enduro, ...)

### SHOULD

- [ ] Add `bine list` to list them all
- [ ] Add `bine install` to install them all
- [ ] Add `bine outdated` to list outdated bins
- [ ] Add `bine config --from=make` to generate config 
- [ ] Add `bine env` to import vars (see [link](https://stackoverflow.com/questions/44628206/how-to-load-and-export-variables-from-an-env-file-in-makefile))
- [ ] Support MacOS (signatures, tests, etc)