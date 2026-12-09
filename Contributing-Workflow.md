# Contributing Workflow

Two maintainers: **Riya Das** and **Sayantan Mandal**. Nobody pushes to `main` directly.
Rules and style: [CONTRIBUTING.md](https://github.com/SayantanMandal2000/rs-ssec-hbm3-decoder/blob/main/CONTRIBUTING.md).

## Identity (once per clone)
The repository stores no identity. Each person sets their own in their clone:
```bash
# Riya
git config user.name "Riya Das" && git config user.email "riyadasmailbox6@gmail.com"
# Sayantan
git config user.name "Sayantan Mandal" && git config user.email "sayantanmandalpiku@gmail.com"
git config user.name && git config user.email        # check before committing
```
The email must be verified on the person's GitHub account for commits to link to them.
If both of you use one machine, switch these before each commit.

## Branches
| Prefix | Use |
|---|---|
| `sm/<topic>` | Sayantan's work |
| `rd/<topic>` | Riya's work |
| `docs/<topic>` | documentation only |

## Making a change
```bash
git switch main && git pull
git switch -c rd/<topic>                      # or sm/<topic>
# ... edit ...
make lint-py test sim                         # always
make cocotb elab lint sim-verilator equiv formal   # for RTL changes
git add -A && git status                      # no logs/, build/ or *.patch in the root
git commit -m "feat(rtl): short description"  # Conventional Commits
git push -u origin rd/<topic>
```
Then on GitHub: **Compare & pull request** → describe the change → request the other
maintainer as reviewer.

## Commit messages
[Conventional Commits](https://www.conventionalcommits.org/): `type(scope): summary`, body
explains *why*.

| Type | For |
|---|---|
| `feat` | new capability (`feat(flow): slang elaboration`) |
| `fix` | bug fix (`fix(ci): run logrun.sh via bash`) |
| `docs` | documentation only |
| `test`, `verif` | tests, testbenches, formal |
| `refactor`, `ci`, `chore` | no behaviour change |

## Review and merge
1. CI must be green (both workflows).
2. The other maintainer reviews and approves.
3. **Squash and merge**: one commit on `main` per PR. Keep the `Co-authored-by:` line
   GitHub adds when both of you committed on the branch.
4. Delete the branch; locally `git switch main && git pull`.

## Branch protection (Settings → Branches → `main`)
- Require a pull request with 1 approval, dismiss stale approvals
- Require status checks: the CI jobs (and EDA jobs once `EDA_BLOCKING=true`)
- Require linear history, conversation resolution; no force-push, no deletion

## Record the change
For a fix worth explaining, add it to `supplements/`:
```bash
git format-patch -1 --stdout > supplements/patches/NN-short-name.patch
```
and add a row to `supplements/README.md` (problem → change → files).

## Releases
Bump the version in `pyproject.toml`, add a `CHANGELOG.md` entry, merge, then:
```bash
git switch main && git pull
git tag -a vX.Y.Z -m "vX.Y.Z" && git push origin vX.Y.Z
```
The Release workflow builds the IP bundle and attaches it to the GitHub Release.
