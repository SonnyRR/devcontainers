# ---------------------------------------------------------------------------------------
# Vasil Kotsev's Ubuntu LTS Devcontainer Image
# ---------------------------------------------------------------------------------------
# Description : General-purpose Ubuntu-based devcontainer image tailored for .NET/NodeJS ecosystems
# Author      : Vasil Kotsev
# Updated     : 2026-12-12
# ---------------------------------------------------------------------------------------
FROM ubuntu:26.04@sha256:a8417def3fc37c2d8cf513fe69ef871d415a45a27847779fae461c5047710edd

ARG USERNAME=developer
ARG DEBIAN_FRONTEND=noninteractive
## Single place to bump the pinned asdf version (used by the download below).
ARG ASDF_VERSION=0.20.2

## Refresh software repositories, update packages & install pre-requisites for
## SSL certificate management.
RUN apt-get update && apt-get upgrade -y && apt-get install -y --no-install-recommends \
      ca-certificates \
      curl \
      openssl \
      gnupg \
      lsb-release

## Set up the official GitHub CLI apt repository for the `gh` package.
## NOTE: gh is not in the official Ubuntu repos. This uses GitHub's maintained,
## GPG-signed keyring + apt repo (the official Debian/Ubuntu method),
## keeping gh on the same auditable "signed repo baked at build time"
## footing as the rest of the toolchain.
## See: https://github.com/cli/cli/blob/trunk/docs/install_linux.md#debian
RUN mkdir -p -m 755 /etc/apt/keyrings && \
    curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg \
      -o /etc/apt/keyrings/githubcli-archive-keyring.gpg && \
    chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg && \
    mkdir -p -m 755 /etc/apt/sources.list.d && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
      > /etc/apt/sources.list.d/github-cli.list

## Set up the official Yazi apt repository for the `yazi` package.
## NOTE: Yazi is not in the official Ubuntu repos. This uses the project's
## maintained, GPG-signed keyring + apt repo (the official Debian/Ubuntu
## method), keeping yazi on the same auditable "signed repo baked at build
## time" footing as gh. The repo ships latest stable amd64/arm64 builds.
## See: https://yazi-rs.github.io/docs/installation/#apt
RUN curl -fsSL https://yazi-rs.github.io/builds/yazi-keyring.gpg \
      -o /etc/apt/keyrings/yazi-keyring.gpg && \
    chmod go+r /etc/apt/keyrings/yazi-keyring.gpg && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/yazi-keyring.gpg] https://yazi-rs.github.io/builds stable main" \
      > /etc/apt/sources.list.d/yazi.list

## Set up the official Docker apt repository for the docker CLI.
## NOTE: Docker is not in the Ubuntu feed. This uses Docker's maintained,
## GPG-signed keyring + apt repo (the official method), keeping docker on the
## same auditable "signed repo baked at build time" footing as gh/yazi.
## Only the CLI client (docker-ce-cli) is installed; the daemon runs on the
## host (Docker-outside-of-Docker). See:
## https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository
RUN install -m 0755 -d /etc/apt/keyrings && \
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
      -o /etc/apt/keyrings/docker.asc && \
    chmod a+r /etc/apt/keyrings/docker.asc && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
      > /etc/apt/sources.list.d/docker.list

## Register the Ubuntu .NET backports PPA for .NET 11, which is not in Ubuntu
## 26.04's built-in apt feed. Instead of add-apt-repository (which is absent from
## the minimal image), use the same GPG-signed keyring + apt repo pattern as gh,
## yazi and docker above. Canonical maintains this PPA; it is compatible with the
## built-in feed, so no apt pinning is needed.
## PPA signing key: 45A3F127159BE9E5017811C62125B164E8E5D3FA
## See: https://launchpad.net/~dotnet/+archive/ubuntu/backports
##      https://learn.microsoft.com/dotnet/core/install/linux-ubuntu-install#ubuntu-2604
RUN install -m 0755 -d /etc/apt/keyrings && \
    curl -fsSL 'https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x45A3F127159BE9E5017811C62125B164E8E5D3FA' \
      | gpg --dearmor -o /etc/apt/keyrings/dotnet-backports.gpg && \
    chmod go+r /etc/apt/keyrings/dotnet-backports.gpg && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/dotnet-backports.gpg] https://ppa.launchpadcontent.net/dotnet/backports/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") main" \
      > /etc/apt/sources.list.d/dotnet-backports.list

## Install base developer toolchains.
## NOTE: On Ubuntu 26.04, dotnet-sdk-10.0 comes from the distro's own apt feed,
## while dotnet-sdk-11.0 comes from the dotnet/backports PPA above. Microsoft no
## longer publishes .NET to packages.microsoft.com for Ubuntu 24.04+.
## The lib*/font packages are the headless-browser (Playwright) runtime deps;
## the *t64 suffixes are the Ubuntu 26.04+ time_t-transition package names.
RUN apt-get update && apt-get install -y --no-install-recommends \
      sudo \
      build-essential \
      libnss3 \
      libnspr4 \
      libatk1.0-0t64 \
      libatk-bridge2.0-0t64 \
      libatspi2.0-0t64 \
      libcups2t64 \
      libdrm2 \
      libgbm1 \
      libxkbcommon0 \
      libasound2t64 \
      libxcomposite1 \
      libxdamage1 \
      libxfixes3 \
      libxrandr2 \
      libpango-1.0-0 \
      libcairo2 \
      libx11-6 \
      libx11-xcb1 \
      libxcb1 \
      fonts-liberation \
      openssh-client \
      gnome-keyring \
      ncdu \
      btop \
      gpg \
      pinentry-curses \
      fish \
      tmux \
      fzf \
      ripgrep \
      jq \
      fd-find \
      7zip \
      file \
      gawk \
      ffmpeg \
      poppler-utils \
      zoxide \
      yazi \
      lazygit \
      git \
      unzip \
      tar \
      gh \
      sqlite3 \
      dotnet-sdk-10.0 \
      dotnet-sdk-11.0 \
      acl \
      python3 \
      python3.14-venv \
      luajit \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

## Install the Azure CLI.
## NOTE: Azure CLI is not in the Ubuntu feed. The official Microsoft apt repo
## keys off the release codename, which may lag for a brand-new LTS, so we use
## Microsoft's maintained installer which adds the repo (with fallback) itself.
RUN curl -fsSL https://aka.ms/InstallAzureCLIDeb -o /tmp/install-azure-cli.sh && \
    bash /tmp/install-azure-cli.sh && \
    rm -f /tmp/install-azure-cli.sh

## Install the Docker CLI client + compose + buildx plugins (Docker-outside-of-Docker).
## NOTE: Only the client side is installed; the Docker daemon runs on the host and the
## socket is bind-mounted into the container at devcontainer-create time.
RUN apt-get update && apt-get install -y --no-install-recommends \
      docker-ce-cli \
      docker-buildx-plugin \
      docker-compose-plugin \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

## Install developer CLIs that Ubuntu does not package (sops),
## pulling the latest release binary for the build host's architecture.
## NOTE: The latest version is resolved from the GitHub release page's
## 302 redirect (https://github.com/<owner>/<repo>/releases/latest) rather
## than the GitHub REST API, because unauthenticated api.github.com calls
## are rate-limited (60/hr per IP) and CI runners share IPs, which made the
## build fail intermittently with "API rate limit exceeded".
RUN set -eux; \
    arch="$(dpkg --print-architecture)"; \
    case "$arch" in \
      amd64) sops_arch="linux.amd64" ;; \
      arm64) sops_arch="linux.arm64" ;; \
      *) echo "Unsupported architecture: $arch" >&2; exit 1 ;; \
    esac; \
    sops_ver="$(curl -fsS -o /dev/null -w '%{redirect_url}' https://github.com/getsops/sops/releases/latest | sed -E 's:.*/tag/v([^/]+)$:\1:')"; \
    curl -fsSL "https://github.com/getsops/sops/releases/download/v${sops_ver}/sops-v${sops_ver}.${sops_arch}" -o /usr/local/bin/sops; \
    chmod +x /usr/local/bin/sops

## Install Neovim (latest stable) from the official GitHub release tarball.
## NOTE: Ubuntu's apt feed ships an outdated Neovim, so we pull the latest
## stable release directly from GitHub, mirroring the sops approach above
## (version resolved from the release-page redirect, not the rate-limited API).
## See: https://github.com/neovim/neovim/releases/latest
RUN set -eux; \
    arch="$(dpkg --print-architecture)"; \
    case "$arch" in \
      amd64) nvim_arch="x86_64" ;; \
      arm64) nvim_arch="arm64" ;; \
      *) echo "Unsupported architecture: $arch" >&2; exit 1 ;; \
    esac; \
    nvim_ver="$(curl -fsS -o /dev/null -w '%{redirect_url}' https://github.com/neovim/neovim/releases/latest | sed -E 's:.*/tag/v([^/]+)$:\1:')"; \
    curl -fsSL "https://github.com/neovim/neovim/releases/download/v${nvim_ver}/nvim-linux-${nvim_arch}.tar.gz" \
      -o /tmp/nvim.tar.gz; \
    tar -xzf /tmp/nvim.tar.gz -C /opt; \
    ln -s "/opt/nvim-linux-${nvim_arch}/bin/nvim" /usr/local/bin/nvim; \
    rm -f /tmp/nvim.tar.gz

## Install asdf (pinned release binary) as the single version manager.
## NOTE: The version comes from the ASDF_VERSION ARG at the top of this file.
## The Go rewrite (0.16+) needs no shell integration - shims on PATH are
## sufficient, so NodeJS/npm work from tasks, lifecycle hooks & docker exec too.
RUN set -eux; \
    case "$(uname -m)" in \
      x86_64) asdf_arch=amd64 ;; \
      aarch64) asdf_arch=arm64 ;; \
      *) echo "Unsupported architecture: $(uname -m)" >&2; exit 1 ;; \
    esac; \
    curl -fsSL "https://github.com/asdf-vm/asdf/releases/download/v${ASDF_VERSION}/asdf-v${ASDF_VERSION}-linux-${asdf_arch}.tar.gz" \
      -o /tmp/asdf.tar.gz; \
    tar -xzf /tmp/asdf.tar.gz -C /usr/local/bin asdf; \
    chmod 0755 /usr/local/bin/asdf; \
    rm -f /tmp/asdf.tar.gz

RUN useradd -m -s /usr/bin/fish "$USERNAME"

## Create the docker group for Docker-outside-of-Docker and grant the developer
## user access; the runtime helper (see docker-socket-init.sh) re-applies it at
## devcontainer create & start, preferring this group for socket GID alignment
## and granting a GID-0-socket user an ACL (or, where the engine's proxy socket
## does not support ACLs, e.g. Docker Desktop on macOS, chmod 0666 instead).
RUN getent group docker >/dev/null || groupadd docker && \
    usermod -aG docker "$USERNAME"

## Set up sudoers.
RUN getent group wheel >/dev/null || groupadd wheel && \
    usermod -aG wheel "$USERNAME" && \
    printf '%s\n' 'Defaults:%wheel !targetpw' > /etc/sudoers.d/00-wheel-auth && \
    printf '%s\n' 'Defaults:%wheel !rootpw' >> /etc/sudoers.d/00-wheel-auth && \
    chmod 0440 /etc/sudoers.d/00-wheel-auth && \
    printf '%s\n' '%wheel ALL=(ALL:ALL) PASSWD: ALL' > /etc/sudoers.d/10-wheel-passwd && \
    printf '%s\n' "$USERNAME ALL=(root) NOPASSWD: /usr/bin/passwd $USERNAME" > /etc/sudoers.d/11-passwd-bootstrap && \
    chmod 0440 /etc/sudoers.d/11-passwd-bootstrap && \
    chmod 0440 /etc/sudoers.d/10-wheel-passwd

## Run the Docker-outside-of-Docker socket access helper and allow the developer
## user to run it without a password (mirrors the passwd-bootstrap NOPASSWD rule).
## NOTE: acl is required by the helper for GID-0 sockets on filesystems that
## support POSIX ACLs (rootless Podman, OrbStack); where the engine's proxy
## socket has no ACL support (Docker Desktop on macOS) the helper falls back to
## chmod 0666.
## See: Shared/docker-socket-init.sh
COPY Shared/docker-socket-init.sh /usr/local/bin/docker-socket-init.sh
RUN chmod 0755 /usr/local/bin/docker-socket-init.sh && \
    chown root:root /usr/local/bin/docker-socket-init.sh && \
    printf '%s\n' "$USERNAME ALL=(root) NOPASSWD: /usr/local/bin/docker-socket-init.sh" > /etc/sudoers.d/12-docker-socket-init && \
    chmod 0440 /etc/sudoers.d/12-docker-socket-init

## Install the image's asdf defaults. Files under /etc/asdf are the system defaults;
## the symlinks in $HOME make them the user's starting point while keeping
## ~/.tool-versions, ~/.default-npm-packages & ~/.asdfrc trivially replaceable by
## dotfiles (`ln -sf`) or editable in place for a custom default.
COPY Shared/asdf/ /etc/asdf/
RUN chown -R $USERNAME:$USERNAME /etc/asdf && \
    ln -sfn /etc/asdf/.asdfrc /home/$USERNAME/.asdfrc && \
    ln -sfn /etc/asdf/.tool-versions /home/$USERNAME/.tool-versions && \
    ln -sfn /etc/asdf/.default-npm-packages /home/$USERNAME/.default-npm-packages

## Pre-create the targets of the named volumes mounted by the devcontainer.json
## template, including GCM's credential store.
## NOTE: Docker seeds a fresh named volume from the image path, so a missing path
## would yield a root-owned volume the user cannot write to - GCM in particular
## refuses to widen permissions on an existing store.
RUN mkdir -p \
      /home/$USERNAME/.cache \
      /home/$USERNAME/.asdf/shims \
      /home/$USERNAME/.local/share/fish \
      /home/$USERNAME/.claude \
      /home/$USERNAME/.config/gh \
      /home/$USERNAME/.azure \
      /home/$USERNAME/.gcm \
      /home/$USERNAME/.nuget/packages \
      /home/$USERNAME/.npm && \
    chown -R $USERNAME:$USERNAME /home/$USERNAME

## Set up system-wide shell defaults.
## NOTE: These live in /etc (fish conf.d & functions, /etc/bash.bashrc.local) rather than
## the user's home, so ~/.config & ~/.bashrc stay free for personal dotfiles following
## the XDG Base Directory spec. Dotfiles can override all of it: ~/.config/fish/config.fish
## & ~/.bashrc run afterwards, & ~/.config/fish/functions takes precedence over
## /etc/fish/functions. Unlike openSUSE, Ubuntu's /etc/bash.bashrc has no hook for a
## .local file, so one is appended.
COPY Shared/fish/conf.d/ /etc/fish/conf.d/
COPY Shared/fish/functions/ /etc/fish/functions/
COPY Shared/bash.bashrc.local /etc/bash.bashrc.local
RUN printf '\n%s\n' '[ -r /etc/bash.bashrc.local ] && . /etc/bash.bashrc.local' >> /etc/bash.bashrc

## Environment variables.
## NOTE: This is the single source of truth for static environment variables. ENV is
## inherited by every process (VS Code terminals, tasks, debuggers, docker exec), so
## the shell configs above only hold what must be evaluated per shell at runtime.
## Projects can override any of these via remoteEnv/containerEnv in devcontainer.json,
## & dotfiles via ~/.config/fish/config.fish or ~/.bashrc.
ENV SHELL=/usr/bin/fish \
    HOME=/home/${USERNAME} \
    ASDF_DATA_DIR=/home/${USERNAME}/.asdf \
    EDITOR=nvim \
    VISUAL=nvim \
    XDG_CONFIG_HOME=/home/${USERNAME}/.config \
    XDG_DATA_HOME=/home/${USERNAME}/.local/share \
    XDG_STATE_HOME=/home/${USERNAME}/.local/state \
    XDG_CACHE_HOME=/home/${USERNAME}/.cache \
    DOTNET_CLI_TELEMETRY_OPTOUT=true \
    CLAUDE_CONFIG_DIR=/home/${USERNAME}/.claude \
    SSL_CERT_DIR=/home/${USERNAME}/.aspnet/dev-certs/trust:/etc/ssl/certs \
    PATH=/home/${USERNAME}/.asdf/shims:/home/${USERNAME}/.dotnet/tools:/home/${USERNAME}/.local/bin:${PATH}

USER $USERNAME

## Set up NodeJS via asdf. The major line is pinned in /etc/asdf/.tool-versions;
## asdf resolves the newest release in that line, and asdf-nodejs installs the
## globals from ~/.default-npm-packages (reshimming them automatically).
RUN set -eux; \
    NODE_VER="$(awk '$1 == "nodejs" { print $2; exit }' /etc/asdf/.tool-versions)"; \
    test -n "$NODE_VER"; \
    asdf plugin add nodejs https://github.com/asdf-vm/asdf-nodejs.git; \
    asdf install nodejs "$NODE_VER"

## Enable pnpm via corepack and expose its shim.
RUN corepack enable pnpm && asdf reshim nodejs

## Verify the shims work with no shell integration at all (/bin/sh, no login shell).
RUN node --version && npm --version && pnpm --version

## Trust the ASP.NET Core Development SSL certificate.
RUN fish -lc 'dotnet dev-certs https -t'

## Provision global dotnet tools
RUN fish -lc 'dotnet tool install -g dotnet-ef && dotnet tool install -g dotnet-outdated-tool && dotnet tool install -g gitversion.tool && dotnet tool install -g fallout.globaltool && dotnet tool install -g ilspycmd && dotnet tool install -g easydotnet && dotnet tool install -g git-credential-manager && dotnet tool install -g roslyn-language-server --prerelease && dotnet tool install -g sharpdbg.cli'

CMD ["/usr/bin/fish"]
