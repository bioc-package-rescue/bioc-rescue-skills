---
name: rescue-clone
description: Fork a Bioconductor package into the bioc-package-rescue GitHub organization and clone it locally from git.bioconductor.org with three remotes - upstream (Bioconductor), origin (the rescue repository) and author (the maintainer's GitHub repository, if any). Use when asked to clone, fork, check out or set up a package to rescue, to fix the remotes of an existing rescue clone, or to check whether the rescue and author repositories are in sync with Bioconductor and sync the rescue repository.
metadata:
  version: "1.0.0"
  category: r-packages
  author: bioc-package-rescue
  tags: bioconductor, rescue, git, github, clone, fork, remotes
---

# rescue-clone

Set up a package for rescue work. The rescue repository is a fork of the
author's GitHub repository, so that fixes can later be offered to the author as
pull requests. The local clone comes from Bioconductor instead, because the
author's repository, and so the fork, is often behind it, and because its
`DESCRIPTION` says where the author's repository is.

| Remote | Points to |
| --- | --- |
| `upstream` | `git@git.bioconductor.org:packages/<pkg>` |
| `origin` | `git@github.com:bioc-package-rescue/<pkg>.git` |
| `author` | `git@github.com:<owner>/<repo>.git`, left out if there is none |

## Usage

- "Clone decoupleR for rescue"
- "Fork MetaNeighbor into bioc-package-rescue and set up the remotes"
- "Fix the remotes in my existing decoupleR clone"
- "Is my ballgown clone in sync with Bioconductor and GitHub?"
- "Sync the rols rescue repository with Bioconductor"

## Prerequisites

- An SSH key registered with both GitHub and
  [BiocCredentials](https://git.bioconductor.org/BiocCredentials/).
- The GitHub CLI (`gh`), authenticated, with permission to create repositories
  in `bioc-package-rescue`.

## Rules

Bioconductor is the source of truth, and the GitHub repositories follow it.

1. **Commits on `git.bioconductor.org` are immutable.** Never amend, rebase,
   squash or drop a commit that is on `upstream`, and never force push there.
   Correct a bad commit with a new commit or a `git revert`.
2. **Rescue work goes on top of `upstream/devel`.** Rebase the rescue commits
   onto it, never the other way round, and don't merge the two, so that the
   history stays linear and can be pushed to `upstream` without force.
3. **When histories diverge, GitHub is the side that is rewritten.** This
   typically takes a force push, since Bioconductor's commits can't change to
   match. A branch that is only behind needs just a fast-forward and a normal
   push.
4. **Review `+` commits (step 5) before any force push**, because it removes
   from the branch whatever wasn't carried over.
5. **Never run a force push yourself.** Prepare and check the branch, then give
   the user the exact command.
6. **Only sync `origin`.** The `author` repository belongs to the maintainer:
   use the `rescue-sync-issue` skill to ask them to sync it.

## Process

### 1. Clone from Bioconductor

Package names are case-sensitive. Clone into the current directory unless the
user names another:

```sh
git clone -o upstream -b devel git@git.bioconductor.org:packages/<pkg> <pkg>
```

If only SSH authentication fails, tell the user, and offer to fetch over
`https://git.bioconductor.org/packages/<pkg>` with the SSH address as the push
URL (`git remote set-url --push upstream ...`).

If `<pkg>/` already exists, never delete or re-clone it. Show `git remote -v`
and fix the remotes in place. A clone made straight from Bioconductor has it as
`origin`: `git remote rename origin upstream`. Step 4 then resets the tracking.

### 2. Find the author's repository

Take the first of these that gives a repository:

1. **`DESCRIPTION`**: a `github.com/<owner>/<repo>` address in `URL` or
   `BugReports`. A `<owner>.github.io/<repo>` address is a hint to the same
   repository.
2. **The parent of an existing rescue fork**:
   `gh repo view bioc-package-rescue/<pkg> --json parent`.
3. **A search of GitHub** for repositories with the same name:

   ```sh
   gh search repos "<pkg>" --match name --include-forks true --limit 100 \
     --json fullName,isFork,isArchived,pushedAt \
     --jq '.[] | select((.fullName | split("/")[1] | ascii_downcase) == ("<pkg>" | ascii_downcase))'
   ```

   - Drop `bioc`, `bioconductor-source`, `biocpkgcontainers` and `cran`, which
     are mirrors, and `bioc-package-rescue` itself.
   - Keep only repositories whose `DESCRIPTION` has `Package: <pkg>`, in
     exactly that case. Most same-named repositories are unrelated.
   - Don't drop forks: the maintained copy may be a lab's fork of a former
     member's repository. List the non-forks, and any fork pushed to more
     recently than they were or owned by someone in `Authors@R`.

Resolve the result with `gh repo view <owner>/<repo> --json nameWithOwner,parent,isArchived`,
and use the `nameWithOwner` it returns, since repositories get renamed and
transferred.

**Ask the user to choose** when the repository came from the search, even if
there is one candidate, or when `DESCRIPTION` and the rescue fork's parent
disagree. Show each candidate's last push and whether it is a fork, and include
"none of these" and entering another address as choices. If the search finds
nothing, ask whether they know of a repository before settling on none.

### 3. Create the rescue repository

Skip this if `gh repo view bioc-package-rescue/<pkg>` succeeds. Otherwise
**confirm with the user first**, naming the repository to be forked, because
this creates a public repository in a shared organization. In the same question,
say that `devel` will be pushed to it if it has no such branch (step 4).

- **With an author repository**, fork it:

  ```sh
  gh repo fork <owner>/<repo> --org bioc-package-rescue --fork-name <pkg> --clone=false
  ```

- **Without one**, create it empty; step 4 fills it:

  ```sh
  gh repo create bioc-package-rescue/<pkg> --public
  ```

If the user declines, still add `origin` in step 4, but don't fetch from or
push to it, and say that the repository doesn't exist yet.

### 4. Add the remotes and track origin

```sh
git remote add origin git@github.com:bioc-package-rescue/<pkg>.git
git remote add author git@github.com:<owner>/<repo>.git
git fetch origin
git fetch author
```

The clone leaves `devel` tracking Bioconductor. Make it track the rescue
repository, so that a plain `git push` never goes to Bioconductor:

- **`origin/devel` exists**: `git branch -u origin/devel devel`. If it is only
  ahead of `upstream/devel`, it holds earlier rescue work, so also run
  `git merge --ff-only origin/devel`.
- **`origin` has no `devel`** (a new repository, or a fork whose default branch
  is `master` or `main`): `git push -u origin devel`. This adds a branch and
  changes no existing one. Confirm first if step 3 was skipped.
- **`origin` doesn't exist yet**: `git branch -u` would fail, so set it with
  `git config branch.devel.remote origin` and
  `git config branch.devel.merge refs/heads/devel`.

### 5. Check that the repositories are in sync

To check an existing clone, run only this step. Compare `upstream/devel` with
the default branch of `origin` and of `author`, and with their `devel` branch if
that isn't the default:

```sh
git fetch --all
for r in origin author; do
  git remote set-head $r -a
  for b in $(printf '%s\n' "$(git rev-parse --abbrev-ref $r/HEAD)" $r/devel | sort -u); do
    git rev-parse -q --verify "refs/remotes/$b" >/dev/null || continue
    echo "== $b"
    git merge-base upstream/devel $b >/dev/null || echo "no common history"
    # left: behind Bioconductor, right: ahead of it
    git rev-list --left-right --count upstream/devel...$b
    # '-' = already in Bioconductor under another hash, '+' = not found there
    git cherry -v upstream/devel $b
  done
done
```

Give a verdict for each branch:

| Result | Verdict to report |
| --- | --- |
| 0 behind, 0 ahead | In sync. |
| Behind, 0 ahead | Behind only: a fast-forward is enough. |
| Ahead, no `+` lines | Diverged, but the changes are already in Bioconductor. Syncing needs a force push and loses no content, unless a merge commit carried changes of its own. |
| Any `+` lines | **Has changes that may not be in Bioconductor.** List those commits, and tell the user to review them before starting any fixes. |
| No common history | Unrelated histories, so the counts mean nothing. Compare the files with `git diff --stat upstream/devel <branch>`. |

- A `+` is not proof: a squashed or edited commit also shows as `+`. Look at the
  commit and at Bioconductor's version of the files before calling it missing.
- `git cherry` skips merge commits, so changes made while resolving a merge
  don't show up. Check them with `git show --remerge-diff <merge>`.
- On `origin`, `+` commits are usually earlier rescue work. On `author`, they
  may be fixes to reuse.
- For an `author` repository that is behind or diverged, suggest the
  `rescue-sync-issue` skill once the rescue is in Bioconductor.

Stop here and report, unless the user asks to sync.

### 6. Sync origin, if asked

A branch that is 0 behind already contains all of Bioconductor and needs no
sync, even if it is ahead. For a branch that is only behind:

```sh
git push origin upstream/devel:refs/heads/<branch>
```

For a diverged branch, replay its commits on top of Bioconductor on a separate
local branch. The rebase drops merge commits and changes already in
Bioconductor:

```sh
git switch --no-track -c bioc-sync origin/<branch>
git rebase upstream/devel
git merge-base --is-ancestor upstream/devel bioc-sync && echo "linear on Bioconductor"
git range-diff upstream/devel origin/<branch> bioc-sync
git diff --stat origin/<branch> bioc-sync
```

Ask the user about any conflict where the right side isn't clear. Show them
which commits were kept and dropped, then give them these commands to run. The
first saves the old branch on GitHub, and the second fails if someone has pushed
since the fetch:

```sh
git push origin <old-sha>:refs/heads/pre-sync/<YYYYMMDD>
git push --force-with-lease=<branch>:<old-sha> origin bioc-sync:<branch>
```

`<old-sha>` is `git rev-parse origin/<branch>` from before the rebase. After the
push, local branches that track the rewritten one must be reset to it. Check
first that they have no unpushed commits.

## Output Format

- The path of the clone and its `git remote -v`.
- How the author's repository was found, or that there is none.
- Whether the rescue repository was created or already existed.
- A table with each branch checked on `origin` and `author`, its behind and ahead
  counts, and its verdict, with any `+` commits listed below it.
- That `devel` tracks `origin/devel`, so Bioconductor changes are pulled with
  `git pull upstream devel` and finished fixes pushed there with
  `git push upstream devel`.

## Examples

**User**: "Clone MetaNeighbor for rescue"

**Result**: `DESCRIPTION` has no GitHub address and the rescue repository isn't
a fork, so the author's repository comes from the search. The user is asked to
choose between `mm-shah/MetaNeighbor` (not a fork, last push 2019) and
`gillislab/MetaNeighbor` (a fork, last push 2025).
`maggiecrow/MetaNeighbor` is left out, since it has no `DESCRIPTION`.
