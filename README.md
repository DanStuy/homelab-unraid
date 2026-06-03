# 🖥️ homelab-unraid

> Personal homelab built on **Unraid**, bridging a legacy NAS to modern Windows clients via NFS → SMB, running self-hosted media, network, and download services via Docker — with persistent mounts, permission handling, and automated scripts.

[🇧🇷 Leia em Português](README.pt-BR.md)

---

## 📐 Architecture Overview

```
                        ┌──────────────────────────────────────────────────────┐
                        │                     UNRAID SERVER                    │
                        │                   192.168.18.200                     │
                        │                                                      │
                        │  ┌─────────────┐  ┌───────────┐  ┌───────────────┐  │
                        │  │   Jellyfin  │  │  Pi-hole  │  │ qBittorrent   │  │
                        │  │   (Docker)  │  │  (Docker) │  │   (Docker)    │  │
                        │  └─────────────┘  └───────────┘  └───────────────┘  │
                        │                                                      │
                        │  ┌──────────────────────────────────────────────┐   │
                        │  │              Storage                          │   │
                        │  │  Array: WD 2TB (ext4)                        │   │
                        │  │  Cache: SSD 128GB (btrfs)                    │   │
                        │  │  UA Dev1: WD 500GB ext4  → hd-500gb          │   │
                        │  │  UA Dev2: Toshiba 500GB ntfs → HD-500-Toshiba│   │
                        │  └──────────────────────────────────────────────┘   │
                        └───────────────┬──────────────────────────────────────┘
                                        │
                    ┌───────────────────┼────────────────────┐
                    │                   │                    │
               NFS (v3)            SMB (v2/v3)          DNS queries
                    │                   │                    │
     ┌──────────────▼──────┐  ┌────────▼────────┐  ┌───────▼────────┐
     │ Seagate BlackArmor  │  │ Windows Client  │  │ Local Network  │
     │       220 NAS       │  │   (daniel)      │  │  (all devices) │
     │  192.168.18.240     │  └─────────────────┘  └────────────────┘
     └─────────────────────┘
```

---

## 🗄️ Hardware

| Component | Spec | Role |
|---|---|---|
| **Server** | Dell OptiPlex (x86) | Unraid host |
| **Array Disk** | WD 2TB (sdd) — ext4 | Main storage array |
| **Cache** | SSD 128GB (sde) — btrfs | Cache pool |
| **Boot** | SanDisk Cruzer Blade 16GB (sdc) — vfat | Unraid OS boot |
| **UA Disk 1** | WD 500GB (sdb) — ext4 | Unassigned: `hd-500gb` |
| **UA Disk 2** | Toshiba 500GB (sda) — ntfs | Unassigned: `HD-500-Toshiba` |
| **Legacy NAS** | Seagate BlackArmor 220 | NFS source (`192.168.18.240`) |

---

## 🗂️ Storage Layout

### Array & Unassigned Devices

| Share | Path | Filesystem | Size |
|---|---|---|---|
| Array principal | `/mnt/user` | ext4 | 2 TB |
| Cache | `/mnt/cache` | btrfs | 128 GB |
| hd-500gb | `/mnt/disks/hd-500gb` | ext4 | 500 GB |
| HD-500-Toshiba | `/mnt/disks/HD-500-Toshiba` | ntfs | 500 GB |

### Remote NFS Shares (BlackArmor → Unraid)

| Share | Source | Mount Point | Purpose |
|---|---|---|---|
| `storagenas_nas-500gb-01-midias` | `STORAGENAS:/500HD/NAS-500GB-01-MIDIAS` | `/mnt/remotes/STORAGENAS_NAS-500GB-01-MIDIAS` | Media files |
| `storagenas_nas-500gb-02-docs` | `STORAGENAS:/500SHD/NAS-500GB-02-DOCS` | `/mnt/remotes/STORAGENAS_NAS-500GB-02-DOCS` | Documents |

---

## 🐳 Docker Services

### 🎬 Jellyfin
> Open-source media server for streaming movies, series, and music.

- **Image:** `jellyfin/jellyfin`
- **Port:** `8096`
- **Media path:** mapped to array/unassigned disk shares
- **Access:** `http://192.168.18.200:8096`

### 🛡️ Pi-hole
> Network-wide DNS-based ad blocker.

- **Image:** `pihole/pihole`
- **Port:** `53` (DNS), `80` (web UI)
- **Access:** `http://192.168.18.200/admin`
- **Function:** Acts as primary DNS server for all local devices, blocking ads and trackers at the network level

### 📥 qBittorrent
> Self-hosted torrent client with web UI.

- **Image:** `lscr.io/linuxserver/qbittorrent`
- **Port:** `8080` (web UI)
- **Access:** `http://192.168.18.200:8080`
- **Download path:** mapped to array or unassigned disk

---

## 🔌 NFS → SMB Bridge (BlackArmor)

### The Problem

The BlackArmor 220 runs an old SMB stack that is slow and incompatible with modern Windows. By re-exporting its shares through Unraid via NFS → SMB, we get full Windows compatibility and better performance.

### Plugins Required

- **Unassigned Devices** — Mounts remote NFS shares outside the array
- **Unassigned Devices Plus** — Enables persistent SMB re-export of remote mounts

### NFS Mount Config (`/boot/config/plugins/unassigned.devices/samba_mount.cfg`)

```ini
[STORAGENAS:/500HD/NAS-500GB-01-MIDIAS]
protocol="NFS"
ip="STORAGENAS.LOCAL"
path="/500HD/NAS-500GB-01-MIDIAS"
share="NAS-500GB-01-MIDIAS"
smb_share="yes"
automount="yes"
nfs_options="rw,vers=3,nolock,soft"
script="yes"

[STORAGENAS:/500SHD/NAS-500GB-02-DOCS]
protocol="NFS"
ip="STORAGENAS.LOCAL"
path="/500SHD/NAS-500GB-02-DOCS"
share="NAS-500GB-02-DOCS"
smb_share="yes"
automount="yes"
nfs_options="rw,vers=3,nolock,soft"
script="yes"
```

### SMB Global Settings (`/boot/config/smb-extra.conf`)

```ini
[global]
server signing = mandatory
client signing = auto
map to guest = never
server min protocol = SMB2
server max protocol = SMB3
```

---

## 🔑 Permission Handling

### The Challenge

The BlackArmor 220 enforces `root_squash` on all NFS exports — mapping every remote user to UID/GID `65534` (`nfsnobody`). Default permissions (`755`) block writes from Windows clients via SMB. `chmod`/`chown` from Unraid is blocked at the NFS root level.

### Post-Mount Scripts

**`/boot/config/plugins/unassigned.devices/scripts/STORAGENAS_NAS-500GB-01-MIDIAS.sh`**
```bash
#!/bin/bash
if [ "$1" == "mount" ]; then
    chmod -R 777 /mnt/remotes/STORAGENAS_NAS-500GB-01-MIDIAS/ 2>/dev/null
    chown -R nfsnobody:nfsnobody /mnt/remotes/STORAGENAS_NAS-500GB-01-MIDIAS/ 2>/dev/null
fi
```

**`/boot/config/plugins/unassigned.devices/scripts/STORAGENAS_NAS-500GB-02-DOCS.sh`**
```bash
#!/bin/bash
if [ "$1" == "mount" ]; then
    chmod -R 777 /mnt/remotes/STORAGENAS_NAS-500GB-02-DOCS/ 2>/dev/null
    chown -R nfsnobody:nfsnobody /mnt/remotes/STORAGENAS_NAS-500GB-02-DOCS/ 2>/dev/null
fi
```

---

## 🚀 Boot Persistence

The `nfsnobody` user (UID 65534) must be recreated on every boot since Unraid runs in RAM.

**`/boot/config/go`** (runs at startup):
```bash
groupadd -g 65534 nfsnobody 2>/dev/null
useradd -u 65534 -g 65534 -s /bin/false -M nfsnobody 2>/dev/null
```

---

## 📡 Network

| Device | IP | Role |
|---|---|---|
| Seagate BlackArmor 220 | `192.168.18.240` | Source NAS (NFS export) |
| Unraid Server | `192.168.18.200` | Bridge (NFS → SMB) + Docker host |
| Windows Client | DHCP | End user access via SMB |
| All network devices | DHCP | DNS via Pi-hole |

---

## ⚠️ Known Limitations

| Limitation | Cause | Workaround |
|---|---|---|
| Cannot write to share **root** from Windows | `root_squash` blocks `chown` on NFS root | Create root-level folders via `\\192.168.18.240` or `mkdir` in Unraid terminal |
| SSH unavailable on BlackArmor 220 | Firmware limitation | Access directly via SMB at `\\192.168.18.240` |
| SMB shares drop on Samba restart | Unassigned Devices re-registers after restart | Unmount and remount via UI |

---

## 🗺️ Roadmap

| Service | Status | Notes |
|---|---|---|
| Jellyfin | ✅ Running | Media streaming via Docker |
| Pi-hole | ✅ Running | Network-wide DNS ad blocking |
| qBittorrent | ✅ Running | Self-hosted torrent client |
| NFS → SMB Bridge | ✅ Running | BlackArmor re-exported via Unraid |
| **Nextcloud** | 🔜 Planned | Self-hosted cloud storage and file sync |

---

## 💡 Lessons Learned

- **NFS `root_squash`** is enforced at firmware level and cannot be bypassed remotely without shell access — design your permission strategy around it
- **Unassigned Devices Plus** is required for SMB re-export of remote NFS mounts — the base plugin alone won't persist shares
- **`force user`** in `smb.conf` only affects how Samba presents the user to the filesystem — it does not override what NFS enforces on the remote side
- Post-mount scripts are the most reliable way to enforce permissions on NFS-mounted shares in Unraid
- Unraid running in RAM means any user/group created at runtime must be re-created at boot via `/boot/config/go`

---

*Built and documented as part of a personal homelab for IT infrastructure study.*
