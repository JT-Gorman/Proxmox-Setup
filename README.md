# Proxmox-Setup
Creating this repo documenting the initial Proxmox setup

## Pre-Install Prep
1. Gather the following:
   - Ethernet cable
   - USB stick
   - [Supported hardware](https://www.proxmox.com/en/products/proxmox-virtual-environment/requirements)
2. Download the ISO from [Proxmox](https://proxmox.com) and write it to the USB stick
   - Windows: use [Rufus](https://rufus.ie)
   - Mac/Linux/Windows: use [balenaEtcher](https://etcher.balena.io/)
3. Decide the hostname/FQDN and IP plan
   - Pick an IP on your router's subnet that is outside the DHCP pool
   - Confirm it is unused: check the router's DHCP range and device list, and ping the address
4. Find the server's MAC address
   - Check the sticker near the Ethernet port, the BIOS, or the installer's network screen
5. Create a DHCP reservation on your router, tying the IP to that MAC
   - Some routers only allow reservations for devices they have seen via DHCP
   - If so, shrink the DHCP pool so it excludes your chosen IP instead

## Install
6. Plug the Ethernet cable and USB stick into the server
7. Power on and open the boot menu (or BIOS) to boot from the USB
   - The key varies by manufacturer: F2, F10, F12, Del, or Esc
8. Choose **Install Proxmox VE (Graphical)**
9. Go through the install screens
   - Select the disk, set your password, and configure the network
10. **Network Configuration**
    - Management interface: select the Ethernet port (e.g. `nic0`)
    - Hostname (FQDN):
      - `.internal`: choose two labels, `[hostname].[your chosen name].internal`
      - `home.arpa`: choose only the hostname, `[hostname].home.arpa`
    - IP Address (CIDR): the IP from step 3, with `/24`
    - Gateway and DNS: usually your router's IP
      - If unsure, run `ipconfig /all` on a Windows machine on your network and look for "Default Gateway" and "DNS Servers"

## Access the Web Interface
11. From another device on the same network, open `https://<server-ip>:8006`
12. Accept the self-signed certificate warning
13. Log in as `root` with your install password, realm **Linux PAM standard authentication**
14. Dismiss the "No valid subscription" popup if it appears

## Verify
- Run `ip a` on the server: the bridge `vmbr0` should show your IP and `state UP`
