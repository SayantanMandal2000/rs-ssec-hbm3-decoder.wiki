# Getting Started

Everything runs on Linux. On Windows, use **WSL 2 with Ubuntu**.

## 1. WSL (Windows only)
In PowerShell as administrator:
```powershell
wsl --install -d Ubuntu-24.04
```
Restart, open *Ubuntu*, create a user.

> **Where to clone.** Inside the Linux home (`~`) is fastest and avoids every path problem.
> A clone on a Windows drive (`/mnt/d/...`) also works, including folder names with
> spaces, but builds are slower and git cannot store the executable bit there (see
> [[Troubleshooting]]).

## 2. System packages
```bash
sudo apt update
sudo apt install -y git make curl unzip python3-venv python3-pip iverilog lcov
```
`iverilog` from apt is the one cocotb uses (the OSS CAD Suite one cannot load the system
Python library, see [[Troubleshooting]]). `lcov` gives the HTML coverage report.

## 3. Clone and set your identity
```bash
cd ~
git clone https://github.com/SayantanMandal2000/rs-ssec-hbm3-decoder.git
cd rs-ssec-hbm3-decoder
git config core.autocrlf false
git config pull.rebase true
git config user.name  "Your Name"
git config user.email "you@example.com"      # an email verified on your GitHub account
```

## 4. Python environment
Keep it in the Linux home, even if the repo is on a Windows drive:
```bash
python3 -m venv ~/.venvs/rs-ssec
source ~/.venvs/rs-ssec/bin/activate
pip install -e ".[dev]"
```

## 5. OSS CAD Suite (Yosys, ABC, SymbiYosys, Verilator, solvers, slang plugin)
```bash
cd ~
curl -fsSL -o oss.tgz "$(curl -fsSL https://api.github.com/repos/YosysHQ/oss-cad-suite-build/releases/latest \
  | grep -o 'https://[^"]*oss-cad-suite-linux-x64[^"]*\.tgz' | head -1)"
tar -xzf oss.tgz && rm oss.tgz
echo 'export PATH="$HOME/oss-cad-suite/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```
Optional: **Verible** – download `verible-*-linux-static-x86_64.tar.gz` from
github.com/chipsalliance/verible/releases, untar, add its `bin/` to `PATH`.

## 6. Check the toolchain
```bash
which python yosys yosys-abc sby verilator iverilog
ls ~/oss-cad-suite/share/yosys/plugins/      # slang.so should be listed
```

## 7. First run
```bash
cd ~/rs-ssec-hbm3-decoder
source ~/.venvs/rs-ssec/bin/activate
make test lint-py sim        # ~1 minute
make logs                    # PASS table
```
Then see [[Running the Flow]].

## Every new terminal
```bash
cd ~/rs-ssec-hbm3-decoder && source ~/.venvs/rs-ssec/bin/activate
```
Shortcut: `echo 'alias rsd="cd ~/rs-ssec-hbm3-decoder && source ~/.venvs/rs-ssec/bin/activate"' >> ~/.bashrc`

## Docker instead
```bash
make docker
docker run --rm -v "$PWD":/work -w /work rs-ssec-dev make test sim cocotb oss
```
