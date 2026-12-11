# Security Policy & Host Trust Model

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Please report suspected vulnerabilities privately through **GitHub Private Vulnerability Reporting** in this repository:

- **[Report a vulnerability privately (`kxlops/nfleet-releases`)](https://github.com/kxlops/nfleet-releases/security/advisories/new)**

Include the `nfleet` version (`nfleet version`), affected command or component, reproduction steps, and impact. Leave out real host names, IP addresses, API tokens, SSH keys, and wallet/account credentials.

> **For testing only (`0.x`):** These releases are published for testing and evaluation, provided "as is" under the Apache License 2.0 without warranties or liability for lost data. Always maintain independent backups of keys, wallets, and application data outside `nfleet`.

---

## Security Model: What `nfleet` Can Do on a Managed Host

`nfleet` is a remote fleet administration tool. Bootstrapping and provisioning a machine gives the controller administrative privileges on that host:

1. **Passwordless `sudo` for the managed SSH account:**
   - `nfleet host bootstrap <host> --execute` sets up a dedicated account (default `nfleet`) with the controller workspace's SSH public key and writes `/etc/sudoers.d/nfleet` with passwordless `sudo` (`NOPASSWD: ALL`).
   - Treat the managed SSH account as **root-equivalent** on that computer.
2. **Controller workspace holds fleet-wide credentials:**
   - The controller workspace stores the SSH private key (`.data/nfleet/ssh/id_ed25519`), pinned `known_hosts`, local owner API token (`.data/nfleet/api-owner.token`), and plaintext app secrets (`apps/<id>/secrets.yaml`), all with `0600` file permissions.
   - Compromising the controller workspace compromises every managed host. Keep the controller workspace on a trusted, access-controlled machine and back it up securely.
3. **Host agent (`nfleet-node`) mounts `/var/run/docker.sock`:**
   - `nfleet-node` runs on each provisioned host with `/var/run/docker.sock` mounted so it can collect container metrics, switch weekly CPU/memory schedules, and manage container holds. Docker socket access is root-equivalent on the host.
4. **App Types execute as trusted packages:**
   - App Type containers and probes run under Docker on managed hosts with any `host_requests` (`devices`, `binds`, `ports`, `cap_add`, etc.) you accept, and containers without `user:` in their compose template run as `root` inside the container.
   - App Type `tools/` (`nfleet type tool <type>:<tool>`) run directly on the controller machine as your OS user **without a sandbox**.
   - **Only install App Types from signed catalogs you trust or archives/folders you have audited (`--trust` + `--sha256`).**
5. **Local-by-default HTTP listeners:**
   - **Controller Web UI & API (`127.0.0.1:8088`):** Protected by API bearer tokens or single-use `nfleet ui open` login links plus same-origin checks. Keep `:8088` on loopback, Tailscale, or an SSH tunnel — never expose it directly to the public internet.
   - **Host-local Pause UI (`127.0.0.1:7420`):** Password-free by design for the person at the computer, bound to `127.0.0.1:7420` by default with `Host` and `Origin`/`Sec-Fetch-Site` guards.

---

## Real Managed Host Requirements (`0.2.0`)

- **Controller machine:** Linux `x86_64` (`linux/amd64`). The `nfleet` binary is statically linked; optional Python-based App Type `tools/` run on the controller require `python3` (and any modules the tool imports, such as `python3-yaml`).
- **Each managed host:**
  - **OS & Architecture:** Linux `x86_64` (`linux/amd64`) with `systemd`
  - **Required tools:** OpenSSH server (`sshd`), `sudo`, `bash`, `systemd` (`systemctl`), `flock` (`util-linux`), `tar`, and `python3`
  - **Docker Engine:** Either pre-installed Docker Engine with Docker Compose v2 (`docker compose`), or `apt` (`Debian` / `Ubuntu`) when `nfleet host provision <host> --execute` installs Docker Engine (and optional NVIDIA Container Toolkit on GPU hosts that already have an NVIDIA driver installed).

---

## What `nfleet` Does Not Do Yet (`0.2.0`)

- **No `linux/arm64`, macOS, or Windows support yet:** `0.2.0` supports `linux/amd64` only for both the controller and managed hosts.
- **No host OS, kernel, clock, or GPU driver upgrades or reboots:** `nfleet` never updates OS packages, NVIDIA drivers, or system clock settings and never reboots hosts; it checks host health read-only and raises alerts (`host_clock`, `host_gpu_driver`).
- **No sandboxing for untrusted App Types:** Neither controller-side `tools/` nor host-side containers/probes isolate untrusted third-party App Type authors.
- **No multi-tenant untrusted Web UI isolation:** Roles (`viewer`, `assistant`, `operator`, `owner`) are designed for a single operator or trusted team, not untrusted tenants.
