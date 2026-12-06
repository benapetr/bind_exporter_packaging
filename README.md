# bind_exporter packaging

Tooling to build `.deb` and `.rpm` packages of
[prometheus-community/bind_exporter](https://github.com/prometheus-community/bind_exporter)
from source. Upstream source is a git submodule in `src/bind_exporter`, pinned to a release tag.

## Usage

Run the script natively on the target distribution / version you want packages for:

```sh
git submodule update --init
# Debian / Ubuntu (needs build-essential, debhelper, dpkg-dev, Go >= go.mod version)
packaging/package-deb.sh
# Fedora / RHEL / Rocky / Alma (needs rpm-build, systemd-rpm-macros, Go >= go.mod version)
packaging/package-rpm.sh
```

Packages are collected in `packaging/output/`. Debian builds are tagged with the distro
(e.g. `0.8.0-1~deb12`), RPM builds use `%{?dist}`.

## CI

[.github/workflows/build.yml](.github/workflows/build.yml) builds packages on every push / PR in
Debian 12, Debian 13, Rocky Linux 9 (el9) and Rocky Linux 10 (el10) containers, using Go from the
official release matching `src/bind_exporter/go.mod`. Packages are uploaded as workflow artifacts.

Publishing a GitHub release (including a prerelease) also builds all four package variants
from the release's tagged commit. Once every build succeeds, the `.deb` and `.rpm` files
(including source RPMs) are attached to that release. Rerunning the workflow replaces
existing assets with the same filenames. Draft releases do not trigger builds.

## Updating upstream version

```sh
cd src/bind_exporter && git fetch --tags && git checkout vX.Y.Z && cd ../..
git add src/bind_exporter
```

## Installed files

- `/usr/bin/bind_exporter`, run as user `prometheus` by `bind_exporter.service`
- `/etc/default/bind_exporter` (deb) or `/etc/sysconfig/bind_exporter` (rpm): set `OPTIONS=` there
- Listens on `:9119`, reads BIND stats from `http://localhost:8053/`, so BIND needs a
  `statistics-channels` block in `named.conf`.
