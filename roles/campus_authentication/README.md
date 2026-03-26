# campus_authentication

This role configures central authentication and identity services (LDAP/Kerberos) for Grace Hopper Rocky 10 nodes.

## Technical Details (Point by Point)

- **Ensures Core Package Installation**: Verifies `authselect`, `sssd`, `krb5-workstation`, `openldap-clients`, and `oddjob-mkhomedir` are present.
- **Configures authselect Profile**: Switches the system to the `sssd` profile with `with-pamaccess` (enables `/etc/security/access.conf` checks) and `without-nullok`.
- **Configures Kerberos**: Sets up `/etc/krb5.conf` for the `AD.UTAH.EDU` realm, pointing to five central CHPC KDC servers.
- **Configures SSSD**: 
    - Uses LDAP as the identity provider and Kerberos as the authentication provider.
    - Connects to `ldap.chpc.utah.edu` and `ldap2.chpc.utah.edu`.
    - Integrates with LDAP for automount (autofs) maps.
    - Enables credential caching for offline login support.
- **Implements Strict Access Control**: Modifies `/etc/security/access.conf` with CHPC-specific rules:
    - Allows `@hpc_ssh` and `@chpc_hpc` groups for all sources.
    - Allows `cron` for all users.
    - Allows local logins for `vtune` and `chpcmaint`.
    - **Default Deny**: Denies login to all users except `root`, members of `wheel`, and specific CHPC administrative groups (`@sysadmin`, `@netadmin`, `@consult`, `@chpc_sudo`).
- **Service Management**:
    - Ensures `sssd.service` and `oddjobd.service` are enabled and running.
    - Triggers restarts of `sssd` and `autofs` when configurations are updated.

## Usage
Include this role in your playbook for Grace Hopper compute nodes.
