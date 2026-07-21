# Proxmox LXC Setup

Follow these steps to run the PowerMeter Hub Server in a Debian LXC container on Proxmox VE.

> Proxmox recommends running Docker workloads in a QEMU virtual machine. This LXC setup is a lighter community option, but Docker-in-LXC has a larger security and compatibility surface. If it is unreliable on your host, use a small Debian VM and start at [Install Docker](#2-install-docker).

## Prerequisites

- Proxmox VE with a Debian 12 or Debian 13 container template.
- One unused or DHCP-reserved LAN address for the container. This guide uses `10.0.0.213`.
- A local DNS server that can override the Efergy `sensornet.info` hostname, such as Pi-hole, pfSense, dnsmasq or AdGuard Home.

The `legacy-nginx` service deliberately supports obsolete SSLv3 clients. Keep this deployment on a trusted LAN or isolated IoT VLAN and **do not expose TCP port 443 to the Internet**.

## 1. Create the LXC container

1. Download a Debian 12 or Debian 13 container template in Proxmox.
2. Create a container with settings similar to:
   - Unprivileged container: enabled
   - CPU: 1 core
   - Memory: 1 GB
   - Root disk: 8 GB or larger
   - Network bridge: `vmbr0`
   - IPv4: a static address or a DHCP reservation, for example `10.0.0.213/24`
   - Start at boot: enabled
3. Open the container's **Options -> Features** and enable:
   - `Nesting`
   - `Keyctl`
4. Start the container and open its console.

For a new container, the same feature configuration can be applied from the Proxmox host shell. Replace `<CTID>` with the container ID:

```sh
pct stop <CTID>
pct set <CTID> -features nesting=1,keyctl=1
pct start <CTID>
```

`keyctl` is required for Docker in an unprivileged Proxmox container. Enabling nesting exposes additional host kernel information to the guest, which is another reason to keep the container unprivileged and dedicated to this application. See the [Proxmox `pct` documentation](https://pve.proxmox.com/pve-docs/pct.1.html) for the feature descriptions and Proxmox's VM recommendation.

## 2. Install Docker

Run the following commands as `root` inside the Debian container. They use Docker's official Debian repository.

```sh
apt update
apt install -y ca-certificates curl nano
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

cat > /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker
docker run --rm hello-world
docker compose version
```

Docker maintains the current commands in its [Debian installation guide](https://docs.docker.com/engine/install/debian/).

## 3. Create the Compose application

Create a persistent data directory and a Compose file:

```sh
install -d -m 0750 /opt/powermeter-hub/data
nano /opt/powermeter-hub/compose.yaml
```

Paste the following configuration. Update the timezone, voltage, power factor, MQTT settings, and management URL for your environment.

```yaml
services:
  hub-server:
    image: ghcr.io/devoldschool/powermeter_hub_server/hub-server:latest
    restart: unless-stopped
    volumes:
      - /opt/powermeter-hub/data:/app/data:rw
    environment:
      TZ: "Australia/Brisbane"
      LOG_LEVEL: "INFO"
      # Common mains voltages: AU/UK = 230, US = 120
      MAINS_VOLTAGE: "230"
      # H1/H2 hubs use 0.6; H3 hubs use 1.0
      POWER_FACTOR: "0.6"
      # Number of months to retain; 0 keeps everything
      HISTORY_RETENTION_MONTHS: "0"
      MQTT_ENABLED: "false"
      MQTT_BROKER: "homeassistant.local"
      MQTT_PORT: "1883"
      # MQTT_USER: "mqtt-user"
      # MQTT_PASS: "change-me"
      HA_DISCOVERY: "false"
      ENERGY_MONTHLY_RESET: "false"
      # Optional link shown in Home Assistant device information
      DEVICE_URL: "https://10.0.0.10:8006"

  legacy-nginx:
    image: ghcr.io/devoldschool/powermeter_hub_server/legacy-nginx:latest
    restart: unless-stopped
    ports:
      - "443:443"
    depends_on:
      - hub-server
```

The published `legacy-nginx` image already contains the compatibility Nginx configuration and self-signed certificate required by the old hub. Only the SQLite data directory needs a persistent mount.

## 4. Start and verify the services

Validate the Compose file before starting it:

```sh
docker compose -f /opt/powermeter-hub/compose.yaml config
docker compose -f /opt/powermeter-hub/compose.yaml pull
docker compose -f /opt/powermeter-hub/compose.yaml up -d
docker compose -f /opt/powermeter-hub/compose.yaml ps
docker compose -f /opt/powermeter-hub/compose.yaml logs --tail=100
```

Test the proxy from inside the container:

```sh
curl -k https://127.0.0.1/check_key.html
```

The expected response is:

```text
success
```

The `-k` option is expected because the compatibility proxy uses a self-signed certificate.

## 5. Redirect the Efergy hub with local DNS

Create local DNS records that resolve the hostname used by the hub to the LXC address, `10.0.0.213` in this example.

| Hub version | Local DNS records |
| --- | --- |
| H1 | `<device-mac>.sensornet.info` and `<device-mac>.keys.sensornet.info` |
| H2 | `<device-mac>.h2.sensornet.info` |
| H3 | `<device-mac>.h3.sensornet.info` |

Examples:

| Domain | Address |
| --- | --- |
| `aa.bb.cc.dddddd.sensornet.info` | `10.0.0.213` |
| `aa.bb.cc.dddddd.keys.sensornet.info` | `10.0.0.213` |
| `41.0a.04.001ec0.h2.sensornet.info` | `10.0.0.213` |

Check the result from another LAN device, specifying your local DNS server if necessary:

```sh
nslookup 41.0a.04.001ec0.h2.sensornet.info <DNS_SERVER_IP>
```

Power-cycle the Efergy hub after the DNS record is active, then follow the application logs:

```sh
docker compose -f /opt/powermeter-hub/compose.yaml logs -f
```

The server logs the detected hub version after the first packet. Set `POWER_FACTOR` to `0.6` for H1/H2 or `1.0` for H3, then recreate the containers:

```sh
docker compose -f /opt/powermeter-hub/compose.yaml up -d
```

## Updating and backups

Update the images with:

```sh
docker compose -f /opt/powermeter-hub/compose.yaml pull
docker compose -f /opt/powermeter-hub/compose.yaml up -d
```

Back up `/opt/powermeter-hub/data`, or include the container root disk in regular Proxmox backups. If the data directory is moved to a separate Proxmox mount point, enable that mount point's backup option.

## Troubleshooting

### Docker does not start inside the container

- Confirm that the LXC is unprivileged and both `nesting` and `keyctl` are enabled.
- Fully stop and start the LXC after changing features.
- Check `journalctl -u docker --no-pager` inside the container.
- If the host kernel or storage driver remains incompatible, use a Debian QEMU VM as recommended by Proxmox.

### Port 443 is already in use

Check the process that owns the port:

```sh
ss -ltnp 'sport = :443'
```

The Efergy hub expects HTTPS on port 443, so stop or move the conflicting service rather than changing the published PowerMeter port.

### The containers run but no readings arrive

- Confirm the hub's exact hostname resolves to the LXC address from the same DNS server used by the hub.
- Confirm TCP port 443 is allowed from the hub's VLAN to the LXC.
- Set `LOG_LEVEL` to `DEBUG`, recreate the containers, and inspect the logs.
- Power-cycle the hub after changing DNS.
- If MQTT is enabled, separately confirm the LXC can reach the broker on TCP port 1883.
