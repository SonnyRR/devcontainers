# 📦 VK's Devcontainers

This repository contains personal container images for Devcontainers, tailored for
AI-assisted .NET/NodeJS software development. It aims to provide a reproducible
& standardized `Linux` development environments.

[![vkotzsev/opensuse-tumbleweed](https://img.shields.io/docker/v/vkotzsev/opensuse-tumbleweed/latest?label=vkotzsev%2Fopensuse-tumbleweed&logo=docker)](https://hub.docker.com/r/vkotzsev/opensuse-tumbleweed) [![vkotzsev/opensuse-leap](https://img.shields.io/docker/v/vkotzsev/opensuse-leap/latest?label=vkotzsev%2Fopensuse-leap&logo=docker)](https://hub.docker.com/r/vkotzsev/opensuse-leap) [![vkotzsev/ubuntu-lts](https://img.shields.io/docker/v/vkotzsev/ubuntu-lts/latest?label=vkotzsev%2Fubuntu-lts&logo=docker)](https://hub.docker.com/r/vkotzsev/ubuntu-lts)

## 🧰 Toolchains

The full toolchain (language runtimes, SDKs, CLIs, shell, editor tooling, certificate
trust, etc.) is **installed at image build time inside the `Dockerfile`** and shipped
as part of the published image. I deliberately **do not** rely on the devcontainer
spec's [Features](https://containers.dev/features) mechanism to provision the core
toolchain at container-create time.

This is intentional. Baking the toolchain into the build phase gives us:

- **Reproducibility.** A tagged image (e.g. `opensuse-tumbleweed:2026.02.12.1`) is
  byte-identical for every developer who pulls it. No drift from upstream Features
  picking up a new version on a Monday morning.
- **Fast container startup.** No multi-minute per-create install step - the container
  is ready as soon as it's pulled.
- **Single auditable supply chain.** Every install command, package version, signing
  key, and trust root lives in the `Dockerfile` in this repo, is reviewed via PR, and
  is built, vulnerability-scanned, and auto-patched in CI (see
  [🛡️ Security scanning & patching](#-security-scanning--patching)). No opaque
  per-feature install scripts run on the developer's machine.
- **Version pinning via the image tag**, not via a moving Feature version.

Devcontainer Features remain a perfectly valid escape hatch for **project-specific
additions** that don't belong in the shared base image (see
[Add a devcontainer template to your project](#2️⃣-add-a-devcontainer-template-to-your-project)).
The core toolchain, however, always comes from the image - for example,
Docker-outside-of-Docker (the `docker` CLI client plus a bind-mounted host socket) is
baked into every flavor rather than pulled in via the `docker-outside-of-docker` Feature.

## 🧩 Version management with `asdf`

`Node.js` is managed with [asdf](https://asdf-vm.com/) (Go rewrite). Tumbleweed takes
it from the official zypper repo (`0.20.2`); Leap and Ubuntu pin the `v0.20.2` release
binary because their official repos do not package it. To bump the binary, change
the `ASDF_VERSION` ARG at the top of those two Dockerfiles; Tumbleweed follows the
distro package. Its shim directory is on the image's `PATH` via `ENV`, so **no shell
integration is needed** - `node`, `npm` and `pnpm` work in VS Code tasks, debuggers,
devcontainer lifecycle hooks and `docker exec`, not just in interactive terminals.

The images ship replaceable defaults under `/etc/asdf`, symlinked into the `developer`
home. They are starting points, not locks:

| Home symlink | Image default | Purpose |
| --- | --- | --- |
| `~/.tool-versions` | `/etc/asdf/.tool-versions` | `nodejs 24` - a major-line pin; asdf resolves the newest release in that line at install time, with no build-time lookup |
| `~/.default-npm-packages` | `/etc/asdf/.default-npm-packages` | `corepack@latest`, `@opencode/cli`, `@anthropic-ai/claude-code`, `tree-sitter-cli` - installed by `asdf install nodejs` |
| `~/.asdfrc` | `/etc/asdf/.asdfrc` | `legacy_version_file = yes`, keeping `.nvmrc`/`.node-version` switching |

Your dotfiles can replace any symlink with a plain `ln -sf` (then run `asdf install`
to apply it), or you can extend the default by editing the file under `/etc/asdf`
in place. A project's own
`.tool-versions` (or `.nvmrc`/`.node-version`) still takes precedence over the home
default.

Runtime pins are kept in `Shared/asdf/.tool-versions` (baked to
`/etc/asdf/.tool-versions`): change `nodejs 24` there to move to another major line.
There is no build-time version lookup - asdf resolves the newest release within the
pinned line. Dependabot only tracks the Dockerfile base images; it cannot update
`.tool-versions` ([dependabot-core#1033](https://github.com/dependabot/dependabot-core/issues/1033)),
so this pin is bumped by hand for now. Future `erlang`/`elixir` pins belong in the
same file; the image build still installs only nodejs until their build dependencies
are added.

Only the **nodejs** plugin is installed by default. To add another runtime, add its
pin to `.tool-versions`, install its plugin, then run `asdf install`; note that
Erlang/OTP is compiled from source via `kerl` and needs distro build dependencies:

```sh
asdf plugin add erlang https://github.com/asdf-vm/asdf-erlang.git
asdf plugin add elixir https://github.com/asdf-vm/asdf-elixir.git
asdf install
# after installing an executable outside asdf (npm -g, mix escript.install, corepack):
asdf reshim nodejs   # or: asdf reshim elixir
```

`ASDF_DATA_DIR` is `~/.asdf` (set via `ENV`), and `ASDF_<TOOL>_VERSION` can be used
per process to override `.tool-versions` without editing a file.

## 🐳 Images

> [!NOTE]
> 📄 **Every flavor below ships a ready-to-use `devcontainer.json` template** under
> its `<flavor>/.devcontainer/devcontainer.json`. The template wires up the published
> image with sensible defaults (non-root `developer` user, `Fish` as the default
> VS Code terminal, persistent `Fish` history & XDG cache volumes plus shared
> logins/caches volumes (Claude Code, GitHub CLI, Azure CLI, NuGet, npm),
> Docker-outside-of-Docker wiring with engine-aware `Testcontainers` host overrides, a
> tuned `NODE_OPTIONS` heap, and a
> curated set of VS Code extensions for `.NET`, web, and GitHub workflows). It is
> intended as a **starting point**: you can freely extend it with any property from the
> [`devcontainer.json` reference](https://containers.dev/implementors/json_reference/) -
> additional [`mounts`](https://containers.dev/implementors/json_reference/#mounts)
> (bind mounts, named volumes, `tmpfs`), extra `forwardPorts`, `postCreateCommand`
> hooks, `containerEnv`/`remoteEnv` variables, and so on. If you need a tool that
> isn't in the base image, you can also layer on a project-specific
> [Dev Container Feature](https://containers.dev/features) - but note that the **core
> toolchain itself is intentionally baked into the image at build time, not provisioned
> via Features** (see [Toolchains](#-toolchains)).
> You can drop the template straight into a project at `.devcontainer/devcontainer.json` -
> see [Add a devcontainer template to your project](#2️⃣-add-a-devcontainer-template-to-your-project)
> and each flavor's own README for the full breakdown.

### 🦎 OpenSUSE Tumbleweed

| Metadata              | Value                                                 |
| --------------------- | ----------------------------------------------------- |
| Author                | `Vasil Kotsev`                                        |
| Path                  | `OpenSUSE/Tumbleweed/`                                |
| Devcontainer template | `OpenSUSE/Tumbleweed/.devcontainer/devcontainer.json` |

The current image is based on `opensuse/tumbleweed:latest` and includes:

- Microsoft package repo: configured for `OpenSUSE` to install `.NET` packages
- Sensible defaults & toolchains for `.NET` and `Node.js` environments

#### 🧾 Installed Software

- Certificate and `TLS` tooling:
  - `CA certificates`
  - `Mozilla CA bundle`
  - `Curl`
  - `OpenSSL`
  - `GPG` (signing & key management)
- System and privilege tools:
  - `sudo`
  - `patterns-devel-base-devel_basis`
  - `glibc`
  - `ICU`
  - `btop`
- Source control and remote access:
  - `Git`
  - `GitHub CLI`
  - `OpenSSH`
  - `Lazygit`
  - `Git Credential Manager` (`git-credential-manager`, configured via your own
    `~/.config/git/config` - see [Git Credential
    Manager](#-git-credential-manager))
- Terminal and shell experience:
  - `fish`
  - `fzf` (w/shell completion)
  - `ripgrep` (w/shell completion)
  - `fd` (w/shell completion)
  - `zoxide`
  - `tmux`
  - `ncdu`
- Developer `CLI` and editors:
  - `jq`
  - `awk` (GNU `gawk`)
  - `Neovim`
  - `SQLite`
  - `tree-sitter-cli` (global `npm` install)
- File management & archives:
  - `Yazi`
  - `7-Zip`
  - `file`
- Media & document tools:
  - `FFmpeg`
  - `Poppler` PDF tools (`poppler-tools`)
- Language and platform toolchains:
  - `Python 3.14`
  - `.NET SDK 10.0`
  - `.NET SDK 11.0`
  - `Node.js LTS` (via `asdf`)
  - `pnpm` (via `corepack`)
  - `LuaJIT`
  - .NET global tools:
    - `dotnet-ef`
    - `dotnet-outdated-tool`
    - `gitversion.tool`
    - `fallout.globaltool`
    - `ilspycmd`
    - `easydotnet`
    - `git-credential-manager`
    - `roslyn-language-server` (prerelease)
    - `sharpdbg.cli`
- Cloud and secrets tooling:
  - `Azure CLI`
  - `SOPS`
- Container tooling:
  - `Docker (DooD)`
- Browser/runtime dependencies:
  - `GNOME Keyring`
  - Browser runtime support libraries (graphics/audio/X11/font stack)
- AI developer tooling:
  - `OpenCode V2` (global `npm` install of `@opencode/cli`)
  - `Anthropic Claude Code CLI` (global `npm` install)

Note: the base image `opensuse/tumbleweed:latest` may include additional preinstalled OS packages not listed above.

### 🦎 OpenSUSE Leap

| Metadata              | Value                                           |
| --------------------- | ----------------------------------------------- |
| Author                | `Vasil Kotsev`                                  |
| Path                  | `OpenSUSE/Leap/`                                |
| Devcontainer template | `OpenSUSE/Leap/.devcontainer/devcontainer.json` |

A variant of the image above, based on the stable `opensuse/leap:16.1` release
rather than the rolling `Tumbleweed` base. It provisions the same corporate trust
setup, Microsoft package repo, toolchains, and developer defaults - and ships an
equivalent ready-to-use `devcontainer.json` template. See `OpenSUSE/Leap/README.md`
for the full breakdown.

### 🐧 Ubuntu LTS

| Metadata              | Value                                        |
| --------------------- | -------------------------------------------- |
| Author                | `Vasil Kotsev`                               |
| Path                  | `Ubuntu/LTS/`                                |
| Devcontainer template | `Ubuntu/LTS/.devcontainer/devcontainer.json` |

A Debian-family variant based on `ubuntu:26.04`, providing the same corporate trust
setup, toolchains, and developer defaults (`developer` user, `Fish` shell) as the
images above, and a matching ready-to-use `devcontainer.json` template. Key distribution
differences: `.NET 10` is installed from Ubuntu's own apt feed and `.NET 11` from
Ubuntu's `dotnet/backports` PPA (Microsoft no longer publishes `.NET` to
`packages.microsoft.com` for Ubuntu 24.04+), the `Azure CLI` is installed
via Microsoft's maintained installer, and `asdf`/`sops` are pulled as release binaries
since they are not packaged in apt. See `Ubuntu/LTS/README.md` for the full breakdown.

## 🔐 Git Credential Manager

Every flavor installs
[Git Credential Manager](https://github.com/git-ecosystem/git-credential-manager)
(GCM) as a global `.NET` tool. The images configure nothing themselves - add this to
your own `~/.config/git/config` (VS Code copies the host git config into the container
at create time; nothing is bind-mounted):

```ini
[credential]
    helper =
    helper = /home/developer/.dotnet/tools/git-credential-manager
    credentialStore = plaintext
```

- The empty `helper =` drops any system-level helper. It must live in your file, not
  `/etc/gitconfig`, because Git reads system config first and appends global config after.
- `credentialStore = plaintext` writes to `~/.gcm/store` at mode `0700`. GCM has no
  default store on Linux, so without it credential writes fail; use `cache` to store
  nothing.
- The path is the `dotnet tool install -g` location; adjust it if you build with a
  non-default `USERNAME`.

The first HTTPS clone or push triggers GCM's sign-in flow. Credentials are not persisted
by default - add a volume for `/home/developer/.gcm` to keep them across recreations.
The images pre-create that directory so the volume is not seeded `root`-owned.

## 🏷️ Image Tags

Each flavor is published to `docker.io/vkotzsev/<image>` with the following stable
tags built from `main`:

| Flavor              | Image                 | Stable tags                                |
| ------------------- | --------------------- | ------------------------------------------ |
| OpenSUSE Tumbleweed | `opensuse-tumbleweed` | `latest`, `YYYY.MM.DD.N` (dated snapshots) |
| OpenSUSE Leap       | `opensuse-leap`       | `latest`, `16.1`                           |
| Ubuntu LTS          | `ubuntu-lts`          | `latest`, `26.04`                          |

- **Tumbleweed** uses date-based (`CalVer`) versioning: every `main` build produces a new,
  immutable `YYYY.MM.DD.N` snapshot (e.g. `2026.02.12.1`) and moves `latest` to it.
- **Leap** and **Ubuntu** track a fixed version tag (`16.1` / `26.04`) that is overwritten
  with the newest content on each `main` build, alongside `latest`.
- Every build (on any branch) also publishes an immutable tag equal to the full 40-char
  commit SHA, letting you pin an image to the exact commit it was built from.
- Builds from non-`main` branches publish pre-release tags instead of the above:
  `beta-<version>-<short-sha>`, `beta-<branch>-<short-sha>`, and `beta-<branch>-latest`.
- Only the immutable full-SHA tag is published at build time; the stable/beta tags are
  applied **after** the CI security gate passes (see
  [🛡️ Security scanning & patching](#-security-scanning--patching)).

See each flavor's README for its specific tags.

## 🛡️ Security scanning & patching

Every published image is scanned and remediated automatically in CI — releases are
gated on the result:

- **Scan.** Each build is scanned with
  [Trivy](https://github.com/aquasecurity/trivy), pinned to a fixed version. The first
  scan collects **fixable OS-package vulnerabilities** (the only class that can be
  patched in place).
- **Patch.** If fixable OS-package vulnerabilities are found,
  [Copacetic](https://github.com/project-copacetic/copacetic) (`copa`) patches the
  image **without a full rebuild** — it applies a lightweight layer on top of the
  existing image via the flavor's package manager (`zypper`, `dnf`, or `apt`) that
  upgrades exactly the vulnerable packages from the scan report, and pushes the
  result alongside the original. A record of what was remediated is emitted as an
  [OpenVEX](https://github.com/openvex/spec) artifact.
- **Report.** The final image (patched or already-clean) is fully scanned and its
  SARIF results are uploaded to GitHub's **code scanning** tab, so the alerts reflect
  the image that actually ships rather than the pre-patch build that was superseded.
- **Verify & gate.** The final image (patched or already-clean) is re-scanned before
  release. If fixable `HIGH`/`CRITICAL` OS-package vulnerabilities remain (e.g. no fix
  was published upstream yet), the release tags are **not** updated and the git
  release tag is never created — so `latest` and the version tags always point to an
  image that passed the gate.
- **Pin safely.** The full-SHA tag always exists and refers to the original build,
  regardless of the gate outcome, so an exact build can always be referenced even when
  a release is blocked.

Unfixable vulnerabilities (`ignore-unfixed` results from the upstream base image) are
tracked in code scanning but never block releases, since they cannot be remediated
here. Tooling/language-level findings (e.g. `npm` or `.NET` packages) are likewise
visible but out of scope for `copa` - the fix is upgrading them in the `Dockerfile`,
which drives the next build.

## 🚀 Using the Devcontainers

To use one of these images in your own repository, copy the relevant flavor's
`devcontainer.json` template into your project, then authenticate to Docker Hub
so the image can be pulled.

### 1️⃣ Prerequisites

- [Visual Studio Code](https://code.visualstudio.com/) with the
  [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
  extension (or the [`devcontainer` CLI](https://github.com/devcontainers/cli))
- A container runtime (`Docker` or `Podman`)

### 2️⃣ Add a devcontainer template to your project

Each flavor ships a ready-to-use `devcontainer.json` example with sensible defaults
(image reference, non-root `developer` user, `Fish` as the default VS Code terminal,
persistent `Fish` history & XDG cache volumes + shared logins/caches volumes, and a
tuned `NODE_OPTIONS` heap). Git identity is not mounted - VS Code copies the host git
config into the container at create time.
Treat it as a **starting point** - extend it with anything from the
[`devcontainer.json` reference](https://containers.dev/implementors/json_reference/),
e.g. additional [`mounts`](https://containers.dev/implementors/json_reference/#mounts)
(bind mounts, named volumes, `tmpfs`), extra `forwardPorts`, `postCreateCommand`
hooks, or `containerEnv`/`remoteEnv` variables. If a project genuinely needs a tool
that isn't in the base image, you can also layer on a project-specific
[Dev Container Feature](https://containers.dev/features) - but the **core toolchain
itself is intentionally baked into the image at build time** rather than provisioned
via Features (see [Toolchains](#-toolchains)).

Copy the template for the flavor you want into your repository at
`.devcontainer/devcontainer.json`:

| Flavor              | Template                                              | Published image                                         |
| ------------------- | ----------------------------------------------------- | ------------------------------------------------------- |
| OpenSUSE Tumbleweed | `OpenSUSE/Tumbleweed/.devcontainer/devcontainer.json` | `docker.io/vkotzsev/opensuse-tumbleweed:latest` |
| OpenSUSE Leap       | `OpenSUSE/Leap/.devcontainer/devcontainer.json`       | `docker.io/vkotzsev/opensuse-leap:latest`       |
| Ubuntu LTS          | `Ubuntu/LTS/.devcontainer/devcontainer.json`          | `docker.io/vkotzsev/ubuntu-lts:latest`          |

> [!TIP]
> The templates reference the `:latest` tag. To pin to a specific version, change the
> `image` tag (e.g. `docker.io/vkotzsev/ubuntu-lts:26.04`), or pin to an exact commit
> with the full-SHA tag (e.g. `docker.io/vkotzsev/ubuntu-lts:<40-char-commit-sha>`).

If your `Linux` host (including a Fastmarkets `Ubuntu` development VM) runs rootless
`Docker`, see [Rootful vs rootless Docker](#-rootful-vs-rootless-docker) before opening a
template - the bundled socket mount points at the rootful default.

### 3️⃣ Open the project in the container

- **VS Code:** open the repository and run **Dev Containers: Reopen in Container** from the
  command palette.
- **CLI:** run `devcontainer up --workspace-folder .` from the repository root.

### 🧪 Testcontainers & the resource reaper (Ryuk)

Repos whose integration tests use [Testcontainers](https://testcontainers.com/) are
supported out of the box: the DooD wiring is Testcontainers' native "sibling containers"
pattern, and the resource reaper (Ryuk) stays **enabled** - it is the crash safety net on
shared devboxes, so nothing here ever disables it. The one documented exception is
**rootless Podman** (the Podman Desktop default on Windows 11 + WSL), where the engine's
user-namespace mapping keeps the reaper from operating; upstream recommends disabling it
there as a per-host decision:

```bash
export TESTCONTAINERS_RYUK_DISABLED=true
# or, container-wide for one project, in its devcontainer.json:
# "remoteEnv": { "TESTCONTAINERS_RYUK_DISABLED": "true" }
```

Official docs per client: [.NET - Custom configuration](https://dotnet.testcontainers.org/custom_configuration/)
(and [Running inside a container](https://dotnet.testcontainers.org/dind/) for the
sibling-container pattern & host overrides),
[Node.js - Configuration](https://node.testcontainers.org/configuration/) &
[Supported container runtimes](https://node.testcontainers.org/supported-container-runtimes/),
[Java - Supported Docker Environments](https://java.testcontainers.org/supported_docker_environment/)
(and [Custom configuration](https://java.testcontainers.org/features/configuration/) for the
socket/host override keys, plus
[Patterns for running tests inside a Docker container](https://java.testcontainers.org/supported_docker_environment/continuous_integration/dind_patterns/)).
The flavor READMEs' [🐳 Docker (outside of Docker)](OpenSUSE/Leap/README.md#-docker-outside-of-docker)
sections cover the details - socket access and the engine-aware
`~/.testcontainers.properties` host override for `.NET`. On a rootless **Docker** host the
reaper also needs its bind source pointed at the host's socket path - see
[Rootful vs rootless Docker](#-rootful-vs-rootless-docker).

### 🛠️ Build locally & drive with the devcontainer CLI

You don't have to consume the published image - you can build any flavor locally and
point a project at it. Build from the **repo root** (the `Dockerfile`s `COPY` from
`Shared/...`, so the build context must be the repository root):

```bash
docker buildx build --load --platform linux/amd64 -t ubuntu-lts-devbox:local -f ./Ubuntu/LTS/Dockerfile .
```

> [!NOTE]
> On macOS pass `--platform linux/amd64` (or `linux/arm64` on Apple Silicon); the default
> builder otherwise targets the host platform and won't produce a Linux image.

Then either retag to the template's image name (`docker.io/vkotzsev/<flavor>:latest`) or
copy the flavor's `devcontainer.json` and set its `image` to your local tag, and bring it
up with the CLI:

```bash
devcontainer up --workspace-folder /path/to/your-project
devcontainer exec --workspace-folder /path/to/your-project -- docker ps
```

The CLI has no `stop`/`down` command - tear down the container with Docker directly
(`docker ps` to find the name, then `docker rm -f <container>`). Each flavor's README has
the full local-build + CLI walkthrough, including the macOS Docker-outside-of-Docker socket
caveat (see [🐳 Docker (outside of Docker)](OpenSUSE/Leap/README.md#-docker-outside-of-docker)
in the flavor READMEs).

## 🐳 Rootful vs rootless Docker

All three flavor templates bind-mount a container engine socket and run
`docker-socket-init.sh` at create and start. The default `source` is the **rootful** engine
socket at `/var/run/docker.sock`; the container-side `target` is always
`/var/run/docker.sock` and the init hooks are identical for every engine. Only the
host-side `source` changes when the engine is rootless or lives at a non-default path.

> [!NOTE]
> Unlike some upstream templates, our `Ubuntu LTS` template also mounts the socket by
> default, so this section applies to all three flavors. If a project does not need DooD,
> drop the socket `mounts` entry and the two `docker-socket-init.sh` hooks.

### How access is granted

`docker-socket-init.sh` decides at runtime from the socket's GID:

| Socket owner | Typical engines | Access granted |
| --- | --- | --- |
| GID `0` | Rootless Docker / Podman, Docker Desktop / OrbStack on macOS | A POSIX ACL on the socket (`setfacl`), with a `chmod 0666` fallback where the proxy filesystem has no ACL support. Immediate, no re-login. |
| non-zero GID | Rootful Docker Engine on Linux (e.g. a host `docker` group) | An in-container group aligned to that GID, with `developer` added to it. New login sessions only (`newgrp`/`sg` or a fresh terminal). |

The helper also detects the engine flavor through the daemon API and writes
`host.override=host.docker.internal` (Docker) or `host.override=host.containers.internal`
(Podman) into `~/.testcontainers.properties` when that name resolves inside the container.
A bare Linux engine - rootful or rootless - advertises no such alias, so nothing is written
there; see [Ryuk and the socket override](#-ryuk-and-the-socket-override) below.

### 🔌 Finding a rootless socket on the host

Run these on the **Linux host that runs the engine**. With `VS Code Remote SSH`, that is the
VM, not your workstation.

```sh
env | grep -E '^DOCKER_(HOST|CONTEXT)=' || true
docker context ls
docker context inspect "$(docker context show)" --format '{{.Endpoints.docker.Host}}'
docker info --format '{{json .SecurityOptions}}'
```

In `Fish`, use
`docker context inspect (docker context show) --format '{{.Endpoints.docker.Host}}'` for the
context lookup. `name=rootless` in the security options plus a local endpoint such as
`unix:///run/user/1010/docker.sock` confirms rootless Docker. If `DOCKER_HOST` is set and
`DOCKER_CONTEXT` is not, use the endpoint from `DOCKER_HOST` instead. Strip `unix://` and
verify it is a socket:

```sh
test -S /run/user/1010/docker.sock && ls -l /run/user/1010/docker.sock
```

Then change **only the source** of the socket mount in your project's
`.devcontainer/devcontainer.json`:

```jsonc
"source=/run/user/1010/docker.sock,target=/var/run/docker.sock,type=bind"
```

> [!IMPORTANT]
> Keep the target at `/var/run/docker.sock` and leave the `onCreateCommand` /
> `postStartCommand` socket-init hooks unchanged - they are deliberately engine-agnostic.
> Don't commit a machine-specific socket path; an `ssh://` or `tcp://` endpoint is not a
> local socket path.

Rebuild with **Dev Containers: Rebuild and Reopen in Container**, then run `docker ps` as
`developer` inside the container to verify daemon access.

### 🧪 Ryuk and the socket override

Ryuk (the resource reaper) is a **sibling container**, so the daemon resolves its bind
sources on the **Docker host**, not inside the devcontainer. With a rootless socket mounted
from `/run/user/<uid>/docker.sock`, the test client can still reach the daemon, but Ryuk's
default bind source `/var/run/docker.sock` does not exist on the host and startup fails
with `bind source path does not exist: /var/run/docker.sock`.

Set `TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE` to the same host path as the mount source
(without `unix://`). Every template ships a commented-out stub in `containerEnv`; uncomment
and edit it locally, or set it for a single run:

```sh
env TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE=/run/user/1010/docker.sock dotnet test
```

This sets the socket path used by Ryuk **and other helper containers that perform Docker
actions** (e.g. Docker Compose) - **not** the test client's endpoint, which `DOCKER_HOST`
controls. Leave `DOCKER_HOST` alone if the client already connects. The default is
`/var/run/docker.sock`. For `.NET`, the equivalent properties-file key is
`docker.socket.override` in `~/.testcontainers.properties`, alongside the `host.override`
entry the socket helper manages. The default rootful socket needs no override.

Reaching sibling containers' published ports is a related but separate concern: the helper
writes `host.override` only when the engine provides a resolvable alias, so on a bare Linux
engine a `.NET` project may also need `TESTCONTAINERS_HOST_OVERRIDE` or a
`"runArgs": ["--add-host=host.docker.internal:host-gateway"]` entry where the engine
supports it.

> [!CAUTION]
> Keep Ryuk enabled - it is the crash safety net for interrupted test runs on shared
> devboxes. If tests need to reach sibling services on `localhost`, that is a separate
> concern: `"runArgs": ["--network=host"]` is a project-level option where the engine
> supports it, and is not a fix for the Ryuk socket mount.

### 🔐 Workspace permissions

The workspace bind mount is independent of the engine socket. With rootless Docker, daemon
files (including build outputs written through bind mounts) may appear owned by a UID that
does not match the container's `developer`. If `docker ps` works but builds cannot write to
`bin`, `obj`, or another generated directory, check the mapping **inside the container** as
`developer`:

```sh
id -u | awk 'NR == 1 { uid = $1 } FNR != NR && uid >= $1 && uid < $1 + $3 { print $2 + uid - $1 }' - /proc/self/uid_map
```

Follow your project's guidance for granting that mapped UID access with host ACLs, scoped
to the affected build paths and any parent directories where the build needs to create
them. If Git hook installation needs to update `.git/config` or change executable bits,
follow the project's hook setup as the checkout owner.

> [!CAUTION]
> Don't recursively change ownership, grant workspace ACLs on `.git`, or run builds as root
> to work around build permission errors.
