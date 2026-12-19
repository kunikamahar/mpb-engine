# mpb-engine

Windows build of the **MPB engine**: Chromium with the
[fingerprint-chromium](https://github.com/adryfish/fingerprint-chromium) patch stack (an ungoogled-chromium fork,
BSD-3-Clause) plus our own patches in `patches/mpb/`. Build scripts come from
[ungoogled-chromium-windows](https://github.com/ungoogled-software/ungoogled-chromium-windows) (BSD-3-Clause).

## How it builds

`Actions > build-x64 > Run workflow`. A full build runs as up to 16 chained jobs on free GitHub Windows runners
(each job has a 6 hour limit and hands its work to the next one), usually 20 to 30 hours in total. The last job
publishes `ungoogled-chromium_<version>_windows_x64.zip` as a GitHub release, and the MPB app installs it from there.

The repository must be public: free Actions minutes for private repositories are far below what a Chromium
build needs.

## Layout

| Path | What it is |
| --- | --- |
| `ungoogled-chromium/` | Submodule: fingerprint-chromium at the tag matching `revision`/Chromium version |
| `patches/ungoogled-chromium/windows/` | Windows build fixes from ungoogled-chromium-windows |
| `patches/mpb/` | MPB patches: per-profile config file, screen size, device memory |
| `patches/series` | Order in which the Windows and MPB patches are applied (after the submodule's own series) |
| `.github/workflows/` | The staged build and the release step |

## Updating to a new Chromium version

1. Move the submodule to the new fingerprint-chromium tag (its source is published about a month after its binaries).
2. Take `build.py`, `downloads.ini`, `flags.windows.gn`, `patches/ungoogled-chromium/windows/` and the workflows
   from the matching ungoogled-chromium-windows tag.
3. Re-check `patches/mpb/` against the new sources, then run the workflow.
