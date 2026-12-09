# Troubleshooting

Every problem we have hit so far, with its cause and fix. Newest fixes are already in the
repository; this page explains them when you see the symptom again.

## Local environment
### `GNU Make cannot build in directories containing spaces` (Verilator)
**Cause:** repo cloned under a path with spaces (`/mnt/d/BITS HYD …`); Verilator's
generated Makefile cannot handle it.
**Fix:** built in. Objects go to `~/.cache/rs-ssec/`. Or clone into `~`.

### `ERROR: File 'HYD' not found or is a directory` (Yosys)
**Cause:** absolute paths with spaces written into generated Yosys scripts.
**Fix:** built in. Scripts use repo-relative paths; SymbiYosys uses a space-free alias.

### `No rule to make target 'HYD', needed by 'sim_build/…/sim.vvp'` (cocotb)
**Cause:** cocotb's Makefile turned the absolute path into source paths.
**Fix:** built in. Relative sources, build dir in `~/.cache/rs-ssec/cocotb/`.

### `libpython3.12.so: undefined symbol: XML_SetHashSalt16Bytes` (cocotb)
**Cause:** the OSS CAD Suite `vvp` runs with its own older libraries and cannot load the
system Python library that cocotb embeds.
**Fix:** `sudo apt install iverilog`; cocotb then uses `/usr/bin/iverilog` automatically.
One-off: `make cocotb ICARUS_BIN_DIR=/usr/bin`.

### `VVP input file 14.0 can not be run with run time version 12.0`
**Cause:** an old `.vvp` built by a different Icarus version was reused.
**Fix:** built in (build dir named by Icarus version). Once: `make clean` or
`rm -rf ~/.cache/rs-ssec/cocotb verif/cocotb/sim_build`.

### `==: command not found` or other odd shell errors
Something extra was pasted with a command. Copy only the command line.

### `.venv/bin/activate: No such file or directory`
Create the environment: `python3 -m venv ~/.venvs/rs-ssec && source ~/.venvs/rs-ssec/bin/activate && pip install -e ".[dev]"`.

### `yosys`, `verilator`, `sby` not found
`source ~/.bashrc`, or add `export PATH="$HOME/oss-cad-suite/bin:$PATH"` to it.

## CI
### `The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04`
**Cause:** `ubuntu-latest` moved to an image without Python 3.9.
**Fix:** done. Matrix is 3.10/3.12, runners pinned to `ubuntu-24.04`.

### Every EDA job fails on GitHub but everything passes locally (`Permission denied`)
**Cause:** on a Windows drive (`/mnt/d`) git cannot record the executable bit, so a new
script was committed as non-executable.
**Fix:** done for `logrun.sh`. The Makefile calls scripts through `bash`. For any new
script: `git update-index --chmod=+x <file>` and check with `git ls-files -s <file>` (`100755`).

### cocotb reference run fails: `uncorrectable = 0, model True`
**Cause:** both cocotb configurations shared one build directory, so the reference run
reused the other configuration's netlist.
**Fix:** done. One build directory per configuration.

### `evg19 … proof did time out`
Not a mismatch. See [[Equivalence Checking]]: ABC engine, or `TIMEOUT=7200`.

### Formal: `$past is only allowed in clocked blocks`; Verilator: `syntax error, unexpected ref`
Both fixed (registered reset, instances `u_dut`/`u_ref`). If they reappear, a new change
reintroduced the pattern.

### sky130: `curl: (22) … 404` / `SKIPPED: no sky130 Liberty file`
The Liberty file only exists after a PDK install: `pip install volare && volare enable
--pdk sky130 <version>`, then `PDK_ROOT=~/.volare make sky130`. Without it the job skips.

## Git
### `remote: Repository not found`
The remote URL does not match the GitHub repo name, or the repo does not exist yet.
`git remote -v`; fix with `git remote set-url origin https://github.com/<user>/<repo>.git`.

### `Author identity unknown` / `empty ident name not allowed`
Set the identity for this repo (see [[Contributing Workflow]]):
`git config user.name "…" && git config user.email "…"`.

### `! [rejected] … (fetch first)` then `Need to specify how to reconcile divergent branches`
Someone pushed to the same branch. Check it, then rebase:
```bash
git log --oneline -3 origin/<branch>
git config pull.rebase true && git pull && git push
```
On a conflict: fix the files, `git add`, `git rebase --continue`; or `git rebase --abort`.

### Commits show the wrong person, or a co-author you did not want
Wrong name/email at commit time. Fix future commits with `git config`; rewriting history
needs a force-push, so agree on it with the other maintainer first.

### `patch does not apply`
Already applied (`git apply --check -R file.patch` prints nothing), or applied out of order
(see `supplements/README.md`).
