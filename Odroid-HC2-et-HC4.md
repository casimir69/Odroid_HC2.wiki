# Installation Open Media Vault sur ODROID HC2 et HC4
Installation d'OMV7 sur une distribution DietPi (bookworm)

J'ai constaté après différentes installation d'OMV 8 sous Armbian 13 (Trixie) que la stabilité n'était pas encore au rendez-vous (perte de l'interface graphique ...) et comme j'ai besoin de NAS qui soient stables, j'ai préféré revenir à Armbian 12 (bookworm) avec OMV 7 qui lui a fait ces preuves. De plus les mises à jour sont toujours disponibles en ce mois de mai 2026.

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
