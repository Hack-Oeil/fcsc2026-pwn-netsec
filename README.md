# FCSC 2026 netsec

Vous êtes chargé de réaliser un exercice de red team sur une entreprise importante. Après moult jours passés à vous introduire au sein du réseau de votre cible, vous êtes à deux doigts d’atteindre votre objectif. Il vous reste seulement à accéder au serveur central de l’entreprise pour réussir, mais malheureusement celui-ci semble invulnérable.

Votre unique piste pour compromettre cette machine est un mystérieux service en écoute sur le port 1337. Par chance, au cours de votre intrusion vous avez précédemment découvert le fichier `netsec.tar.xz` qui semble être un backup provenant de ce serveur.

Pour accéder au challenge, connectez-vous en SSH à l’intérieur du réseau d’entreprise : `ssh -p 4000 ctf@localhost`.

Une fois connecté, le serveur cible est joignable à l’addresse `192.168.2.2` sur le port `1337`: `nc 192.168.2.2 1337`.

Auteur : Quanthor_ic

Origine : [netsec](https://hackropole.fr/fr/challenges/pwn/fcsc2026-pwn-netsec/)


## Challenge
[files/netsec.tar.xz](files/netsec.tar.xz)

-----------

## Installation manuel
Vous n'utilisez pas l'application **les CTFs de Cyrhades** ? C'est dommage !
Mais voici comment installer ce CTF manuellement :

> git clone https://github.com/Hack-Oeil/fcsc2026-pwn-netsec.git

> cd fcsc2026-pwn-netsec

> docker compose -f docker-compose-default.yml up

-----------

## Sur le site officiel hackropole.fr
> https://hackropole.fr/fr/challenges/pwn/fcsc2026-pwn-netsec/
