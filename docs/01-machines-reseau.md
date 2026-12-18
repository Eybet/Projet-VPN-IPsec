# 01-machines-reseau

## Objectif

Créer la maquette réseau dans VirtualBox : un réseau host-only pour l'administration, deux réseaux internes (PFA_PFB pour le tunnel, LAN_A et LAN_B pour les réseaux protégés), et les 4 VMs (PFA, PFB, PC1, PC2) avec les cartes réseau correspondant au plan d'adressage.

## Étapes réalisées

- Création du réseau "VirtualBox Host-Only Ethernet Adapter" : IPv4 192.168.56.1/24, serveur DHCP désactivé (on utilise des IP statiques).
- Création de PFA : type BSD / FreeBSD (64-bit), 1024 Mo RAM, 1 CPU, disque 8 Go VDI, ISO pfSense CE 2.6.0 monté.
- Création de PFB : identique à PFA.
- 4 cartes réseau Intel PRO/1000 MT Desktop sur PFA et PFB :
  - Carte 1 : NAT (accès Internet pour les mises à jour pfSense)
  - Carte 2 : Réseau privé hôte (administration via l'interface web)
  - Carte 3 : Réseau interne `PFA_PFB` (futur tunnel IPsec)
  - Carte 4 : Réseau interne `LAN_A` (sur PFA) ou `LAN_B` (sur PFB)
- Création de PC1 et PC2 : type Linux / Debian (64-bit), 1024 Mo RAM, disque 8 Go, 2 cartes réseau (LAN_A/LAN_B + host-only), ISO Debian 13.8 netinst monté.

## Captures

- `captures/phase1-machines-reseau/01-hostonly.png` : réseau host-only, DHCP désactivé
- `captures/phase1-machines-reseau/02-pfa-creation-vm.png` : création de la VM PFA (type BSD/FreeBSD, ISO pfSense)
- `captures/phase1-machines-reseau/02-pfa-carte1-nat.png`, `02-pfa-carte2-hostonly.png`, `02-pfa-carte3-tunnel.png`, `02-pfa-carte4-lanA.png` : les 4 cartes réseau de PFA
- `captures/phase1-machines-reseau/02-pfb-carte3-tunnel.png`, `02-pfb-carte4-lanB.png` : cartes réseau de PFB (carte 1 NAT et carte 2 host-only identiques à PFA)
- `captures/phase1-machines-reseau/00-vms-creees.png` : les 4 VMs (PFA, PFB, PC1, PC2) créées dans le gestionnaire VirtualBox

## Problèmes rencontrés et solutions

- Le serveur DHCP du réseau host-only était activé par défaut (VirtualBox l'active automatiquement à la création du réseau) : il a fallu le désactiver manuellement dans les propriétés du réseau, car le projet impose des IP statiques sur ce réseau d'administration.
