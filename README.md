# docker-inventree
Docker setup for running Netboot.xyz behind a Traefik reverse-proxy with Authentik Identity Provider

## Docker setup
1. Initialize config by running init.sh: `./init.sh`
1. Input personal information into `.env`
1. Make sure that Docker network `traefik` exists, `docker network ls`
1. Run `docker compose up -d` and check logs

## Router setup
### Unifi
1. Open Unifi Site Manager
1. Go to your router device
1. Click `Settings` (cog wheel icon in left side menu)
1. Click your network
1. Scroll down and check the box for `Network Boot` and set:
    - Server: <LOCAL_IP_OF_NETBOOT_HOST>
    - File: netboot.xyz.efi (for UEFI boot)