# 02-configuration

## Objectif

Installer pfSense CE 2.6.0 sur PFA et PFB, assigner les interfaces (WAN/LAN/OPT1/OPT2), configurer les IP statiques, puis installer Debian 13.8 sur PC1 et le cloner en PC2, avec leurs IP statiques.

## Étapes réalisées

- Installation de pfSense sur PFA et PFB (UFS, Entire Disk).
- Assignation des interfaces : WAN=em0, LAN=em1, OPT1=em2 (tunnel), OPT2=em3 (LAN protégé).
- IP statiques via la console :
  - PFA : LAN 192.168.56.11/24, OPT1 192.2.0.1/24, OPT2 172.16.1.1/24
  - PFB : LAN 192.168.56.12/24, OPT1 192.2.0.2/24, OPT2 172.16.2.1/24
- Changement du mot de passe admin par défaut sur les deux interfaces web pfSense.
- Installation de Debian 13.8 sur PC1 (sans interface graphique, serveur SSH + utilitaires), installation des outils de test (tcpdump, iperf3, nmap, netcat-openbsd, curl).
- Clonage de PC1 en PC2 (clone intégral, nouvelles adresses MAC), renommage du hostname.
- IP statiques sur PC1 (172.16.1.10/24, passerelle 172.16.1.1 ; 192.168.56.21/24) et PC2 (172.16.2.10/24, passerelle 172.16.2.1 ; 192.168.56.22/24) via `/etc/network/interfaces`.

## Captures

- `captures/phase2-configuration-pfsense/pfa-console.png` : menu console PFA avec IP assignées
- `captures/phase2-configuration-pfsense/pfb-console.png` : menu console PFB avec IP assignées
- `captures/phase2-configuration-pfsense/pc1-ip.png` : `ip a` sur PC1
- `captures/phase2-configuration-pfsense/pc2-ip.png` : `ip a` sur PC2

## Problèmes rencontrés et solutions

- PFB s'est retrouvé en `mountroot>` au premier boot : l'installation avait été interrompue (VM fermée avant la fin). Correction : réinstallation complète de pfSense sur PFB sans interrompre le processus.
- Sur PC1, la commande d'installation des outils a échoué deux fois : `sudo` n'existe pas (on est déjà `root`), et le paquet s'appelle `netcat-openbsd` (pas `netcat openbsd`).
- Après la première édition de `/etc/network/interfaces` sur PC1, l'IP statique de `enp0s3` n'était pas appliquée (seulement une adresse link-local) : il a fallu corriger le bloc et relancer `ifdown`/`ifup`.
