# Tailscale

This is the remote access service. It connects your own devices to the Raspberry Pi from anywhere, and lets them use Pi-hole for DNS.
It needs no router port forwarding. Do not forward any ports for it, especially not port 53 (DNS).

## Setup

### 1. Start the container

Set `TAILSCALE_HOSTNAME` in `.env`, then run this from the root of the repo:

```bash
docker compose up -d tailscale
```

### 2. Sign in

Get the login link from the logs, then open it on any device:

```bash
docker compose logs tailscale
```

Use the newest link in the logs. The container waits 24 hours for you to sign in, then restarts with a new link.
If the page doesn't load, try another network, because some block Tailscale.

The login is saved in `services/tailscale/state`, which git ignores because it contains this machine's private key.

### 3. Keep the Pi signed in

A machine's login expires after a while by default, which would cut off remote access.
On the [Machines page](https://login.tailscale.com/admin/machines), open the menu next to the Pi and select **Disable key expiry**.
Remove the machine from that page if the Pi is ever lost or stolen.

### 4. Connect your phone

Install the Tailscale app, sign in with the same account and turn on the VPN.
Then open `http://<Tailscale IP>/admin`, using the Pi's `100.x.y.z` address from the Machines page. The Pi-hole login page should load.

### 5. Use Pi-hole for DNS

Do this only after step 4 works, because your devices lose DNS if they can't reach Pi-hole.

1. Check that `PIHOLE_LISTENING_MODE=all` is in `.env`. Pi-hole ignores Tailscale devices otherwise.
2. On the [DNS page](https://login.tailscale.com/admin/dns), select **Add nameserver**, then **Custom**, and enter the Pi's `100.x.y.z` address.
3. Turn on **Override DNS servers**.

To undo this, turn off **Override DNS servers**. If the Pi is offline, turn off Tailscale on your device to get DNS back.

## What goes through Tailscale

Only DNS and traffic to your own Tailscale devices. Other browsing still uses your normal connection, and other devices on your home network are not reachable.

## Troubleshooting

```bash
docker exec tailscale tailscale status
docker exec tailscale tailscale ip -4
```

If the container can't find `/dev/net/tun`, run `sudo modprobe tun` on the Pi.

See the [Docker parameters](https://tailscale.com/docs/features/containers/docker/docker-params) and [Pi-hole guide](https://tailscale.com/docs/solutions/block-ads-all-devices-anywhere-using-raspberry-pi) for more.
