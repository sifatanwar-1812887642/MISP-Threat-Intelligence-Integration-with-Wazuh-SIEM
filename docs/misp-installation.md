# MISP 2.5 installation on Ubuntu 24.04 LTS

## Environment
MISP and Wazuh agent: 10.0.2.7. Wazuh manager, indexer and dashboard: 10.0.2.6. The installation lab had approximately 8 GB RAM.

## 1. Preflight
```bash
cat /etc/os-release
free -h
df -h /
lsblk
sudo vgs
sudo lvs
```
The root filesystem was initially 99% full. After confirming available volume-group extents, the lab expanded its root LV using `lvextend -r`. Do not apply the lab-specific device path to another system without checking it.

## 2. Prepare the OS
```bash
sudo apt update
sudo apt upgrade -y
```
If an existing package manager holds the lock, identify it and allow it to finish. Do not delete lock files. After active package operations have ended, use `sudo dpkg --configure -a` and `sudo apt-get --fix-broken install -y` if necessary.

## 3. Install MISP
```bash
cd /tmp
wget --no-cache -O INSTALL.ubuntu2404.sh https://raw.githubusercontent.com/MISP/MISP/refs/heads/2.5/INSTALL/INSTALL.ubuntu2404.sh
head -20 INSTALL.ubuntu2404.sh
tmux new -s misp-install
```
Review the installer before execution. Inside tmux:
```bash
export MISP_DOMAIN=10.0.2.7
export MISP_BASEURL=https://10.0.2.7
sudo -E bash /tmp/INSTALL.ubuntu2404.sh
```
Monitor from another terminal:
```bash
sudo tail -f /var/log/misp_install.log
```

## 4. Verify services
```bash
sudo grep -E "MISP setup complete|You can now access" /var/log/misp_install.log
sudo systemctl is-active apache2 mariadb redis-server supervisor
```
The installer configured Apache, MariaDB, Redis, PHP, Composer, Python dependencies and background workers. The HTTPS interface was reachable at the lab address.

## 5. Credentials
Initial credentials are stored in /root/misp_settings.txt. Do not publish them. The lab minimum password length was 12 characters. With Advanced Auth Keys enabled, the initial API key was blank; the lab generated an AuthKey using the MISP CLI. Prefer a dedicated least-privilege integration account in production.

## 6. Outcome
The source installation guide reports successful deployment and service checks. Proceed to the [integration guide](wazuh-misp-integration.md).
