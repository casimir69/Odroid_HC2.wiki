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
## Installation ngnix / php / maria-db / PhpMyAdmin
1. Mise à jour de l'OS

`sudo apt update && sudo apt upgrade -y`

2. Installation de nginx et php

`sudo apt install nginx php-fpm php-mysql -y`

3. Relancer le service nginx

`sudo systemctl status nginx`

4. Installation de MariaDB

`sudo apt install mariadb-server -y`

5. Sécurisation de MariaDB

`sudo mariadb-secure-installation`

6. Installation phpMyAdmin

`sudo apt install phpmyadmin php-mbstring php-zip php-gd php-json php-curl -y`

    Important pendant l'installation : Un écran bleu va s'ouvrir pour vous demander quel serveur web configurer automatiquement (apache2 ou lighttpd). Comme vous utilisez Nginx, ne cochez aucun serveur (ne appuyez pas sur Espace pour en sélectionner un), faites simplement tabulation pour aller sur OK et validez. Nginx n'est pas géré nativement par l'installateur interactif.

7. Lier phpMyAdmin à Nginx

Pour rendre phpMyAdmin accessible via votre serveur Nginx, créez un lien symbolique vers le dossier web par défaut (/var/www/html) :
Bash

`sudo ln -s /usr/share/phpmyadmin /var/www/html/phpmyadmin`

Vous pourrez ensuite accéder à l'interface de gestion via votre navigateur à l'adresse :

http://<IP_DE_VOTRE_PI>/phpmyadmin

Voulez-vous que l'on détaille la configuration d'un utilisateur administrateur dédié dans MariaDB pour vous connecter proprement à phpMyAdmin ? 
