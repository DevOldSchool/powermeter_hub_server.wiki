# Synology NAS Setup

Follow these steps to run the PowerMeter Hub Server on a Synology NAS using Container Manager.

## Prerequisites

- Synology NAS with [Container Manager](https://www.synology.com/en-br/dsm/feature/docker) installed
- SSH access
- Setup macvlan.

## Macvlan guide

Guide based on this [blog](https://blog.prabir.me/posts/creating-macvlan-in-synology-nas/).

1. SSH into the NAS with an admin account.
```sh
ssh admin@<NAS IP> # This guide assumes 10.0.0.200
```
2. Create a macvlan docker network, [guide](https://blog.prabir.me/posts/creating-macvlan-in-synology-nas/)
```sh
sudo docker network create -d macvlan \
  --subnet=10.0.0.0/24 \ 
  --gateway=10.0.0.1 \              # Router IP address
  --ip-range=10.0.0.0/24 \          # Allows 0 - 255 
  --aux-address 'host=10.0.0.200' \ # NAS IP
  -o parent=ovs_eth0 powermeter-macvlan
```
3. Create the macvlan network
```sh
sudo ip link add powermeter-macvlan link eth0 type macvlan mode bridge
```
4. Attach link to NAS
```sh
sudo ip addr add 10.0.0.200/32 dev powermeter-macvlan
```
5. Startup the macvlan
```sh
sudo ip link set powermeter-macvlan up
```
6. Route IP range to new link
```sh
sudo ip route add 10.0.0.200/32 dev powermeter-macvlan
```

7. Add a startup task via Control Panel -> Task Schedule so it persists after reboot.
```sh
ip link add powermeter-macvlan link eth0 type macvlan mode bridge
ip addr add 10.0.0.200/32 dev powermeter-macvlan
ip link set powermeter-macvlan up
ip route add 10.0.0.200/32 dev powermeter-macvlan
```

## Steps

1. Open Container Manager and select Project -> **Create**.
2. Within project name give a value such as `powermeter-hub-server`.
3. Set path to a location of your choosing.
4. Source, choose Create docker-compose.yml
3. Paste the following example into YAML code:
```yml
services:
  hub-server:
    image: ghcr.io/devoldschool/powermeter_hub_server/hub-server:latest
    container_name: hub-server
    restart: unless-stopped
    stdin_open: true
    networks:
      powermeter-macvlan:
        ipv4_address: 10.0.0.212
    ports:
      - "5000:5000"
    volumes:
      - /volume1/Docker/powermeter_hub_server/data:/app/data:rw
    environment:
      TZ: Australia/Brisbane
      # Logging
      LOG_LEVEL: INFO
      # How many months of readings and aggregated values to keep, 0 = keep everything
      HISTORY_RETENTION_MONTHS: 0
      # MQTT
      MQTT_ENABLED: true
      MQTT_BROKER: homeassistant.local
      MQTT_PORT: 1883
      MQTT_USER: mqtt-broker-username-here
      MQTT_PASS: your-password-here
      # Home Assistant
      HA_DISCOVERY: true
      # Setting to true will reset the cumulative energy value each month
      ENERGY_MONTHLY_RESET: false

  legacy-nginx:
    image: ghcr.io/devoldschool/powermeter_hub_server/legacy-nginx:latest
    container_name: legacy-nginx
    restart: unless-stopped
    stdin_open: true
    networks:
      powermeter-macvlan:
        ipv4_address: 10.0.0.213
    ports:
      - "443:443"
    volumes:
      - /volume1/Docker/powermeter_hub_server/legacy-nginx/nginx.conf:/opt/legacy-nginx/conf/nginx.conf:rw
      - /volume1/Docker/powermeter_hub_server/legacy-nginx/server.crt:/opt/legacy-nginx/conf/server.crt:rw
      - /volume1/Docker/powermeter_hub_server/legacy-nginx/server.key:/opt/legacy-nginx/conf/server.key:rw
    environment:
      TZ: Australia/Brisbane
    depends_on:
      - hub-server

networks:
  powermeter-macvlan:
    external: true
    name: powermeter-macvlan
    driver: macvlan

```
   
4. Update network addresses to match your environment.
5. Set environment variables (`MQTT_ENABLED`, `MQTT_BROKER`, etc.)
6. Start the containers and verify logs.