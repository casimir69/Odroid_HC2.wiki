## Configuration réseau
1. Créer un nouveau fichier pour la nouvelle configuration de la carte réseau

`sudo nano /etc/netplan/20-static-ip.yaml`

2. Coller et adapter la configuration ci-dessous

`network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      addresses:
        - 192.168.1.100/24
      routes:
        - to: default
          via: 192.168.1.254
      nameservers:
        addresses:
        - 192.168.1.254`

3. Supprimer l'ancienne configuration en DHCP

`sudo rm /etc/netplan/10-dhcp-all-interfaces.yaml`

4. Modifier les permissions du fichier de configuration de Netplan

`sudo chmod 600 /etc/netplan/20-static-ip.yaml`

5. Appliquer votre nouvelle configuration

`sudo netplan apply`

6. Relancer votre session SSH avec la nouvelle IP

