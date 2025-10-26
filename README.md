# AutoFS - Universal File Server

A comprehensive automated file server deployment system for Debian-based Linux distributions. AutoFS provides storage device discovery, network configuration, and web-based file management with a single-command installation.

## Features

- **Automated Deployment**: One-command installation process
- **Universal Storage Support**: Auto-discovery and mounting of multiple filesystems
  - ext2/ext3/ext4, XFS, Btrfs, F2FS, NILFS2
  - NTFS, exFAT, FAT32, HFS+
  - ReiserFS, JFS
- **Network Configuration**: Automatic NAT bridge setup with static internal IP
- **Web Interface**: Professional dark-themed web UI for file management
- **Multi-device Support**: Handles multiple storage devices simultaneously
- **System Integration**: Optional auto-start on boot

## Quick Start

### Prerequisites

- Debian 12 (Bookworm) or compatible distribution
- Root/sudo access
- Active internet connection

### Installation

Download and run the launcher script:

```bash
curl -fsSL https://raw.githubusercontent.com/GlitchLinux/autoFS/main/SCRIPTS/AUTOFS-Launcher.sh | sudo bash
```

Or clone and run manually:

```bash
git clone https://github.com/GlitchLinux/autoFS.git
cd autoFS
sudo bash SCRIPTS/AUTOFS-Launcher.sh
```

## Deployment Stages

AutoFS deploys in four automated stages:

### Stage 1: Dependencies Installation
- Removes UFW firewall (replaced with iptables)
- Installs required system packages
- Creates directory structure

### Stage 2: Network Configuration
- Sets up NAT bridge interface
- Configures static IP (192.168.100.1)
- Establishes iptables firewall rules

### Stage 3: Storage Discovery
- Scans for all attached storage devices
- Auto-mounts detected filesystems
- Creates accessible mount points

### Stage 4: Web Server
- Deploys Python-based file server
- Configures web interface on port 8080
- Applies professional UI theme

## Access

After installation, access your file server at:

- **Internal**: http://192.168.100.1:8080
- **External**: http://YOUR_IP:8080

### Interface Sections

- `/drives/` - Mounted storage devices
- `/system/` - System files and directories

## Auto-start on Boot (Optional)

To enable AutoFS to start automatically on boot, add this line to `/etc/bash.bashrc`:

```bash
cd /home/SCRIPTS/ && bash stage2-network-config.sh && bash stage3_storage.sh && bash stage4_webserver.sh
```

## Manual Stage Execution

Run individual stages as needed:

```bash
cd /home/SCRIPTS/

# Stage 1: Install dependencies
sudo bash stage1-dependencies.sh

# Stage 2: Configure network
sudo bash stage2-network-config.sh

# Stage 3: Mount storage
sudo bash stage3_storage.sh

# Stage 4: Start web server
sudo bash stage4_webserver.sh
```

## Included Packages

AutoFS includes 55+ pre-packaged Debian packages for comprehensive system support:

### Core Tools
- openssh-client/server, curl, git, python3-pip

### Network Utilities
- nginx, apache2-utils, dnsmasq, avahi-daemon
- iptables, fail2ban, certbot

### Storage Management
- btrfs-progs, xfsprogs, e2fsprogs, f2fs-tools
- ntfs-3g, exfat-fuse, dosfstools, hfsplus
- lvm2, mdadm, cryptsetup, parted, gdisk

### System Monitoring
- htop, iotop, iftop, sysstat, vnstat
- smartmontools, nmap, strace, ltrace

### Python Web Frameworks
- python3-flask, python3-bottle, python3-cherrypy3

## Directory Structure

```
/var/www/autofs/     - Web server files
/mnt/autofs/         - Mount point base directory
/etc/autofs/         - Configuration files
/var/log/autofs/     - Log files
/home/SCRIPTS/       - Deployment scripts
```

## Security Considerations

- AutoFS removes UFW and uses iptables for firewall management
- Default web server runs on port 8080
- Network bridge provides isolated internal network (192.168.100.0/24)
- All services run with appropriate system permissions

## Troubleshooting

### Web server not accessible
Check if the service is running and firewall rules are configured:
```bash
sudo netstat -tlnp | grep :8080
sudo iptables -L -n -v
```

### Storage not mounting
Review mount logs:
```bash
cat /var/log/autofs/mount.log
lsblk -f
```

### Network issues
Verify bridge configuration:
```bash
ip addr show
ip route show
```

## System Requirements

- **OS**: Debian 12 (Bookworm) or compatible
- **RAM**: Minimum 512 MB (1 GB+ recommended)
- **Storage**: 200 MB for packages + space for your data
- **Network**: Ethernet or WiFi interface

## Contributing

Issues and pull requests are welcome. Please ensure:

- Scripts are tested on Debian 12
- Follow existing code style
- Include descriptive commit messages

## License

This project is provided as-is for educational and system administration purposes.

## Support

For issues or questions:
- Open an issue on GitHub
- Check logs in `/var/log/autofs/`
- Review script output for error messages

---

**AutoFS** - Making file server deployment simple and universal.
