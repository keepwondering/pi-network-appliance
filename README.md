# Pi Network Appliance (Pi-hole + WireGuard)

This repo deploys a Raspberry Pi as a "boring reliable" network appliance:
- Pi-hole (DNS + ad blocking)
- WireGuard VPN (via wg-easy)

## Requirements
- You can SSH into the Pi (Debian Trixie Lite)
- The Pi has a static DHCP reservation or static IP (recommended)

## Quick start

1) Edit `ansible/inventory.ini` and set your Pi IP + SSH user.

2) Deploy:

```sh
make deploy
```
## Access the VPN UI using the Pi's LAN address

The wg-easy role allows VPN clients to open `http://<Pi LAN IP>:51821`.
The UI uses HTTP unless you separately configure TLS.

wg-easy masquerades VPN traffic leaving its container. When a client accesses the
host's published UI port, UFW sees the Docker bridge source, not `10.8.0.x`.
The role discovers the current bridge and adds a persistent UFW rule scoped to
that interface, its IPv4 subnet, `pihole_ip_primary` (the Pi's LAN address), and
`wg_ui_port`. This does not open the UI to arbitrary external sources. Discovery
runs again on each deployment so container IP changes do not invalidate the rule.

To reconcile only this rule on an existing appliance, without recreating containers:

```sh
ansible-playbook -i ansible/inventory.ini ansible/site.yml --tags wireguard_ui_access
```

From a Linux VPN client, verify the normal LAN URL through the tunnel:

```sh
curl --interface wg0 -I http://192.168.0.2:51821
```

Rerun the tagged playbook to verify idempotency. UFW retains its rule across reboot.
