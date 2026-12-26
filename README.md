# repoutil

Wrapper around my common git commands

---

I have many repositories (in terms of followed, personal, or work).

For this, I want a wrapper that implements common functionality across all of them. I've tried things like [mixu/gr](https://github.com/mixu/gr), but wanted to streamline the process to provide *exactly* the output I want, and hide the rest.

Run `repoutil` on its own to see which repos need attention:

```
api on feat  ↑1, ↓2 · 3± · 1 stashed
  spike      unpushed
blog         ↓4
```

## Commands

- `status` (the default): show repos with unfinished or unpushed work
- `sync`: fetch, then fast-forward the repos that are clean
- `run -- <command>`: run any command in every repo, such as `repoutil run -- git gc`
- `list`: show tracked repos and their tags
- `add` and `remove`: start or stop tracking a repo (the current one if no path is given)

`status`, `sync` and `list` take tags to narrow the repos: `repoutil status work`. For `run` and `add`, use `-t work`.

The exit status is 1 if anything failed in any repo. Failures appear in that repo's row.

### `status`

A repo is shown when its checked-out branch is ahead of or behind its upstream, when it has changed files, or when another branch holds work. Other branches get their own line:

| Shown | Meaning |
| --- | --- |
| `↑2` `↓1` | commits ahead of and behind the upstream |
| `unpushed` | no upstream, and the latest commit is on no remote |
| `gone` | the upstream was deleted |
| `1+` `2-` `3±` `4?` | added, deleted, modified and untracked files |
| `5*` | mutable, non-empty [jj](https://github.com/jj-vcs/jj) commits |
| `1 stashed` | stashes, shown only beside something else |

- `-a`, `--all`: show every repo and branch, and when each was last fetched
- `-f`, `--fetch`: fetch all remotes first
- `--json`: print the same repos as JSON

### `sync`

Only a repo with no local changes, not even untracked files, whose branch is purely behind its upstream is updated. Nothing is ever merged or rebased.

## Options

- `--color <auto|always|never>`: Control colored output (a non-empty `NO_COLOR` disables colors)
- `-k`, `--keep-home`: Do not strip the common leading path from displayed repo paths
- `--completions <SHELL>`: Print a completion script, e.g. `repoutil --completions fish > ~/.config/fish/completions/repoutil.fish`

## Configuration

Each line of `~/.repoutilrc` is a repo, or a directory whose direct children are scanned for repos:

```
# comment
~/notes
~/code            @personal
~/work/api-*      @work @api
~/src/**          @oss
!~/code/old-*
```

- `*` and `?` match within one directory name. `**` matches any number of directories, without looking inside repos or hidden directories.
- Words starting with `@` at the end of a line are tags. A repo gets the tags of every line that matches it.
- `!` excludes any repo at or under a path.

## Development

Written in [Blood](https://github.com/anomalyco/blood). With `blood` on `PATH`:

```sh
blood check
blood test
blood build -o repoutil
```
