# Liens
- https://github.com/OpenMediaVault-Plugin-Developers/installScript

# Installation Open Media Vault sur Odroid HC2 et HC4
En préambule, la version d'OMV que vous installerez est dépendante de la version de Debian/Armbian.

- Si vous installez une Debian/Armbien en version 12 (bookworm), le script d'installation OMV installera la version 7 de celui-ci, si vous installez une Debian/Armbian en version 13 c'est la version 8 d'OMV qui sera installée.
-  Attention la version OMV7 est maintenant en fin de vie donc le script d'installation a changé

## Installation d'Armbian (debian 12) sur Odroid HC2/HC4

- Configurer la couche réseaux
-- Netplan (modifier le fichier .yaml présent 
- Configurer le hostname du NAS
- Remplacer le serveur SSH "Dropbear" par "OpenSSH" via "dietpi-software" puis "SSH Server", ne pas oublier "Install" pour valider le chaangement.

## Installation d'OMV7 sur une distribution DietPi (bookworm)

script d'installation
Debian 12 : OMV7 : sudo wget -O - https://github.com/OpenMediaVault-Plugin-Developers/installScript/raw/master/installOld7 | sudo bash

J'ai constaté après différentes installation d'OMV 8 sous Armbian 13 (Trixie) que la stabilité n'était pas encore au rendez-vous (perte de l'interface graphique et autres...) et comme j'ai besoin de NAS qui soient stables, j'ai préféré revenir à Armbian 12 (bookworm) avec OMV 7 qui lui a fait ces preuves. De plus, les mises à jour sont toujours disponibles en ce mois de mai 2026.

## Si vous rencontrez un problème de mise à jour de package ou plus simplement d'accès à Internet suite à l'installation d'OMV sur une DietPi
Attention un problème avec "systemd-resolved" risque de se poser (conflit entre resolved et ifupdown) donc il est important de désactiver resolved en utilisant les commandes suivantes :

Vérifions que le service "systemd-resolved" est bien démarré

`systemctl is-active systemd-resolved`

Si la réponse est "active" dans ce cas, nous allons le désactiver une bonne fois pour toute.

`sudo systemctl stop systemd-resolved`

`sudo systemctl disable systemd-resolved`

`sudo systemctl mask systemd-resolved`

Puis reconfigurer le resolv.conf

`echo "nameserver 1.1.1.1" | sudo tee /etc/resolv.conf`
