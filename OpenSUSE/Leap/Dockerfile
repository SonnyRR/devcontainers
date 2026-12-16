# ----------------------------------------------------------------------------------------
# Stacked Deck OpenSUSE Leap Devcontainer Image
# ----------------------------------------------------------------------------------------
# Description : OpenSUSE Leap based devcontainer image tailored for .NET/NodeJS ecosystems
# Author      : Vasil Kotsev
# Updated     : 2026-12-12
# ----------------------------------------------------------------------------------------
FROM opensuse/leap:16.1@sha256:90af7b645d646c8c48d562039294e7073ffee7597752b5d447505171d7d1a446

ARG USERNAME=developer
## Single place to bump the pinned asdf version (used by the download below).
ARG ASDF_VERSION=0.20.2

## Refresh software repositories & install pre-requisites for
## SSL certificate management.
## NOTE: By default OpenSUSE-Leap comes with these packages,
## but I'm adding them explicitly here in case there are updates.
RUN zypper -n ref && zypper -n in --no-recommends \
      ca-certificates \
      ca-certificates-mozilla \
      curl \
      openssl

## Set up Microsoft RPM repository for .NET SDK & Runtimes.
## See: https://learn.microsoft.com/en-us/dotnet/core/install/linux-opensuse?tabs=dotnet10#opensuse-leap-16
RUN rpm --import https://packages.microsoft.com/keys/microsoft.asc && \
    curl -fsSL https://packages.microsoft.com/config/opensuse/16/prod.repo -o /etc/zypp/repos.d/microsoft-prod.repo && \
    chown root:root /etc/zypp/repos.d/microsoft-prod.repo && \
    zypper -n --gpg-auto-import-keys ref && \
    zypper addrepo --name 'Azure CLI' \
      https://packages.microsoft.com/yumrepos/azure-cli azure-cli && \
    zypper -n --gpg-auto-import-keys refresh azure-cli

## Set up the official GitHub CLI RPM repository for the `gh` package.
## NOTE: This is the GitHub-maintained, GPG-signed repo (the same one used
## for openSUSE/SUSE in the official docs), keeping `gh` on the same
## auditable "signed repo baked at build time" footing as the rest of the
## toolchain rather than relying on a community-packaged build.
## See: https://github.com/cli/cli/blob/trunk/docs/install_linux.md#opensusesuse-linux-zypper
RUN zypper -n addrepo https://cli.github.com/packages/rpm/gh-cli.repo && \
    zypper -n --gpg-auto-import-keys ref

## Install base developer toolchains.
RUN zypper -n in --no-recommends \
      sudo \
      icu \
      patterns-devel-base-devel_basis \
      glibc \
      libX11-6 \
      libX11-xcb1 \
      xorg-x11-fonts \
      mozilla-nspr \
      mozilla-nss \
      libatk-1_0-0 \
      libatk-bridge-2_0-0 \
      libcups2 \
      libdrm2 \
      libgbm1 \
      libxkbcommon0 \
      libasound2 \
      libatspi0 \
      libXcomposite1 \
      libXdamage1 \
      libXfixes3 \
      libXrandr2 \
      libpango-1_0-0 \
      libcairo2 \
      openssh \
      gnome-keyring \
      ncdu \
      btop \
      gpg2 \
      pinentry \
      fish \
      tmux \
      fzf \
      fzf-fish-integration \
      ripgrep \
      ripgrep-fish-completion \
      jq \
      fd \
      fd-fish-completion \
      file \
      gawk \
      7zip \
      ffmpeg \
      poppler-tools \
      zoxide \
      yazi \
      yazi-fish-completion \
      git \
      lazygit \
      neovim \
      sops \
      gh \
      sqlite3 \
      dotnet-sdk-10.0 \
      dotnet-sdk-11.0 \
      python313 \
      azure-cli \
      luajit \
      acl \
      docker \
      docker-buildx \
      docker-compose \
    && zypper -n clean -a

## Install asdf (pinned release binary) as the single version manager.
## NOTE: Leap's official repos do not package asdf (unlike Tumbleweed), so the
## release binary is pinned via the ASDF_VERSION ARG at the top of this file.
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
## chmod 0666. docker-buildx is the CLI's buildx plugin (only the host daemon
## runs in the container; the daemon is socket-mounted).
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

# Set tmux directory & permissions
RUN mkdir -p /run/tmux && chmod 1777 /run/tmux

## Set up system-wide shell defaults.
## NOTE: These live in /etc (fish conf.d & functions, /etc/bash.bashrc.local) rather than
## the user's home, so ~/.config & ~/.bashrc stay free for personal dotfiles following
## the XDG Base Directory spec. Dotfiles can override all of it: ~/.config/fish/config.fish
## & ~/.bashrc run afterwards, & ~/.config/fish/functions takes precedence over
## /etc/fish/functions.
COPY Shared/fish/conf.d/ /etc/fish/conf.d/
COPY Shared/fish/functions/ /etc/fish/functions/
COPY Shared/bash.bashrc.local /etc/bash.bashrc.local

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
