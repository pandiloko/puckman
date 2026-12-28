# puckman

Installs software directly from GitHub repos and release artifacts. I wanted an approach similar to what Arch and AUR provide but for debian based distros: cutting edge versions of software fresh from the repo oven. No nightly builds or compile sources, though. Only official releases. 

The name `puckman` comes after the `pacman` command from Arch and is the original internal name of Pac-Man, the videogame character (a hockey-puck-like shape).

## Current features

- Resolves packages from a configured list (`packages.txt`) or lets you search GitHub.
- It smartly identifies the appropriate installer from the list of release artifact (don't get carried away, this intelligent detection is just a bunch of 'ifs'). 
- Fallback to manual selection whenever the detection fails, but saves the selection and uses it for future updates comparing artifacts using levenshtein algorithm
- Supports install paths for `.deb`, archives (`zip`, `tar.*`, `bz2`), and executable/script artifacts.
- Supports pip-based installs when a package entry is configured with a pip command.
- Records install manifests (v3.0+) under `PUCKMAN_STATE` (default `/var/lib/puckman/installed/`) so uninstalls are reversible.
- Provides dependency bootstrap via `requirements` action with interactive confirmation.
- Filters noise assets (checksums, signatures, sbom, `.mcpb`) out of listings and artifact heuristics. Configure via `PUCKMAN_ASSET_EXCLUDE_SUFFIX`.

## Usage

```bash
puckman <action> [package]
```

Actions:

- `ls` / `list`
  - List available packages (and cached descriptions/stars).
- `install <package>`
  - Install package from list or direct owner/repo match.
- `uninstall <package>` (aliases: `remove`, `delete`)
  - Remove installs recorded by manifests.
- `search <term>` (aliases: `query`, `find`)
  - Search GitHub repos, select one, then install.
- `update` (alias: `upgrade`)
  - Update puckman itself (git pull or remote script replacement).
- `requirements` (aliases: `deps`, `install-deps`)
  - Install required and recommended runtime dependencies after confirmation.
- `<package>`
  - No explicit action: treated as `install <package>`.

## Asset filtering

Assets whose filename ends with a known noise suffix are hidden from release listings and ignored by the artifact heuristics. Default suffixes:

```
sha256 sha512 sha1 md5 asc sig gpg minisig sbom mcpb exe msi msix dmg pkg apk
```

Override the list in `puckman.conf` or the environment (space or comma separated):

```
PUCKMAN_ASSET_EXCLUDE_SUFFIX="sha256 mcpb exe"
```

Setting it empty shows all assets. If the filter would hide every asset of a release, the full list is shown instead.

Assets built for a foreign CPU architecture (e.g. `arm64` files on an x86_64 machine) are also hidden, detected from `uname -m`. Disable with:

```
PUCKMAN_ASSET_FILTER_ARCH=0
```

Assets for foreign operating systems (`darwin`, `apple`, `macos`, `osx`, `windows`, `win32`, `win64`, `android`, BSDs, etc.) are hidden as well. Disable with:

```
PUCKMAN_ASSET_FILTER_OS=0
```

GNU (glibc) builds are preferred over musl when both match your architecture; musl targets musl-based distros like Alpine and is only used as a last resort.

## Dependency bootstrap

You can install all required + recommended packages with:

```bash
sudo apt update && sudo apt install -y file jq wget python3 sudo coreutils bzip2 unzip bsdextrautils python3-pylev
```

Or run:

```bash
sudo puckman requirements
```

`python3-pylev` is recommended (faster artifact matching) but not strictly required.

## Uninstall behavior (manifest-based)

Each successful install writes a JSON manifest in `PUCKMAN_STATE`. `puckman uninstall <name>` only removes what was recorded:

- `.deb`: purged with `apt-get purge`
- file installs: only tracked paths under `/usr/local/bin`
- pip installs: uses the same pip command that was recorded

Older/manual installs are not tracked and are not removed automatically.
