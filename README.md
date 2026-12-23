# bioc-rescue-skills

[Claude Code](https://claude.com/claude-code) skills for the
[bioc-package-rescue](https://github.com/bioc-package-rescue) effort:

- [`rescue-clone`](#set-up-a-package-rescue-clone) sets up a package for
  rescue work
- [`rescue-sync-issue`](#notify-the-maintainer-rescue-sync-issue) tells the
  maintainer that the package was rescued and how to sync with Bioconductor

## Set up a package: rescue-clone

Forks the author's GitHub repository into `bioc-package-rescue`, clones the
package from Bioconductor, and sets up three remotes:

| Remote | Points to |
| --- | --- |
| `upstream` | `git@git.bioconductor.org:packages/<pkg>` |
| `origin` | `git@github.com:bioc-package-rescue/<pkg>.git` |
| `author` | the author's GitHub repository, if there is one |

The author's repository is read from `DESCRIPTION`, or else searched for on
GitHub, in which case you are asked to choose. Without one, the rescue
repository is created from the Bioconductor history instead of forked. The local
`devel` branch tracks `origin/devel`, so a plain `git push` goes to the rescue
repository, not to Bioconductor.

It then checks whether the rescue and author repositories are in sync with
Bioconductor, and warns about commits that may be missing from it. To run only
that check on an existing clone, ask "is my clone in sync with Bioconductor?".

Commits on `git.bioconductor.org` are treated as immutable. When histories
diverge, the GitHub side is rewritten, which typically takes a force push. The
skill prepares and checks the branch, and gives you the command to run.

## Notify the maintainer: rescue-sync-issue

When a Bioconductor package is deprecated for an unresponsive maintainer and
then rescued with commits pushed directly to `git.bioconductor.org`, the
maintainer's GitHub repository falls behind the Bioconductor history. This
skill opens an issue on that repository that:

- explains that the package was deprecated and rescued, linking the
  [package end-of-life policy](https://contributions.bioconductor.org/package-end-of-life-policy.html#orphaned-packages)
- lists the rescue commits and the release and devel versions that contain them
- recommends `devel` as the default branch
  ([why](https://blog.bioconductor.org/posts/2023-03-01-transition-to-devel/))
- gives step-by-step commands to force-sync GitHub with Bioconductor, adapted
  to the repository's actual state (behind only, diverged, existing `devel`
  branch, ...)

### Examples

- [aertslab/RcisTarget#45](https://github.com/aertslab/RcisTarget/issues/45):
  `master` behind Bioconductor, no `devel` branch
- [alyssafrazee/ballgown#193](https://github.com/alyssafrazee/ballgown/issues/193):
  `master` diverged (patch-equivalent commits), stale `devel` branch already present

## Install

As a Claude Code plugin:

```text
/plugin marketplace add bioc-package-rescue/bioc-rescue-skills
/plugin install bioc-rescue-skills@bioc-package-rescue
```

Or copy the folders in `skills/` into `~/.claude/skills/`.

## Use

To set up a package, ask Claude something like:

> Clone decoupleR for rescue.

To notify the maintainer, from a local clone of the rescued package (with a
remote pointing at `git.bioconductor.org`), ask:

> Create an issue on the package's GitHub repository telling the maintainer
> it was rescued and how to sync with Bioconductor.

## Requirements

Both skills need the [GitHub CLI](https://cli.github.com/) (`gh`),
authenticated. `rescue-clone` also needs:

- an SSH key registered with both GitHub and
  [BiocCredentials](https://git.bioconductor.org/BiocCredentials/)
- permission to create repositories in the `bioc-package-rescue` organization,
  if the package has no rescue repository yet
