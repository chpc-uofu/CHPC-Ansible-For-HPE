# firewalld

This role configures the firewall for Grace Hopper Rocky 10 nodes, based on the standard configuration for Granite compute nodes.

## Technical Details (Point by Point)

- **Ensures firewalld Installation**: Verifies the `firewalld` package is present and the service is enabled and started.
- **Custom Service Definitions**: Deploys XML files for specific services:
    - `prometheus-node-exporter`: Opens TCP port `9100`.
    - `supremm`: Opens TCP ports `9100`, `9306`, `9290`, and `9400` for XDMoD/Prometheus exporters.
- **Zone-Based Access Control**:
    - **Internal Zone**: Configures a source-based zone for `155.101.3.0/24`, allowing `ssh`, `snmp`, and the custom services above.
    - **Trusted Zone**: Explicitly white-lists and accepts all traffic from several CHPC management and internal subnets (e.g., `10.242.x.x`, `155.101.x.x`).
    - **Public Zone**: The default catch-all zone, allowing only `ssh` and bound to the primary `eth0` and `ib0` interfaces.
- **Global Configuration**:
    - Sets the default zone to `public`.
    - Ensures the `nftables` backend is used.
    - Explicitly enables `AllowZoneDrifting` for source-based zone matching across interfaces.
- **Service Management**:
    - Ensures `firewalld.service` is started and enabled at boot.
    - Uses `firewall-cmd --reload` as a handler to apply service and zone changes safely.
    - Restarts the service if `firewalld.conf` is modified.

## Usage
Include this role in your playbook for Grace Hopper compute nodes.
