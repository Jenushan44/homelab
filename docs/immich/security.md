# Security Configuration

## SSH

SSH keys were set up so I could access the VM from my laptop without using the Ubuntu account password. I generated an Ed25519 key pair on my laptop and added the public key to the server's `authorized_keys` file.

Password authentication was disabled in:

`/etc/ssh/sshd_config.d/00-key-auth.conf`

```text
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
```

After reloading SSH, I tested the connection from a separate PowerShell window to make sure I could still log in.

## Firewall

I configured UFW to block incoming connections by default and allow outgoing connections.

| Port | Protocol | Interface | Purpose |
|------|----------|-----------|---------|
| 22 | TCP | ens18, tailscale0 | SSH |
| 2283 | TCP | ens18, tailscale0 | Immich |
| 41641 | UDP | ens18 | Tailscale |

SSH and Immich access through ens18 is limited to my local network.

## Docker Firewall

While setting up UFW, I learned that Docker creates its own firewall rules and that published container ports can bypass UFW restrictions. To account for this, I added rules to the DOCKER-USER chain to restrict forwarded traffic on port 2283.

The rules are stored in:

`/usr/local/sbin/immich-firewall.sh`

I also created a systemd override for Docker so the rules are reapplied whenever Docker starts.

## Tailscale

Tailscale is installed on the Immich VM and my iPhone. This allows me to access and upload photos outside my home network without opening ports on my router. The Immich mobile app connects using the server's Tailscale IP address.

## Testing

- Tested SSH login using my private key.
- Verified that SSH password authentication was disabled.
- Rebooted the VM and checked that the firewall rules were still active.
- Tested remote access using cellular data.

## Future Improvements

- Encrypt media storage.
- Configure more specific Tailscale access rules.
- Perform more firewall testing.