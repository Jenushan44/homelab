# Storage Configuration

## Overview

Immich uses a separate virtual disk for photo and video storage. This keeps media files separate from the operating system and allows storage capacity to be expanded when needed. 

## Disk Configuration

| Component | OS Disk | Media Disk |
|-----------|---------|------------|
| Proxmox Device | scsi0 | scsi1 |
| Capacity | 32 GiB | 50 GiB |
| Storage | local-lvm | local-lvm |
| Ubuntu Device | /dev/sda | /dev/sdb |

Both virtual disks are stored on the physical SSD and the separate 1 TB HDD is used for backups. 

## Filesystem Setup

The media disk was formatted using ext4 and mounted at `/mnt/immich`.

```bash
sudo mkfs.ext4 /dev/sdb
sudo mkdir -p /mnt/immich
sudo mount /dev/sdb /mnt/immich
```

The formatting command was used during the initial setup only and running it again would erase the existing media files.

## Persistent Mount

The disk UUID was obtained with: 

```bash
sudo blkid /dev/sdb
```

An entry was added to `/etc/fstab/` so that the disk mounts automatically when the VM starts.

```text
UUID=<disk-uuid> /mnt/immich ext4 defaults 0 2
```

The mount configuration was verified with: 

```bash
sudo systemctl daemon-reload
sudo mount -a
df -h /mnt/immich
```

## Immich Storage

The upload location was configured in the Immich `.env` file: 

```env 
UPLOAD_LOCATION=/mnt/immich/library
```

Immich manages these directories within this location: 

| Directory | Purpose |
|-----------|---------|
| library | Organized media files |
| upload | Uploaded media |
| thumbs | Generated thumbnails |
| encoded-video | Transcoded videos |
| profile | User profile images |
| backups | Internal database backups |

## Storage Monitoring

Check available storage: 

```bash
df -h /mnt/immich
```