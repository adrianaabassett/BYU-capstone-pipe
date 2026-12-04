# BYU-capstone-pipe

An OS-agnostic, portable, extensible 3D pipeline for the BYU Center for Animation's Capstone film.

`BYU-capstone-pipe` is currently being used on Windows 11 and EL9 systems. It should also be functional on macOS systems, but that has not been tested thoroughly.

## Repo structure

```
BYU-capstone-pipe/
├── desktop_launchers      # .desktop files for the DCC launchers; installed via install_desktop_launchers.py
├── install_desktop_launchers.py
├── LICENSE
├── resources              # First-party non-Python data (OCIO, USD kinds, icons, splash, hdri, tex, sbs)
├── src
│   ├── env.py.md         # How to set up env.py
│   ├── __main__.py       # Entry point; dispatches to dcc.<name>.launch.<Dcc>Launcher
│   ├── sitecustomize.py
│   ├── framework         # DCCLauncher / DCCRuntime ABCs + dispatch + concrete launcher base
│   ├── core              # Cross-DCC platform code (asset, shot, versioning, telemetry, etc.)
│   └── dcc               # Per-DCC integrations (launch.py + runtime.py + site/ + third_party/)
├── telemetry-backend     # Postgres/Grafana configuration
├── pyproject.toml
└── README.md

```

## Setting up a copy of `BYU-capstone-pipe`

1. Fork this repo and clone it to the production location.
2. Create an `src/env.py` file following the specifications in `src/env.py.md`. This will get things like ShotGrid auth set up, and provide OS-specific DCC executable paths.
3. Run `uv sync` (or `.githooks/update-venv`) from the **root directory** to set up the project environment. Do not run this inside the `src/` folder.
4. Clone branches for development locally, copy over the env files and get to work!

## Setting up a local dev environment (Windows / PowerShell)

1. **Check for and generate a GitHub SSH key**
* First, check if you already have a key by running:
```powershell
Get-ChildItem ~/.ssh

```


* If you do not have an `id_ed25519.pub` or similar key, generate one:
```powershell
ssh-keygen -t ed25519 -C "yourgithubemail@email.com"

```


* Press **Enter** to accept the default file path when prompted, and optionally enter a passphrase.
* Print your public key to the screen:
```powershell
cat ~/.ssh/id_ed25519.pub

```


* Go to [https://github.com/settings/keys](https://github.com/settings/keys) and add the contents of your `.pub` file as a **New SSH key**.


2. **Make a local copy of the git repo**
```powershell
cd ~\where\you\want\the\repo
git clone --recurse-submodules git@github.com:adrianaabassett/BYU-capstone-pipe.git
cd BYU-capstone-pipe

```


3. **Configure the git repo to use our git hooks**
```powershell
git config --local core.hooksPath .githooks/

```


4. **Set up the project environment**
* Create your `src/env.py` file following the instructions in `src/env.py.md`.
* Ensure you are in the root repository folder (`BYU-capstone-pipe`), then install the dependencies(you may need to install uv):
```powershell
uv sync

```


*(Note: Running this command inside the `src/` directory will break the environment setup. If you do this by accident, delete `src/.venv` and `src/uv.lock` and re-run in the root directory).*


5. **Check out a dev branch**
Create a new branch for the feature you are working on:
```powershell
git checkout -B feature-name-yourname 
# don't need -B if the branch already exists
git push --set-upstream origin feature-name-yourname

```



## Code Style

For this project, we are using the Black style of Python formatting. There is a Git pre-commit hook that will automatically run the `ruff` formatter on your code whenever you make a commit. If it changes any of your formatting it will print a message that looks like this:

```
Formatting with ruff...
3 files reformatted, 12 files left unchanged

```

After that, you can amend your commit to include the changes that `ruff` made with:

```bash
git add <changed files here>
git commit --amend

```

This should generally be avoided, but if you need to override the Black style for some reason, use the following comments to suppress `ruff`:

```python
...
# fmt: off
unformatted code here
# fmt: on
...

```

## Type Checking

Type checking is enforced with `ty` in both pre-commit and CI.

Run it manually from repo root with:

```bash
uv run ty check --no-progress

```

## Project lineage

`BYU-capstone-pipe` is part of a long-running lineage of BYU Animation pipeline repositories. Each capstone pipeline has inherited ideas, conventions, tools, infrastructure, or hard-earned lessons from the projects before it, even when the implementation was largely rewritten.

A `*` indicates a substantial ground-up rewrite.

* [`BYU-capstone-pipe`](https://github.com/adrianaabassett/BYU-capstone-pipe)
* descended from [`sandwich-pipeline`](https://github.com/joseph-wardle/sandwich-pipeline/tree/prod)
* descended from [`bobo-pipeline`](https://github.com/DallinClark/bobo-pipeline/tree/prod)
* descended from [`dungeon-pipeline`](https://github.com/scottdmilner/dungeon-pipeline/tree/prod) `*`
* descended from [`accomplice_pipe`](https://github.com/Student-Accomplice-Pipeline-Team/accomplice_pipe) `*`
* descended from [`unfamiliar_pipe`](https://github.com/gabrieljreed/unfamiliar_pipe) `*`
* descended from [`BYU_anm_pipeline`](https://github.com/smartins1234/BYU_anm_pipeline) `*`
* descended from [`dccpipe`](https://github.com/byu-animation/dccpipe/tree/master)
* descended from earlier BYU Animation pipeline projects in the [`byu-animation`](https://github.com/byu-animation) organization
