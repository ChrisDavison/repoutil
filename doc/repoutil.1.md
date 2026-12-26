% repoutil(1) Run common operations on multiple repos
%
% 2021-03-21


# NAME

repoutil - utility for multiple git repos

# SYNOPSIS

    repoutil [status] [TAG...] [--all] [--fetch] [--json]
    repoutil sync [TAG...]
    repoutil run [-t TAG]... -- COMMAND [ARG...]
    repoutil list [TAG...]
    repoutil add [PATH] [-t TAG]...
    repoutil remove [PATH]

# DESCRIPTION

Works on the git repos named in *~/.repoutilrc*.

**status**
: show repos with changed files, or with branches that are ahead, unpushed
or have lost their upstream. The checked-out branch also shows when it is
behind. Run by default when no subcommand is given; tags need the
subcommand

**sync**
: fetch all remotes, then fast-forward the checked-out branch of each repo
with no local changes. Nothing is merged or rebased

**run**
: run a command in every repo in parallel, printing each one's output

**list**
: list tracked repos and their tags

**add**
: track the repo at PATH, or the current one

**remove**
: stop tracking the repo at PATH, or the current one. A repo found through a
directory or pattern gets an exclusion line

In jj repositories, **status** also reports a per-repo count of mutable jj
commits.

# OPTIONS

**--all**, **-a**
: with **status**, show every repo and branch

**--fetch**, **-f**
: with **status**, fetch all remotes first

**--json**
: with **status**, print JSON

**--color**=auto|always|never
: control colored output; in `auto`, a non-empty `NO_COLOR`
disables colors

**--keep-home**, **-k**
: do not strip the common leading path from displayed repo paths

**--completions** bash|zsh|fish
: print a shell completion script

# EXIT STATUS

0 on success, 1 if anything failed in any repo, 2 for a usage error.

# CONFIGURATION

Each line of *~/.repoutilrc* is a repo path or a directory to scan for
repos, followed by any number of `@tags`. `*` and `?` match within a
directory name, and `**` matches any number of directories. Lines starting
with `!` exclude a path, and blank lines and `#` comments are ignored.

# AUTHORS

Chris Davison <c.jr.davison@gmail.com>
