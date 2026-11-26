# nanobind: the cscosine fork

nanobind, as built and released by [third_party_base_libs](https://github.com/cscosine/third_party_base_libs) for the
cscosine projects: the upstream release plus a few commits of ours on top. This folder is ours; the rest of the
repository is upstream.

| | |
|---|---|
| Upstream | <https://github.com/wjakob/nanobind> |
| Base | upstream tag `v3.1.0` (also in this repository) |
| Our changes | `git log v3.1.0..main` |
| Our releases | tags `v3.1.0-cs.<n>`, see [CHANGELOG.md](CHANGELOG.md) |
| License | upstream's (BSD-3-Clause) |

## Our changes

| Commit | Files | Why |
|---|---|---|
| robin_map vendored: plain files instead of the git submodule | `ext/robin_map/`, `.gitmodules` | csorchestrator clones without submodules; the files of the pinned commit (4ec1bf1) |
| csCMake presets: the fork built with the csCMake presets on every platform | `CMakePresets.json`, `csCMakeProjectSetup.json` | Built with the csCMake presets; no tests (they need Python) |
| cscosine/: where the fork comes from | `cscosine/README.md`, `CHANGELOG.md` | Where the fork comes from, what we change, why |

Upstream's `.github/` stays as it is: GitHub Actions is disabled on this repository.

The package is what upstream installs: the headers, the sources and `nanobind-config.cmake`, compiled by the consumer
(`find_package(Python … Development.Module)` first, then `find_package(nanobind CONFIG)`,
`nanobind_add_module`).

## Syncing with a new upstream release

Fetch the new upstream tag (`git fetch https://github.com/wjakob/nanobind.git refs/tags/<new>:refs/tags/<new>`), rebase
our commits on it (`git rebase --onto <new> v3.1.0 main`); in the robin_map commit take the files of the commit the new
release pins; drop what upstream has absorbed, build through third_party_base_libs, then tag `v<new without v>-cs.1`.
