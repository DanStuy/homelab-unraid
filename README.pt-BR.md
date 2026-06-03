# 🖥️ homelab-unraid

> Homelab pessoal construído no **Unraid**, fazendo a ponte entre um NAS legado e clientes Windows modernos via NFS → SMB, rodando serviços self-hosted de mídia, rede e download via Docker — com montagens persistentes, gerenciamento de permissões e scripts automatizados.

[🇺🇸 Read in English](README.md)

---

## 📐 Visão Geral da Arquitetura

```
                        ┌──────────────────────────────────────────────────────┐
                        │                   SERVIDOR UNRAID                    │
                        │                   192.168.18.200                     │
                        │                                                      │
                        │  ┌─────────────┐  ┌───────────┐  ┌───────────────┐  │
                        │  │   Jellyfin  │  │  Pi-hole  │  │ qBittorrent   │  │
                        │  │   (Docker)  │  │  (Docker) │  │   (Docker)    │  │
                        │  └─────────────┘  └───────────┘  └───────────────┘  │
                        │                                                      │
                        │  ┌──────────────────────────────────────────────┐   │
                        │  │                 Armazenamento                 │   │
                        │  │  Array: WD 2TB (ext4)                        │   │
                        │  │  Cache: SSD 128GB (btrfs)                    │   │
                        │  │  UA Dev1: WD 500GB ext4  → hd-500gb          │   │
                        │  │  UA Dev2: Toshiba 500GB ntfs → HD-500-Toshiba│   │
                        │  └──────────────────────────────────────────────┘   │
                        └───────────────┬──────────────────────────────────────┘
                                        │
                    ┌───────────────────┼────────────────────┐
                    │                   │                    │
               NFS (v3)            SMB (v2/v3)         Consultas DNS
                    │                   │                    │
     ┌──────────────▼──────┐  ┌────────▼────────┐  ┌───────▼────────┐
     │ Seagate BlackArmor  │  │ Cliente Windows │  │  Rede Local    │
     │       220 NAS       │  │   (daniel)      │  │ (todos devices)│
     │  192.168.18.240     │  └─────────────────┘  └────────────────┘
     └─────────────────────┘
```

---

## 🗄️ Hardware

| Componente | Especificação | Função |
|---|---|---|
| **Servidor** | Dell OptiPlex (x86) | Host do Unraid |
| **Disco do Array** | WD 2TB (sdd) — ext4 | Array principal de armazenamento |
| **Cache** | SSD 128GB (sde) — btrfs | Pool de cache |
| **Boot** | SanDisk Cruzer Blade 16GB (sdc) — vfat | Boot do Unraid OS |
| **UA Disco 1** | WD 500GB (sdb) — ext4 | Unassigned: `hd-500gb` |
| **UA Disco 2** | Toshiba 500GB (sda) — ntfs | Unassigned: `HD-500-Toshiba` |
| **NAS Legado** | Seagate BlackArmor 220 | Origem NFS (`192.168.18.240`) |

---

## 🗂️ Estrutura de Armazenamento

### Array e Unassigned Devices

| Share | Caminho | Sistema de Arquivos | Tamanho |
|---|---|---|---|
| Array principal | `/mnt/user` | ext4 | 2 TB |
| Cache | `/mnt/cache` | btrfs | 128 GB |
| hd-500gb | `/mnt/disks/hd-500gb` | ext4 | 500 GB |
| HD-500-Toshiba | `/mnt/disks/HD-500-Toshiba` | ntfs | 500 GB |

### Shares NFS Remotos (BlackArmor → Unraid)

| Share | Origem | Ponto de Montagem | Finalidade |
|---|---|---|---|
| `storagenas_nas-500gb-01-midias` | `STORAGENAS:/500HD/NAS-500GB-01-MIDIAS` | `/mnt/remotes/STORAGENAS_NAS-500GB-01-MIDIAS` | Arquivos de mídia |
| `storagenas_nas-500gb-02-docs` | `STORAGENAS:/500SHD/NAS-500GB-02-DOCS` | `/mnt/remotes/STORAGENAS_NAS-500GB-02-DOCS` | Documentos |

---

## 🐳 Serviços Docker

### 🎬 Jellyfin
> Servidor de mídia open-source para streaming de filmes, séries e músicas.

- **Imagem:** `jellyfin/jellyfin`
- **Porta:** `8096`
- **Caminho de mídia:** mapeado para shares do array/discos unassigned
- **Acesso:** `http://192.168.18.200:8096`

### 🛡️ Pi-hole
> Bloqueador de anúncios baseado em DNS para toda a rede.

- **Imagem:** `pihole/pihole`
- **Portas:** `53` (DNS), `80` (web UI)
- **Acesso:** `http://192.168.18.200/admin`
- **Função:** Atua como servidor DNS primário para todos os dispositivos da rede local, bloqueando anúncios e rastreadores em nível de rede

### 📥 qBittorrent
> Cliente de torrent self-hosted com interface web.

- **Imagem:** `lscr.io/linuxserver/qbittorrent`
- **Porta:** `8080` (web UI)
- **Acesso:** `http://192.168.18.200:8080`
- **Caminho de download:** mapeado para array ou disco unassigned

---

## 🔌 Bridge NFS → SMB (BlackArmor)

### O Problema

O BlackArmor 220 utiliza uma stack SMB antiga, lenta e incompatível com o Windows moderno. Ao re-exportar seus compartilhamentos pelo Unraid via NFS → SMB, obtemos compatibilidade total com Windows e melhor desempenho.

### Plugins Necessários

- **Unassigned Devices** — Monta compartilhamentos NFS remotos fora do array
- **Unassigned Devices Plus** — Habilita a re-exportação SMB persistente de montagens remotas

### Config de Montagem NFS (`/boot/config/plugins/unassigned.devices/samba_mount.cfg`)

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

### Configurações Globais do SMB (`/boot/config/smb-extra.conf`)

```ini
[global]
server signing = mandatory
client signing = auto
map to guest = never
server min protocol = SMB2
server max protocol = SMB3
```

---

## 🔑 Gerenciamento de Permissões

### O Desafio

O BlackArmor 220 aplica `root_squash` em todos os exports NFS — mapeando todo usuário remoto para UID/GID `65534` (`nfsnobody`). Permissões padrão (`755`) bloqueiam escrita de clientes Windows via SMB. `chmod`/`chown` pelo Unraid é bloqueado no diretório raiz do NFS.

### Scripts Pós-Montagem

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

## 🚀 Persistência no Boot

O usuário `nfsnobody` (UID 65534) precisa ser recriado a cada boot, pois o Unraid roda em RAM.

**`/boot/config/go`** (executado na inicialização):
```bash
groupadd -g 65534 nfsnobody 2>/dev/null
useradd -u 65534 -g 65534 -s /bin/false -M nfsnobody 2>/dev/null
```

---

## 📡 Rede

| Dispositivo | IP | Função |
|---|---|---|
| Seagate BlackArmor 220 | `192.168.18.240` | NAS de origem (export NFS) |
| Servidor Unraid | `192.168.18.200` | Bridge (NFS → SMB) + host Docker |
| Cliente Windows | DHCP | Acesso via SMB |
| Todos os dispositivos | DHCP | DNS via Pi-hole |

---

## ⚠️ Limitações Conhecidas

| Limitação | Causa | Solução |
|---|---|---|
| Não é possível escrever na **raiz** dos shares pelo Windows | `root_squash` bloqueia `chown` no diretório raiz do NFS | Criar pastas na raiz via `\\192.168.18.240` ou `mkdir` no terminal do Unraid |
| SSH indisponível no BlackArmor 220 | Limitação de firmware | Acessar diretamente via SMB em `\\192.168.18.240` |
| Shares SMB caem ao reiniciar o Samba | Unassigned Devices re-registra após restart | Desmontar e remontar via UI |

---

## 🗺️ Roadmap

| Serviço | Status | Observações |
|---|---|---|
| Jellyfin | ✅ Rodando | Streaming de mídia via Docker |
| Pi-hole | ✅ Rodando | Bloqueio de anúncios DNS em toda a rede |
| qBittorrent | ✅ Rodando | Cliente de torrent self-hosted |
| Bridge NFS → SMB | ✅ Rodando | BlackArmor re-exportado via Unraid |
| **Nextcloud** | 🔜 Planejado | Armazenamento e sincronização de arquivos self-hosted |

---

## 💡 Lições Aprendidas

- **`root_squash` no NFS** é aplicado no firmware do NAS e não pode ser contornado remotamente sem acesso shell — projete sua estratégia de permissões levando isso em conta
- **Unassigned Devices Plus** é obrigatório para re-exportação SMB de montagens NFS remotas — o plugin base sozinho não persiste os shares
- **`force user`** no `smb.conf` afeta apenas como o Samba apresenta o usuário ao sistema de arquivos — não sobrescreve o que o NFS aplica no lado remoto
- Scripts pós-montagem são a forma mais confiável de aplicar permissões em shares NFS montados no Unraid
- O Unraid roda em RAM, então qualquer usuário/grupo criado em tempo de execução precisa ser recriado no boot via `/boot/config/go`

---

*Construído e documentado como parte de um homelab pessoal para estudo de infraestrutura de TI.*
