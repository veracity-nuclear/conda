# Veracity Nuclear conda channel

Installs **VCS**, Veracity Nuclear's reactor physics code, on Windows (through WSL)
and Linux. No compiler, Docker or administrator rights are needed inside Linux.

The package here is a small launcher. VCS itself is a private container image on
GitHub, which the launcher downloads the first time you run it. Installing the
package is open to everyone; **running VCS needs access from Veracity Nuclear**.

> **Status:** there is no official release yet. The current version is a build of VCS
> as it is being developed; its date and source commit are in the version number.

## Before you start

- A 64-bit Intel or AMD computer with Linux, or Windows with WSL 2. To add WSL, run
  `wsl --install` in PowerShell as administrator, restart, and open Ubuntu.
- conda. If you have none, install [Miniforge](https://conda-forge.org/download/)
  inside Linux, not in Windows.
- A GitHub account that has been given access to the VCS image.
- Your own copy of the cross-section libraries, for decks that use them. They are not
  included.

## Install

```bash
conda create -n vcs -c https://veracity-nuclear.github.io/conda -c conda-forge vcs
```

```bash
conda activate vcs
```

If you already have an environment called `vcs`, use another name after `-n`.

## Log in (once)

1. Make a [GitHub token](https://github.com/settings/tokens/new?scopes=read:packages&description=vcs)
   with the scope `read:packages`. It must be a **classic** token.
2. Log in with your GitHub user name and paste the token. Nothing shows as you paste.

```bash
vcs-container login YOUR_GITHUB_NAME
```

The token is saved unencrypted in `~/.apptainer`, readable only by you. Other logins
(`docker`, `gh`) do not count here.

## Run

Say where your cross-section libraries are. Add this line to `~/.bashrc` to keep it:

```bash
export VCS_DATA=/path/to/the/libraries
```

Then run a deck. The first run downloads the image, a few hundred MB:

```bash
vcs run deck.inp
```

`vcs run` starts as many parallel ranks as the deck's `[MPACT] num_space`. Do not use
your own `mpirun`: VCS brings its own, inside the image.

Your home directory, the current directory and, on WSL, the Windows drives under `/mnt`
are visible to VCS. Runs are faster from a Linux folder than from `/mnt/c`.

| Command | What it does |
|---|---|
| `vcs`, `vcs_diff`, `vcs_summary`, `react2xml`, `apex` | VCS's own commands |
| `vcs-container info` | shows the version, the image and your `VCS_DATA` |
| `vcs-container pull` | downloads the image now |
| `vcs-container shell` | opens a shell inside the image |
| `vcs-container logout` | forgets your login |

## Update or remove

```bash
conda update -n vcs -c https://veracity-nuclear.github.io/conda -c conda-forge vcs
```

Each version downloads its own image to `~/.local/share/vcs-container`. Old `.sif` files
there can be deleted.

```bash
conda env remove -n vcs
```

## If something goes wrong

| You see | What to do |
|---|---|
| An update says everything is installed, but there is a newer version | conda is using a list it saved earlier. Run `conda clean --index-cache -y` and update again. |
| `unauthorized` or `invalid username/password` | You are not logged in. Run `vcs-container login`. |
| `DENIED` while logging in | GitHub refused the token. Check that it is classic, has `read:packages` and has not expired. |
| The login works but the download is refused | Your account has no access to the image. Ask Veracity Nuclear. |
| `cannot find cross-section library` | Set `VCS_DATA` to the directory that holds the library. |
| `cannot be started by the host's MPI` | Use `vcs run deck.inp` instead of `mpirun`. |
