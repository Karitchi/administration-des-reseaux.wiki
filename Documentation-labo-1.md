# Documentation

- Groupe: 32
- Contributeurs: Nicolas biermez (karitchi), YANDO FOTSO Noël Junior (Yanstart)

## Installation de Proxmox dans une machine virtuelle

1. Se connecter à [hyp-03.lssystem.be](https://hyp-03.lssystem.be).
2. Entrer le nom d'utilisateur `stu32`.
3. Entrer le mot de passe `Test1234`.
4. Une fois connecté, changer le mot de passe.
5. Démarrer la machine virtuelle disponible dans le menu de gauche.
6. Installer Proxmox en suivant l'installateur graphique.
7. Sélectionner le pays, le fuseau horaire et le clavier.
8. Entrer un mot de passe et une adresse e-mail.
9. Choisir le disque de 8 Go.
10. Configurer l'adresse IP : `172.16.0.32/24`.
11. Configurer la passerelle : `172.16.0.1`.
12. Configurer le DNS : `1.1.1.1`.
13. Définir le nom de domaine complet (FQDN) : `hyp-stu-32.ephec.lab`.
14. Sélectionner l'interface réseau pour le bridge LAN.

## Préparation de l'hyperviseur virtuel

1. Se connecter au réseau de l'EPHEC.
2. Ouvrir l'application `Remote Desktop Connection`.
3. Se connecter à la machine `jump` à l'adresse `193.190.65.82:33893`.
4. Ouvrir un navigateur et entrer l'adresse `172.16.0.32:8006`.
5. Accepter le certificat auto-signé.
6. Sélectionner l'hyperviseur.
7. Dans la section `Network`, créer deux bridges Linux avec les paramètres par défaut.
8. Appliquer la configuration.
9. Dans la section `Disks`, créer un volume ZFS en RAID 1 avec les deux disques disponibles et nommer le volume `VMs`.
10. Dans la section `Datacenter > hyp-stu-32 > local > ISO`, télécharger l'ISO de Debian 12 en entrant son URL.

## Création de machines virtuelles dans l'hyperviseur

1. Cliquer sur le bouton bleu `Create VM` en haut à droite dans Proxmox.
2. Dans `General`, entrer le `Node` : `hyp-stu-32`, le `VM ID` : `101`, et le nom `debian-01`.
3. Dans `OS`, choisir `Use CD/DVD disc image file (ISO)`, sélectionner `local` comme stockage, choisir l'image ISO Debian 12, puis définir `Linux` et la version `6.x - 2.6 Kernel`.
4. Dans `Disks`, choisir le stockage `VMs` et définir une taille de disque de 4 Go.
5. Dans `CPU`, sélectionner 4 cœurs et choisir le type `host`.
6. Dans `Memory`, allouer 2000 Mo de RAM.
7. Dans `Network`, choisir le bridge `vmbr0`.
8. Finaliser la création de la machine virtuelle.

## Configuration de Debian 12

1. Démarrer la machine virtuelle et installer Debian 12.
2. Attribuer l'adresse IP : `172.16.0.132/24`.
3. Définir la passerelle : `172.16.0.1`.
4. Installer Debian sur tout le disque.

## Clonage de la VM

1. Éteindre la machine virtuelle.
2. Faire un clic droit sur la VM, puis la cloner deux fois pour obtenir trois VMs.
3. Dans `Hardware` de la première VM, sélectionner le bridge `vmbr1`.
4. Dans `Hardware` de la deuxième VM, sélectionner `vmbr2`.
5. Pour la troisième VM, ajouter une interface réseau et configurer les bridges `vmbr1` et `vmbr2`.

## Modification de la configuration de Debian 12

1. Changer le nom d'hôte (hostname) de la première VM en `debian-01` dans `/etc/hostname` et `/etc/hosts`.
2. Changer le nom d'hôte de la deuxième VM en `debian-02`.
3. Changer le nom d'hôte de la troisième VM en `debian-03`.
4. Identifier les interfaces réseau connectées à chaque bridge dans les 3 VMs.
5. Modifier l’adresse IP de la première VM dans `/etc/network/interfaces` à `172.16.1.132/24`.
6. Modifier l’adresse IP de la deuxième VM à `172.16.2.132/24`.
7. Pour la troisième VM, configurer les adresses IP `172.16.1.1/24` et `172.16.2.1/24`.
8. Redémarrer les VMs avec `sudo reboot`.
