# Immich

## Overview

Immich was deployed to store and backup photos and videos from my phone without having to rely on cloud storage services such as Google Photos or iCloud. It runs on a separate Ubuntu Server VM using Docker Compose. Photos and videos are stored on a dedicated virtual disk and Tailscale is used to access the server outside my home network.

## VM Configuration

| Component | Configuration |
|-----------|---------------|
| VM ID | 101 |
| Hostname | immich-server-01 |
| OS | Ubuntu Server 24.04 LTS |
| CPU | 4 vCPUs |
| RAM | 8 GiB |
| OS Disk | 32 GiB |
| Media Disk | 50 GiB |
| Port | 2283/TCP |

## Services

| Service | Purpose |
|---------|---------|
| Immich Server | Photo and video management |
| Immich Machine Learning | Facial recognition and smart search |
| PostgreSQL | Application data and metadata |
| Valkey | Caching and job management |

## Documentation

- [Docker Deployment](docker.md)
- [Storage Configuration](storage.md)
- [Security Configuration](security.md)
- [Remote Access](remote-access.md)
- [Backup and Recovery](backup.md)
- [Troubleshooting](troubleshooting.md)

## Status

Deployed and operational.