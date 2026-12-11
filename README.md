# nfleet releases

This repository holds the released binaries of **nfleet** and nothing else.
Every release is on the [Releases page](https://github.com/kxlops/nfleet-releases/releases).

> **For testing only.** These releases are published so that nfleet can be tried and tested.
> They are not ready to be relied on.
>
> - **No responsibility is accepted for lost data.** You use nfleet at your own risk.
> - **Always make a backup** before you install, update or change anything, and keep it
>   somewhere nfleet does not manage.
> - **Do not put anything into nfleet that you are not OK with losing**, private information
>   included: keys, wallets, application data.

**The source code is not public yet.** The plan is to release it once the number of bugs is
down to an acceptable level and people who use nfleet find it easy and have a good experience
with it.

## What nfleet is

nfleet runs Docker applications on computers you own (desktops, mini-PCs, servers) and looks
after them from one place. It is a single program: the command line tool and the fleet
controller with its web page are the same binary.

- **Deploys and updates** applications on remote Linux computers over SSH. Everything nfleet
  places on a host lives under `/var/lib/nfleet/` and uses `org.nfleet.managed=true`. Teardown
  (`nfleet host deprovision --execute` and `nfleet host bootstrap --remove --execute`) removes
  `/var/lib/nfleet`, managed containers and images, nfleet systemd drop-ins and package holds,
  and the managed SSH account and `/etc/sudoers.d/nfleet`, while leaving pre-existing Docker,
  drivers and system packages untouched.
- **Uses spare capacity.** An application gets one share of CPU and memory while somebody
  uses the computer and another while nobody does, on a weekly schedule. The person at the
  computer can pause everything for a while from a local page.
- **Backs up and moves** applications between computers with their data and keys, and refuses
  to run the same identity in two places.
- **Watches** containers, hosts and what each application reports, keeps the history, and
  sends alerts.

Applications are described by *App Types*, small packages anyone can write. They are installed
from a catalog; nfleet itself knows no application by name.

nfleet is young software (version 0.x) and still has bugs. Expect changes between releases,
read the release notes before you update, and see the notice at the top of this page.

## What you need

- **Controller:** A Linux `x86_64` (`linux/amd64`) computer. The `nfleet` binary is static and
  needs no shared libraries from the system (`python3` is needed only if you run Python-based
  App Type `tools/` on the controller).
- **Each managed host (`0.2.0`):**
  - Linux `x86_64` (`linux/amd64`) with `systemd`
  - OpenSSH server (`sshd`), `sudo`, `bash`, `systemd` (`systemctl`), `flock` (`util-linux`),
    `tar` and `python3`
  - Either **Docker Engine** (with `docker compose`) already installed, or **`apt`
    (`Debian` / `Ubuntu`)** when `nfleet host provision --execute` installs Docker Engine (and,
    on NVIDIA GPU hosts that already have a host NVIDIA driver installed, the NVIDIA Container
    Toolkit)

### What nfleet can do on a host

Enrolling a machine gives the controller administrative control over that host (see
[SECURITY.md](SECURITY.md) for the full trust model):

- The managed SSH account (default `nfleet`) is granted passwordless `sudo` in
  `/etc/sudoers.d/nfleet`, and the controller workspace holds the SSH private key and local
  owner API token.
- The `nfleet-node` agent container mounts `/var/run/docker.sock` on each provisioned host.
- App Type containers and probes run under Docker with whatever `host_requests` you accept
  (containers without `user:` run as `root` inside the container), and App Type `tools/` run on
  the controller without a sandbox. Only install App Types from trusted signed catalogs or
  archives you have audited.

### What nfleet does not do yet

- Managed hosts or controllers on `linux/arm64`, macOS or Windows (`0.2.0` is Linux `x86_64`
  only).
- Host OS, kernel, clock or GPU driver updates, or automated host reboots (nfleet checks host
  health read-only and raises alerts).
- Sandboxing untrusted App Types or multi-tenant untrusted Web UI access.

## Download

Open the [latest release](https://github.com/kxlops/nfleet-releases/releases/latest) and
download two files into one folder:

- `nfleet_<version>_linux_amd64.tar.gz`
- `SHA256SUMS`

Or from a terminal, with the version you want:

```sh
VERSION=0.2.0
BASE=https://github.com/kxlops/nfleet-releases/releases/download/v$VERSION
curl -fLO $BASE/nfleet_${VERSION}_linux_amd64.tar.gz
curl -fLO $BASE/SHA256SUMS
```

## Check the download

**The SHA-256 sum.** In the folder that holds both files:

```sh
sha256sum -c SHA256SUMS
```

It must print `nfleet_<version>_linux_amd64.tar.gz: OK`. Anything else: delete the file and
download it again. The sum is also shown on the release's page, and `nfleet version --check`
of an installed nfleet prints the sum of the newest release for your machine.

**The signature.** The sum tells you the download is whole. The signature tells you that
`SHA256SUMS` itself comes from the publisher of nfleet. A signed release has a third file,
`SHA256SUMS.minisig`, made with [minisign](https://jedisct1.github.io/minisign/). Download it
into the same folder and check it against the public key below:

```sh
curl -fLO $BASE/SHA256SUMS.minisig
minisign -Vm SHA256SUMS -P <the public key below>
```

It must print `Signature and comment signature verified`. The public key of nfleet releases:

<!-- nfleet-release-public-key:begin -->
No signing key has been published yet. Releases without a `SHA256SUMS.minisig` file carry
SHA-256 sums only.
<!-- nfleet-release-public-key:end -->

Take the key from this page once and keep it: a later download is then checked against the
key you already have, not against whatever the page says that day.

## Install or replace the binary

The archive holds the program `nfleet` and the license texts.

```sh
tar -xzf nfleet_${VERSION}_linux_amd64.tar.gz
install -m 0755 nfleet ~/.local/bin/nfleet     # or any folder on your PATH
nfleet version
```

**A first install.** Make a folder for your fleet and create the workspace in it:

```sh
mkdir my-fleet && cd my-fleet
nfleet init
```

From there (every state-changing command prints a dry-run plan first and applies changes only
when `--execute` is added):

1. **Browse and install an App Type** from the signed public catalog (`heartbeat` is built in):
   ```sh
   nfleet type search
   nfleet type register boinc
   ```
2. **Register, bootstrap and provision a host:**
   ```sh
   nfleet host register mini-pc --address 192.0.2.10 --cpus 8 --memory-gib 16
   nfleet host bootstrap mini-pc --admin-user <admin-user> --execute
   nfleet host provision mini-pc --execute
   ```
3. **Create and deploy your first application:**
   ```sh
   nfleet app create boinc mini-pc --execute
   nfleet app secret set boinc-0001 application.account_key
   nfleet app deploy boinc-0001 --execute
   ```
4. **Start the controller service and open the Web UI:**
   ```sh
   nfleet controller start
   nfleet ui
   ```

Full documentation, guides and CLI reference:
**[https://kxlops.github.io/nfleet-docs/](https://kxlops.github.io/nfleet-docs/)**

**Replacing an older nfleet.** Back up your workspace folder first. Put the new binary in place
of the old one as above. Then, in your workspace:

```sh
nfleet update                        # shows what the new version would change across all layers; changes nothing
nfleet update --execute              # upgrades workspace, restarts a loopback controller service, and updates types, hosts and apps
```

Or update one layer at a time (`nfleet update controller --execute`, `nfleet update type --execute`,
`nfleet update host --execute`, `nfleet update app --execute`). If `controller.listen` is set to a
non-loopback network address, run `nfleet controller restart` after `nfleet update controller --execute`
so the service runs the new binary. The release notes say what a release changes and what to expect.

## How nfleet tells you about a new release

The controller looks at this repository once a day and tells you when a newer release is out:
with the alert `nfleet_update_available`, in `nfleet status`, on the Updates page, and with one
line after a command. `nfleet version --check` looks right now.

nfleet only tells. It never downloads or installs a release by itself: replacing the binary is
always the steps above, done by you. The check is turned off with `releases.check_interval: "0s"`
in the workspace's `.nfleet.yml`.

`releases.yaml` in this repository lists the releases in a plain file (with their SHA-256 sums)
for a workspace that should read a file instead of the GitHub API, or a mirror of it.

## Licenses

The released nfleet binaries are licensed under the
[Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0); the text is the file
`LICENSE` inside each archive. It provides nfleet "as is", without warranties of any kind and
without liability for damages, lost data included (sections 7 and 8).

nfleet is built with other open-source components; their licenses are in
`THIRD_PARTY_LICENSES.txt` in the same archive.

## Questions, problems and security

- **Security vulnerabilities:** Do **not** open a public issue. Report security vulnerabilities
  privately via
  [GitHub Private Vulnerability Reporting](https://github.com/kxlops/nfleet-releases/security/advisories/new)
  as described in [SECURITY.md](SECURITY.md).
- **Bugs and questions:** Open an [issue](https://github.com/kxlops/nfleet-releases/issues) in
  this repository. Bug reports are what these test releases are for. Leave out anything private:
  host names, addresses, tokens, SSH keys, wallet addresses.
