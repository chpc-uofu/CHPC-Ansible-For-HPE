# sysbranch

This role provides access to the central CHPC software stack and environment settings (Lmod modules) for Grace Hopper Rocky 10 nodes.

## Technical Details (Point by Point)

- **Environment Integration (Lmod Shim)**:
    - Deploys `/etc/profile.d/z50-chpc.sh` (Bash) and `/etc/profile.d/z50-chpc.csh` (C-shell).
    - These scripts source the central CHPC environment configuration from `/uufs/chpc.utah.edu/sys/etc/chpc.sh` for all regular users (UID > 1000).
- **SystemD Automount for /uufs**:
    - Uses specialized SystemD `.mount` and `.automount` units instead of `/etc/fstab` for the software stack.
    - **Source**: `eth.vast.chpc.utah.edu:/sys/uufs/chpc.utah.edu/sys`.
    - **Path**: `/uufs/chpc.utah.edu/sys`.
    - **NFS Options**: Configured with `nfsvers=3` and `nolock` for optimized performance with the VAST storage backend.
- **Service Management**:
    - Ensures `uufs-chpc.utah.edu-sys.automount` is enabled and started.
    - Automatically triggers the mount by accessing the directory during the task execution.
    - Verifies the resulting `.mount` unit is `active`.
- **Package Dependencies**:
    - Ensures `tcsh` is installed to support C-shell environment initialization.

## Usage
Include this role in your playbook for Grace Hopper compute nodes.
