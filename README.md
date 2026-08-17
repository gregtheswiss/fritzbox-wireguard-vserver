# FRITZ!Box → WireGuard → Swiss Debian vServer

This repository documents a working setup in which selected devices behind a FRITZ!Box send their IPv4 Internet traffic through a WireGuard tunnel to a Debian vServer in Switzerland.

The setup was created to test an application that rejected locally active VPN connections on the tablet. With this design, no VPN client runs on the tablet itself:

```text
Tablet
  │
  │ normal Wi-Fi
  ▼
FRITZ!Box
  │
  │ WireGuard
  ▼
Debian vServer in Switzerland
  │
  │ NAT / masquerading
  ▼
Internet
```

The result was successful: the tablet appeared on the Internet with the public IPv4 address of the Swiss vServer while no VPN was active locally on the tablet.

---

## Tested environment

### FRITZ!Box

- FRITZ!Box 7530
- FRITZ!OS 8.25
- LAN: `192.168.188.0/24`
- FRITZ!Box LAN address: `192.168.188.1`

### Debian vServer

- Debian Linux
- Public interface: `ens3`
- Public IPv4 used in this setup: `179.237.69.243`
- Docker already installed
- Docker networks present:
  - `172.17.0.0/16`
  - `172.18.0.0/16`

### WireGuard tunnel

- Server: `10.77.77.1`
- FRITZ!Box: `10.77.77.2`
- UDP port: `51820`

Replace all example addresses and keys with your own values.

---

# 1. Install WireGuard on Debian

```bash
sudo apt update
sudo apt install wireguard wireguard-tools nftables
```

Check:

```bash
wg --version
```

---

# 2. Create the server key pair

```bash
sudo sh -c '
umask 077
mkdir -p /etc/wireguard
wg genkey > /etc/wireguard/server_private.key
wg pubkey < /etc/wireguard/server_private.key > /etc/wireguard/server_public.key
'
```

Display the public key:

```bash
sudo cat /etc/wireguard/server_public.key
```

Do **not** share the private key.

---

# 3. Enable IPv4 forwarding

```bash
sudo tee /etc/sysctl.d/99-wireguard-forward.conf >/dev/null <<'EOF'
net.ipv4.ip_forward=1
EOF
```

Apply:

```bash
sudo sysctl --system
```

Check:

```bash
sudo sysctl net.ipv4.ip_forward
```

Expected:

```text
net.ipv4.ip_forward = 1
```

---

# 4. Debian WireGuard configuration

Create:

```bash
sudo nano /etc/wireguard/wg0.conf
```

Example:

```ini
[Interface]
Address = 10.77.77.1/24
ListenPort = 51820
PrivateKey = SERVER_PRIVATE_KEY

PostUp = iptables -I DOCKER-USER 1 -i wg0 -o ens3 -j ACCEPT
PostUp = iptables -I DOCKER-USER 2 -i ens3 -o wg0 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT

PostUp = iptables -t nat -A POSTROUTING -s 192.168.188.0/24 -o ens3 -j MASQUERADE
PostUp = iptables -t nat -A POSTROUTING -s 10.77.77.0/24 -o ens3 -j MASQUERADE

PostDown = iptables -D DOCKER-USER -i wg0 -o ens3 -j ACCEPT
PostDown = iptables -D DOCKER-USER -i ens3 -o wg0 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT

PostDown = iptables -t nat -D POSTROUTING -s 192.168.188.0/24 -o ens3 -j MASQUERADE
PostDown = iptables -t nat -D POSTROUTING -s 10.77.77.0/24 -o ens3 -j MASQUERADE

[Peer]
PublicKey = FRITZBOX_PUBLIC_KEY
AllowedIPs = 10.77.77.2/32, 192.168.188.0/24
```

Important:

- `ens3` must be replaced if the server uses another public interface.
- The `DOCKER-USER` chain is used because Docker already manages the forwarding rules.
- Do not replace the entire nftables ruleset on a Docker host unless you know exactly what you are doing.

Protect the file:

```bash
sudo chmod 600 /etc/wireguard/wg0.conf
```

---

# 5. Open UDP 51820 in the hosting firewall

The provider firewall must allow:

```text
Protocol: UDP
Destination port: 51820
Source: Any
Direction: Inbound
```

WireGuard should listen locally:

```bash
sudo ss -lunp | grep 51820
```

Expected:

```text
0.0.0.0:51820
[::]:51820
```

---

# 6. Important FRITZ!Box key behavior

A FRITZ!Box that already has WireGuard connections already owns a WireGuard identity.

Do **not** blindly import a configuration containing a new FRITZ!Box private key.

FRITZ!OS may reject it with:

```text
Die Konfigurationsdatei kann nicht importiert werden,
da bereits ein Schlüsselpaar existiert.
```

Instead:

1. Open the WireGuard settings of the FRITZ!Box.
2. Download the current WireGuard configuration.
3. Use the already existing FRITZ!Box `PrivateKey` when creating the new import file.
4. Never publish or commit that private key.

The corresponding public key can be calculated with:

```powershell
$priv = ((Get-Content .\fritzbox.conf | Select-String '^PrivateKey').Line -replace '^PrivateKey\s*=\s*','')
$priv | wg pubkey
```

This was important during debugging because visually copying a Base64 key caused an `I` / `l` transcription error.

---

# 7. FRITZ!Box import configuration

Create a WireGuard configuration for the FRITZ!Box using its **existing** private key.

Example:

```ini
[Interface]
PrivateKey = EXISTING_FRITZBOX_PRIVATE_KEY
Address = 10.77.77.2/32

[Peer]
PublicKey = SERVER_PUBLIC_KEY
Endpoint = 179.237.69.243:51820
AllowedIPs = 10.77.77.1/32
PersistentKeepalive = 25
```

The private key must remain private.

The `AllowedIPs` value in the file can initially be the server tunnel address. FRITZ!OS adds the full-tunnel routes when the corresponding options are selected during setup.

---

# 8. Add the connection on the FRITZ!Box

Navigate to:

```text
Internet
→ Freigaben
→ VPN (WireGuard)
→ WireGuard-Verbindung hinzufügen
```

Use the mode for connecting the FRITZ!Box to an existing WireGuard/VPN endpoint and import the configuration.

During setup enable:

```text
[x] Gesamten IPv4-Netzwerkverkehr über die VPN-Verbindung senden
[ ] NetBIOS über diese Verbindung zulassen
[x] Nur bestimmte Geräte im Heimnetz sollen über diese WireGuard-Verbindung erreichbar sein
```

Then select only the devices that should use the Swiss VPN exit.

In the working setup, only the Xiaomi tablet was selected.

After successful setup, the FRITZ!Box displayed remote networks similar to:

```text
10.77.77.1/32
0.0.0.0/0
::/0
```

---

# 9. Existing WireGuard connections can cause route conflicts

A full-tunnel route:

```text
0.0.0.0/0
```

overlaps with all IPv4 destinations.

FRITZ!OS may therefore reject the new configuration if other WireGuard device connections are active.

Example error:

```text
Das Netzwerk der Gegenstelle (0.0.0.0/0)
kollidiert mit dem Netzwerk der bestehenden Gegenstelle
„Pixel“ (192.168.178.203/32).
```

Temporarily disable conflicting WireGuard connections before creating the full-tunnel connection.

They do not necessarily need to be deleted.

---

# 10. Start WireGuard on Debian

```bash
sudo systemctl start wg-quick@wg0
```

Enable it at boot:

```bash
sudo systemctl enable wg-quick@wg0
```

Check:

```bash
sudo systemctl status wg-quick@wg0 --no-pager
sudo wg show
```

A healthy connection looks similar to:

```text
interface: wg0
  public key: SERVER_PUBLIC_KEY
  listening port: 51820

peer: FRITZBOX_PUBLIC_KEY
  endpoint: x.x.x.x:59224
  allowed ips: 10.77.77.2/32, 192.168.188.0/24
  latest handshake: 21 seconds ago
  transfer: ...
```

---

# 11. Debugging the handshake

## Check whether packets reach the server

```bash
sudo tcpdump -ni ens3 'udp and dst port 51820'
```

Repeated packets of length around 148 bytes every ~5 seconds usually indicate repeated WireGuard handshake attempts.

## Enable WireGuard kernel debugging

```bash
sudo modprobe wireguard
sudo sh -c 'echo "module wireguard +p" > /sys/kernel/debug/dynamic_debug/control'
```

Then:

```bash
sudo journalctl -kf
```

A key mismatch appeared as:

```text
wireguard: wg0: Invalid handshake initiation from x.x.x.x:xxxxx
```

In this setup the cause was a transcription error in the FRITZ!Box public key.

---

# 12. Verify traffic inside the tunnel

Capture decrypted WireGuard traffic:

```bash
sudo tcpdump -ni wg0
```

The working setup showed packets sourced from:

```text
10.77.77.2
```

This is important: FRITZ!OS did not forward the selected device traffic with its original LAN source address. It used the FRITZ!Box WireGuard address.

That is why the server must allow:

```ini
AllowedIPs = 10.77.77.2/32, 192.168.188.0/24
```

and why NAT for the WireGuard subnet was added:

```bash
iptables -t nat -A POSTROUTING -s 10.77.77.0/24 -o ens3 -j MASQUERADE
```

---

# 13. Verify NAT

```bash
sudo iptables -t nat -L POSTROUTING -n -v
```

The counter for the WireGuard NAT rule should increase:

```text
MASQUERADE  ...  10.77.77.0/24  ...  ens3
```

---

# 14. Verify the external IP on the client

The selected device should remain a normal FRITZ!Box LAN client, for example:

```text
Xiaomi-Pad-5
192.168.188.21
```

It does **not** receive `10.77.77.2` as its Wi-Fi address.

With the full tunnel active, an external IP test should show the public IP of the Swiss vServer:

```text
179.237.69.243
```

---

# 15. Disable local VPN clients on the device

This turned out to be essential.

During testing, NordVPN was still active on the tablet. It created its own local VPN/TUN interface and an internal `10.x.x.x` address.

This caused two problems:

1. The IP test still showed the NordVPN exit instead of the vServer.
2. An application could still detect that Android itself had an active VPN.

For this architecture to test "VPN on router, but no VPN on tablet", all local VPN clients on the tablet must be disconnected.

After NordVPN was disabled, the tablet showed:

```text
179.237.69.243
```

and the target application worked.

---

# 16. IPv6

FRITZ!OS displayed:

```text
::/0
```

for the connection, but the Debian side in this setup was configured only for IPv4 NAT.

IPv6 should therefore be checked separately.

Useful tests:

```text
- Does the client receive public IPv6?
- Does IPv6 bypass the tunnel?
- Is IPv6 intentionally disabled/failing for selected clients?
```

Do not assume an IPv4 full tunnel automatically handles IPv6 correctly.

---

# 17. FRITZ!OS limitation: changing selected devices later

In FRITZ!OS 8.25, the selection:

```text
Nur bestimmte Geräte im Heimnetz sollen über diese WireGuard-Verbindung erreichbar sein
```

was available during the setup wizard but was **not editable later** in the WireGuard connection detail view.

If additional devices need to be added later, the connection may need to be recreated through the setup wizard.

The Debian server configuration does not need to change merely because additional FRITZ!Box clients use the same tunnel.

---

# 18. Useful diagnostic commands

## Interface and routes

```bash
ip -br addr
ip route
```

## WireGuard

```bash
sudo wg show
```

## Listening socket

```bash
sudo ss -lunp | grep 51820
```

## WireGuard interface traffic

```bash
sudo tcpdump -ni wg0
```

## External WireGuard packets

```bash
sudo tcpdump -ni ens3 'udp and dst port 51820'
```

## NAT counters

```bash
sudo iptables -t nat -L POSTROUTING -n -v
```

## Docker forwarding rules

```bash
sudo iptables -L DOCKER-USER -n -v
```

## Kernel log

```bash
sudo journalctl -kf
```

---

# 19. Security notes

Never commit:

```text
PrivateKey =
PresharedKey =
SSH private keys
```

Recommended `.gitignore`:

```gitignore
*.key
*.conf.private
*.secret
secrets/
```

If example WireGuard configurations are committed, always replace private keys with placeholders.

---

# 20. Final working path

```text
Xiaomi Pad
192.168.188.21
    │
    │ normal Wi-Fi
    ▼
FRITZ!Box 7530
192.168.188.1
WireGuard: 10.77.77.2
    │
    │ UDP/51820
    ▼
Debian vServer
WireGuard: 10.77.77.1
Public IPv4: 179.237.69.243
    │
    │ MASQUERADE
    ▼
Internet
```

External IPv4 seen by the selected tablet:

```text
179.237.69.243
```

No VPN client was active on the tablet itself.

---

## Result

The setup provides a practical per-device Internet exit through a Swiss Debian vServer while the client device itself remains connected only to a normal Wi-Fi network.

This is useful for testing applications that behave differently when Android/iOS itself reports an active VPN connection.
