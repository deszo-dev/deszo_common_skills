# Storage, lifecycle and recovery runbook

Read for disk pressure, repeated build growth, cleanup or host maintenance. All mutation commands are examples to use only with the authorization and checks in SKILL.md. Never run all commands as a batch.

## Read-only diagnosis

Use explicit contexts/builders and inspect versions/help before using optional flags:

```sh
docker context show
docker version
docker info --format '{{.ID}}'
docker buildx ls
docker system df
docker system df -v
docker ps -a --size
docker volume ls
docker buildx du --builder BUILDER
docker buildx du --builder BUILDER --format "table {{.ID}}  {{.Size}}  {{.Shared}}  {{.Reclaimable}}  {{.Description}}"
```

Replace BUILDER with the inspected builder name. Use targeted docker inspect / docker volume inspect, showing only necessary fields (mounts, labels, sizes, state), not full environment/credentials. Compare docker --context NAME info --format '{{.ID}}' for aliases; matching Engine IDs and docker driver normally imply one built-in cache, not two. A docker-container driver may keep a separate state volume. Inspect orphan builder containers and ownership; never manually delete their state because of a name match.

Use buildx du --verbose or JSON output when available. A star on size denotes shared storage; a star on ID denotes mutable cache. A shared record can be reclaimable while the image keeps the bytes. An unshared record is a better candidate but still not guaranteed physical savings. Capture consistent before/after snapshots, including Private/Shared/Reclaimable/Total. Logs, engine internals, filesystem metadata and inactive image stores may not be fully accounted for by system df. Do not add overlapping figures or use image virtual size times tag count. Check host capacity and per-filesystem usage.

## Control routine growth

Set a budget based on actual disk size, peak concurrent builds, active DBs, rebuild cost and shared-host policy. Monitor cache and host free space before/after build batches; record deltas. Define a warning and stop threshold (leave enough headroom for the expected peak). A policy is not a filesystem quota.

For the built-in docker driver, merge GC settings into existing daemon.json / Docker Desktop Settings > Docker Engine; never replace unrelated config. Example starting point, subject to owner approval:

```json
{
  "builder": {
    "gc": {
      "enabled": true,
      "defaultKeepStorage": "10GB"
    }
  },
  "log-driver": "local"
}
```

GC is policy-driven and does not cap every build or VHDX. A 10 GB target can coexist with a larger reported total because shared records remain or GC has not run. Other drivers use their supported BuildKit daemon configuration (buildkitd.toml and GC policies); do not blindly reuse daemon.json settings. Confirm whether a restart is required and coordinate it. The local log driver rotates logs; a changed default only applies to new/recreated containers. For json-file explicitly set max-size/max-file according to the workload. Preserve required audit logs in approved storage.

Keep permanent databases in named, backed-up volumes; keep disposable tests in separately named/labelled volumes; do not assume external means backed up. For caches, use GC/explicit scoped retention; for images retain release/rollback tags and prune only known obsolete outputs. For ephemeral jobs clean exact resources on success/failure/cancellation after exporting required evidence. Use the project name for Compose isolation, but confirm it before down. A stopped container may still contain evidence or protect an image/volume from removal.

## Scoped cleanup (after approval)

- Cache-only: inspect selected builder and active builds, then consider `docker buildx prune --builder BUILDER --max-used-space 10GB` (verify flag support; pick the budget). A filter such as until=168h may further narrow scope if appropriate. Avoid --all unless necessary; --all includes internal/frontend records. Do not use --force to bypass review. Record actual reported reclaimed bytes and remeasure disk.
- Images: remove explicitly approved image references, not all unused images; check rollback, local-only builds, shared layers and other projects. An image with no container reference may still be needed.
- Containers: stop/remove exact owned IDs only. Stop is disruptive; rm loses the writable layer. --rm for future disposable runs does not replace evidence export.
- Volumes: zero links is a reference count, not proof of disposability. Confirm contents, owner, retention and restore requirements. Remove exact approved disposable volume only. Do not touch DB volumes or unknown volumes under a generic cleanup task.
- Avoid global pruning, force, reset, WSL unregister, manual deletion of Docker internal files and direct removal of the virtual disk.

## Windows / Docker Desktop WSL 2 disk recovery

Use only for a confirmed local Windows host using the WSL2 backend, not native Linux, Windows containers, Hyper-V, or a remote context. Internal mount paths and layout differ by Desktop version. Do not assume a user's path.

1. Compare the actual Docker disk image location (Docker Desktop settings) and host free space. PowerShell example for default location:

```powershell
Get-ChildItem "$env:LOCALAPPDATA\Docker" -Recurse -Filter *.vhdx |
  Select-Object FullName,@{Name="SizeGiB";Expression={[math]::Round($_.Length / 1GB,2)}}
Get-PSDrive C
wsl -l -v
wsl -d docker-desktop -u root -- df -h
```

Use df only if that internal distro exists and is already running/approved to start. Identify the actual data mount by filesystem/device, e.g. /mnt/docker-desktop-disk on some versions. Do not sum aliases or overlay mounts of the same filesystem. PowerShell 1GB is 2^30 bytes; Docker CLI typically reports decimal GB. File Length and NTFS allocated bytes may differ for sparse files. Compare actual host free space too. VHDX virtual maximum is not used host space. Guest free space may exceed physical host capacity.

2. If Docker data really needs cleanup, use scoped approved cleanup first. If used bytes inside the guest are already much smaller than VHDX, extra deletion may be unnecessary. Consider optional TRIM only when the exact mount is confirmed and supported (e.g. `wsl -d docker-desktop -u root -- fstrim -v /mnt/docker-desktop-disk`). This is a version-dependent internal Desktop operation, not a universal supported Docker CLI. Do not run if unsupported, on the wrong mount or with active incompatible work. TRIM output is not reclaimed host bytes. Never fill the disk with zeros to compact it.

3. Before compaction: obtain maintenance approval; make consistent backups of important databases/volumes (and local-only images as needed), preferably off the constrained disk; verify restore plan. Fully stop applications gracefully, quit Docker Desktop or use supported `docker desktop stop`, then `wsl --shutdown` (affects all WSL distributions, so coordinate). Verify Docker is stopped and the target disk is detached. A full VHDX backup requires Docker fully stopped; do not copy a live disk as a reliable backup.

4. Only then, from an elevated Windows shell, launch diskpart, select the verified dynamic VHDX and inspect the selected file, state and association before compaction. Example (replace ABSOLUTE_PATH with the discovered path; never select the system disk):

```text
select vdisk file="ABSOLUTE_PATH"
detail vdisk
compact vdisk
exit
```

Stop if the disk is attached writable, not the expected file or not dynamic. Optimize-VHD is an alternative where the supported Hyper-V module and preconditions are satisfied. Do not force detach or unregister WSL. Success is not guaranteed to reclaim a particular number of bytes.

5. Record VHDX size and host free space again, restart Desktop, validate Docker context, image/container/volume inventory, and start/check authorized services and database integrity. Report logical Docker cleanup and physical Windows recovery separately. If compaction fails, stop and investigate; do not improvise a factory reset.

On native Linux diagnose the real filesystem (df, scoped du when appropriate), containerd vs classic image store, data-root, logs and mounts instead. Do not apply the WSL procedure.
