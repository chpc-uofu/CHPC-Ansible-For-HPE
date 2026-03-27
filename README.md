# HPE GreenLake Managed Service Environment Discussion Points

This repository contains a selection of cherry-picked Ansible roles from our Granite Compute environment, which is one of our Slurm clusters. These roles are provided to HPE representatives as discussion points for the HPE GreenLake managed service environment. The configurations represent some of our OS-level requirements for compute nodes.

## Key Discussion Points

1. **Firewall and Metrics Configuration**
   The `firewalld` role includes specific service definitions for our metrics collection infrastructure. The following ports are opened:
   - **Prometheus Node Exporter**: TCP Port `9100`
   - **XDMoD Supremm (Prometheus Exporters)**: TCP Ports `9100`, `9306`, `9290`, and `9400`

2. **Campus Authentication and `authselect`**
   The `campus_authentication` role configures the system's authentication profile using `authselect`. The specific command used to configure the system is:
   ```bash
   /usr/bin/authselect select sssd with-pamaccess without-nullok --force
   ```

3. **PAM Modifications and Custom Profiles**
   The `slurm` role further modifies the PAM configuration and utilizes a custom `authselect` profile.
   - **Custom Profile**: A custom profile `sssd-slurm` is created and selected using the following command:
     ```bash
     authselect select custom/sssd-slurm with-pamaccess without-nullok --force
     ```
   - **PAM Files**: The following files are modified or deployed:
     - `/etc/pam.d/slurm`
     - `/etc/authselect/custom/sssd-slurm/system-auth`
     - `/etc/authselect/custom/sssd-slurm/password-auth`
   - **Note**: These files are provided in their "after" state (post-`authselect` execution). We want to emphasize that these files are not fully illustrative without a before-and-after comparison, as they are part of the managed `authselect` profile.

4. **Mounts and Sysbranch**
   Our environment relies on specific mount points, particularly the `sysbranch` which is hard mounted to ensure availability for the Lmod environment and other system-wide tools.
   - **Mount Point**: `/uufs/chpc.utah.edu/sys`
   - **Implementation**: Managed via systemd mount and automount units:
     - `/etc/systemd/system/uufs-chpc.utah.edu-sys.mount`
     - `/etc/systemd/system/uufs-chpc.utah.edu-sys.automount`
