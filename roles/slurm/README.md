# slurm

This role configures Slurm for NVIDIA Grace Hopper (ARM aarch64) compute nodes running Rocky Linux 10.

## Architectural Deviations from Granite x86 Environment

To maintain cluster parity while supporting the ARM/Rocky 10 architecture, the following succinct deviations are implemented:

*   **Binary Masking**: Uses a persistent systemd bind mount to overlay the ARM Slurm binary (`std.aarch64`) over the global NFS path (`std`). This ensures all system paths and scripts remain identical across architectures.
*   **CGroup V2 Override**: Uses a persistent systemd bind mount to overlay a local `cgroup.conf` over the global NFS version.
    *   *Difference*: Forced to `CgroupPlugin=autodetect` to satisfy the Rocky 10 CGroup V2 requirement (Granite x86 uses V1).
*   **Systemd Service Chain**: The `slurmd.service` is modified with explicit `After=` and `Wants=` dependencies on local bind-mount services.
    *   *Why*: To ensure architecture-specific binaries and configs are physically visible to the daemon before it attempts to initialize.
*   **Local Plugin Compilation**: Requires aarch64-specific compilation of external SPANK plugins (e.g., `spank_iso_netns.so`) to match global `plugstack.conf` requirements.

## Role Features

- **Automated Bind Mounts**: Deploys `slurm-bindmount.service` and `slurm-cgroup-bindmount.service` for boot-time persistence.
- **Service Management**: Custom `slurmd.service` with optimized resource limits (`LimitNOFILE`, `LimitMEMLOCK`, etc.).
- **PAM Integration**: Installs `pam_slurm_adopt` compiled for ARM.
- **Munge**: Syncs the cluster-wide `munge.key` and manages the service.

## ARM Compilation Notes

For true parity with the x86 Granite environment, additional plugins must be compiled for aarch64.

### Compiling `spank_iso_netns.so` for ARM:
Run on a GH200 node:
```bash
gcc -I/uufs/granite/sys/srcdir/slurm/24.11.5/ \
    -I/uufs/granite/sys/builddir/slurm/24.11.5-aarch64/ \
    -fPIC -shared -lcap \
    -o spank_iso_netns.so \
    /uufs/granite/sys/srcdir/spank_iso_netns/20250711/spank_iso_netns.c
```
Install binary to: `/uufs/granite/sys/installdir/slurm/24.11.5-aarch64/lib/slurm/spank_iso_netns.so`

## Usage

```bash
ansible-playbook -i inventory.ini main.yml --tags slurm
```
