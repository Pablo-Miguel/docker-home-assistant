# ℹ️ Info

This repository contains Docker Compose files for installing **Home Assistant**, an open-source home automation platform that puts local control and privacy first.

## 📋 Overview
- **Purpose**: Quick deployment of Home Assistant using Docker Compose
- **Data Persistence**: Container data is stored in Docker volumes for persistence across restarts
- **Volume Path**: `/home/pablo-miguel/docker-volumes/home-assistant/config`

## 🔧 What's Included
- Docker Compose configuration for Home Assistant
- Persistent data volume setup
- Easy deployment scripts

## 🔐 Volume Permissions

Before starting the container, set the appropriate permissions for the Docker volume:

```bash
sudo chown -R root:docker /home/pablo-miguel/docker-volumes/home-assistant
sudo chmod -R 770 /home/pablo-miguel/docker-volumes/home-assistant
```

## ⚙️ Additional Configuration

### Proxy Configuration

Add the following configuration to the `configuration.yaml` file in the container to enable proper proxy support:

```yaml
# HTTP configuration
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 192.168.50.15
    - 192.168.50.0/24
    - 172.19.0.0/16
```