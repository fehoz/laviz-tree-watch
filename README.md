# laviz-tree-watch

laviz-tree-watch is a small Python tool for tree watch on Git repositories: it reads input, reports what it finds, and exits with a clear status code.

laviz-tree-watch: compact git utility for tree watch (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about tree watch
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/laviz-tree-watch/releases) and [wiki](https://github.com/fehoz/laviz-tree-watch/wiki)

## Why

The tool exists because default branch names vary between main, master and others. A related trap is that commit dates and author dates differ after a rebase.

## Install

```sh
pip install git+https://github.com/fehoz/laviz-tree-watch
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m laviz-tree-watch input.git
```

Or from code:

```python
from main import run

status = run(["--fix", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N refs |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Branch names can contain slashes, which look like paths.
- Merged branches are not always deleted on the remote.
- Tags can be lightweight or annotated, with different metadata.
- Shallow clones hide history that age checks depend on.

## FAQ

**What about very large inputs?**
It streams refs where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It does not try to repair every malformed ref; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Default branch names vary between main, master and others. Commit dates and author dates differ after a rebase. Branch names can contain slashes, which look like paths. Merged branches are not always deleted on the remote. Tags can be lightweight or annotated, with different metadata. Shallow clones hide history that age checks depend on.

## Example report

```
laviz-tree-watch: ref 1: fix - default branch names vary between main, master and others
laviz-tree-watch: ref 2: warn - commit dates and author dates differ after a rebase
laviz-tree-watch: ref 3: ok - branch names can contain slashes, which look like paths
laviz-tree-watch: ref 4: warn - merged branches are not always deleted on the remote
laviz-tree-watch: ref 5: fix - tags can be lightweight or annotated, with different metadat
laviz-tree-watch: ref 6: fix - shallow clones hide history that age checks depend on
laviz-tree-watch: ref 7: warn - default branch names vary between main, master and others
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
