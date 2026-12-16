# homerunner

A CLI for deploying and managing persistent [self-hosted GitHub Actions runners](https://docs.github.com/en/actions/hosting-your-own-runners) in [Docker](https://www.docker.com/), on Linux only. Register a runner once with a token and leave it running, keep its build cache warm across jobs, and scale to more instances with one command.

This project is at an early stage: for now, it can only add, list, update, and remove runners.

## Usage

homerunner calls `docker` as the current user, so that user needs access to the Docker daemon.

To add a runner, open the repository's "New self-hosted runner" page under Settings → Actions → Runners, copy the registration token shown there, and run:

```sh
homerunner add https://github.com/<owner>/<repo> --token <TOKEN>
```

The runner is named `<host>-<N>`, after the machine's hostname and using the lowest number not already taken on it, so runners on different machines never share a name. To name it after something else, pass `--prefix <PREFIX>`, made of lowercase letters, digits, and `-`, and it's named `<PREFIX>-<N>` instead. Give each machine its own prefix, since a runner added under a name already registered on GitHub replaces the runner there. The runner runs in a Docker container named after it with a `homerunner-` prefix, such as `homerunner-<host>-<N>`, that comes back after the host reboots. If the runner gives up, such as when it's removed from GitHub or another runner takes over its registration, the container stays exited instead of restarting, which `homerunner list` shows. Its home directory, holding its registration, lives in a Docker volume of the same name, and the build state in its `_work` lives in a separate volume with a `-work` suffix, such as `homerunner-<host>-<N>-work`. Runners added by earlier versions of homerunner keep Docker names without the `homerunner-` prefix. A registration token expires an hour after it's created, and until then it can register as many runners as needed. To add several runners at once, pass `--count <N>`:

```sh
homerunner add https://github.com/<owner>/<repo> --token <TOKEN> --count <N>
```

The runners are added one after another, and if one fails, those added before it stay.

To add a runner for an organization instead, which any of its repositories can use, copy the token from the organization's "New runner" page under Settings → Actions → Runners, which only organization owners can open, and run:

```sh
homerunner add https://github.com/<org> --token <TOKEN>
```

The runner joins the organization's Default runner group. That group doesn't let public repositories use its runners until "Allow public repositories" is turned on in its settings.

The container runs homerunner's own Ubuntu 24.04 image, `ghcr.io/threeal/homerunner:ubuntu-24.04`, which ships the runner and the user it runs as, with passwordless sudo. Like GitHub-hosted Ubuntu runners, it comes with Clang, clang-format, CMake, Google Chrome, Ninja, pipx, and rustup with a stable Rust toolchain preinstalled. Before each job, the runner refreshes the apt package index if it hasn't been updated in the last hour, so workflows can run `sudo apt-get install` without `apt-get update` first, as on GitHub-hosted runners.

To list the runners homerunner manages, with the repository or organization each is registered to and the state of its container, run:

```sh
homerunner list
```

homerunner publishes a new image whenever its `main` branch changes the image, and every week to pick up package updates, but a runner keeps the image its container was created from. To move every runner onto the latest image, or only the runner `<NAME>` if given, run:

```sh
homerunner update [<NAME>]
```

It pulls the image, then stops, recreates, and starts the container of each runner not on it yet, keeping its volume and registration, so it needs no token. Its work volume is replaced with an empty one, so build state left by jobs on the old image, such as a CMake cache pointing at a tool that has since moved, never carries over to the new one. Stopping a container cancels any job its runner is running. A runner added before homerunner gave runners work volumes still keeps its old `_work` in its home volume, hidden under the new work volume but still taking up space, until it's removed and added again.

To remove the runner `<NAME>` from the host, run:

```sh
homerunner remove <NAME>
```

It stops the runner's container, then removes the container and both volumes, along with the runner's build state. The runner stays registered on GitHub, showing as offline, until you remove it from the runner settings of its repository or organization, or until a runner added later under the same name replaces it.

## Setup

Install [rustup](https://rustup.rs/), then install the toolchain pinned in `rust-toolchain.toml`:

```sh
rustup install
```

Install [cargo-tarpaulin](https://github.com/xd009642/tarpaulin) to run the test suite with coverage:

```sh
cargo install cargo-tarpaulin
```

Install [Lefthook](https://lefthook.dev/) and [dprint](https://dprint.dev/), then register the pre-commit hook:

```sh
lefthook install
```

## Development

Write code in `src/`. Unit tests live in a `tests` module alongside the code they cover. Run the test suite with:

```sh
cargo tarpaulin
```

The project enforces 100% code coverage, excluding files listed under `exclude-files` in `tarpaulin.toml`.

Each `git commit` runs the pre-commit hook registered during setup, which checks your changes and fixes what it can in place. If it fails, fix any reported issues, re-stage the changed files, and commit again.

After committing, push to `main` or open a pull request from another branch — CI will run the same checks across all files, plus additional checks of its own.

## Releasing

1. Update the version in `Cargo.toml` and merge it to `main`.
2. Push a tag for that version, such as `v1.2.3` or `1.2.3`. The Release workflow creates a draft release with notes generated by GitHub.
3. Review the draft, edit the notes if needed, and publish it.
