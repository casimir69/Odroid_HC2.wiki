# Installation Open Media Vault sur ODROID HC2 et HC4
Installation d'OMV7 sur une distribution DietPi (bookworm)

Attention un problème avec "systemd-resolved" risque de se poser (conflit entre resolved et ifupdown) donc il est important de désactiver resolved en utilisant les commandes suivantes :

Vérifions que le service "systemd-resolved" est bien démarré

`systemctl is-active systemd-resolved`

Si la réponse est "active" dans ce cas, nous allons le désactiver une bonne fois pour toute.

`sudo systemctl stop systemd-resolved`

`sudo systemctl disable systemd-resolved`

`sudo systemctl mask systemd-resolved`

Puis reconfigurer le resolv.conf

`echo "nameserver 1.1.1.1" | sudo tee /etc/resolv.conf`
