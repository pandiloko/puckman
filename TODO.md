# TODO / project assessment

## Assessment (2026-12-28)

puckman's niche: an AUR-like experience for Debian — cutting-edge versions
straight from upstream GitHub releases, prebuilt artifacts only, with a
curated `packages.txt`, heuristic artifact detection, saved manual picks
matched by Levenshtein, and reversible install manifests. Single-file bash,
no daemon, no runtime language. Mature alternatives exist (Homebrew/Linuxbrew,
deb-get, nix/Guix, flatpak/snap, eget/webi, makedeb/MPR) but none combine
curation + remembered picks + manifests + zero runtime; switching costs
exceed any gain. Keep it.

## Open items

- [ ] Verify downloads against checksum assets (`.sha256` etc.) when the
      release provides them. The asset filters now hide these files; use one
      to verify the downloaded artifact before installing.
- [ ] Add a bulk "update all installed packages" action. The manifests under
      `PUCKMAN_STATE/installed/` already record repo and artifact for every
      install; enough to re-run the install flow per package.
- [ ] Decide the fate of the RPM paths. `get_download_link` selects `.rpm`
      when dnf/yum exist, but the install switch handles only `.deb`,
      archives, and raw binaries — on an RPM distro puckman downloads the
      file and then stalls. Either finish RPM install support or remove the
      vestigial matching, since target systems are Debian-based.
- [ ] Consider promoting the gnu-over-musl preference from `.deb` heuristic
      coverage to generic binary assets as well.
