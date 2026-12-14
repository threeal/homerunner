# The image is built for both amd64 and arm64, so every download comes from the
# build for the target architecture. Where a download names that architecture
# differently from `TARGETARCH`, a stage per architecture holds it, and the stage
# the image uses is picked by `TARGETARCH`.
ARG TARGETARCH
ARG CMAKE_VERSION=3.31.6
ARG NINJA_VERSION=1.13.2
ARG RUSTUP_VERSION=1.29.3

FROM scratch AS cmake-amd64

ARG CMAKE_VERSION

ADD "https://github.com/Kitware/CMake/releases/download/v${CMAKE_VERSION}/cmake-${CMAKE_VERSION}-linux-x86_64.tar.gz" /cmake.tar.gz

FROM scratch AS cmake-arm64

ARG CMAKE_VERSION

ADD "https://github.com/Kitware/CMake/releases/download/v${CMAKE_VERSION}/cmake-${CMAKE_VERSION}-linux-aarch64.tar.gz" /cmake.tar.gz

FROM cmake-${TARGETARCH} AS cmake

FROM scratch AS ninja-amd64

ARG NINJA_VERSION

ADD "https://github.com/ninja-build/ninja/releases/download/v${NINJA_VERSION}/ninja-linux.zip" /ninja.zip

FROM scratch AS ninja-arm64

ARG NINJA_VERSION

ADD "https://github.com/ninja-build/ninja/releases/download/v${NINJA_VERSION}/ninja-linux-aarch64.zip" /ninja.zip

FROM ninja-${TARGETARCH} AS ninja

FROM scratch AS google-chrome

ARG TARGETARCH

ADD "https://dl.google.com/linux/direct/google-chrome-stable_current_${TARGETARCH}.deb" /google-chrome.deb

FROM scratch AS rustup-amd64

ARG RUSTUP_VERSION

ADD --chmod=755 "https://static.rust-lang.org/rustup/archive/${RUSTUP_VERSION}/x86_64-unknown-linux-gnu/rustup-init" /rustup-init

FROM scratch AS rustup-arm64

ARG RUSTUP_VERSION

ADD --chmod=755 "https://static.rust-lang.org/rustup/archive/${RUSTUP_VERSION}/aarch64-unknown-linux-gnu/rustup-init" /rustup-init

FROM rustup-${TARGETARCH} AS rustup

FROM ubuntu:24.04

LABEL org.opencontainers.image.description="Ubuntu 24.04 image for self-hosted GitHub Actions runners deployed by homerunner"
LABEL org.opencontainers.image.source=https://github.com/threeal/homerunner

ARG TARGETARCH
ARG RUNNER_VERSION=2.338.2
ARG RUST_VERSION=1.99.1

ENV DEBIAN_FRONTEND=noninteractive
ENV RUNNER_MANUALLY_TRAP_SIG=1
ENV ACTIONS_RUNNER_PRINT_LOG_TO_STDOUT=1
ENV ImageOS=ubuntu24
ENV ACTIONS_RUNNER_HOOK_JOB_STARTED=/opt/homerunner/job-started.sh
ENV CHROME_BIN=/usr/bin/google-chrome

# As on GitHub-hosted runners, pipx installs apps outside the home directory,
# with their commands on the PATH.
ENV PIPX_HOME=/opt/pipx
ENV PIPX_BIN_DIR=/opt/pipx_bin
ENV PATH=/opt/pipx_bin:$PATH

# Unlike on GitHub-hosted runners, rustup and Cargo live outside the home
# directory, which only ever holds the runner, with their commands on the PATH.
ENV RUSTUP_HOME=/opt/rustup
ENV CARGO_HOME=/opt/cargo
ENV PATH=/opt/cargo/bin:$PATH

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl git sudo \
    && rm -rf /var/lib/apt/lists/*

# Tools preinstalled on GitHub-hosted Ubuntu runners, each installed from the
# same source and at the same version as there.
RUN apt-get update \
    && apt-get install -y --no-install-recommends clang clang-format python3 python3-pip python3-venv unzip \
    && rm -rf /var/lib/apt/lists/*

# pipx is pinned to the last version that works with the packaging library
# Ubuntu 24.04 ships, and pip may install into the system Python.
RUN printf '%s\n' '[global]' 'break-system-packages = true' > /etc/pip.conf \
    && python3 -m pip install --no-cache-dir pipx==1.16.7

# As on GitHub-hosted runners, Google Chrome is installed from its latest
# package, which also brings the system libraries that headless browsers such as
# Playwright's Chromium need, and its apt repository is removed afterward.
RUN --mount=from=google-chrome,target=/mnt/google-chrome apt-get update \
    && apt-get install -y --no-install-recommends /mnt/google-chrome/google-chrome.deb libxtst6 \
    && rm -f /etc/cron.daily/google-chrome /etc/apt/sources.list.d/google-chrome* \
    && rm -rf /var/lib/apt/lists/*

RUN --mount=from=cmake,target=/mnt/cmake tar -xzf /mnt/cmake/cmake.tar.gz -C /usr/local --strip-components=1

RUN --mount=from=ninja,target=/mnt/ninja unzip -q /mnt/ninja/ninja.zip -d /usr/local/bin

RUN useradd --create-home --uid 1001 runner \
    && printf '%s\n' 'runner ALL=(ALL) NOPASSWD:ALL' 'Defaults env_keep += "DEBIAN_FRONTEND"' > /etc/sudoers.d/runner \
    && chmod 0440 /etc/sudoers.d/runner \
    && install -d -o runner -g runner "$PIPX_HOME" "$PIPX_BIN_DIR" "$RUSTUP_HOME" "$CARGO_HOME"

# Rust is installed as the runner user, so jobs can add toolchains and
# components without sudo.
USER runner

RUN --mount=from=rustup,target=/mnt/rustup /mnt/rustup/rustup-init -y --no-modify-path --profile=minimal --default-toolchain="${RUST_VERSION}" --component=rustfmt,clippy \
    && rm -rf "${CARGO_HOME}/registry"

USER root

WORKDIR /home/runner

# Only the runner goes in the home directory, since a runner's volume is
# seeded from it once and never picks up later changes to the image. The empty
# `_work` seeds each new work volume mounted over it, so it's owned by the
# runner user. The runner names amd64 `x64`.
RUN curl -fsSL "https://github.com/actions/runner/releases/download/v${RUNNER_VERSION}/actions-runner-linux-${TARGETARCH/amd64/x64}-${RUNNER_VERSION}.tar.gz" | tar -xz \
    && ./bin/installdependencies.sh \
    && rm -rf /var/lib/apt/lists/* \
    && mkdir _work \
    && chown -R runner:runner /home/runner

# Before each job, the runner refreshes the apt package index if it hasn't in
# the last hour, so workflows can install packages without updating it first.
COPY --chmod=755 job-started.sh /opt/homerunner/job-started.sh

# The command of a runner's container, which keeps a runner that gave up from
# restarting.
COPY --chmod=755 run.sh /opt/homerunner/run.sh

USER runner
