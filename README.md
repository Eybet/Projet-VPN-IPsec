# Projet VPN IPsec (pfSense) : ECE B2-Cyber 2026/2027

Auteur : Azzouz Khalil Mohamed

Tunnel IPsec ESP en mode tunnel (IKEv2, clé partagée PSK) entre deux pare-feux pfSense (PFA et PFB), qui relie deux LAN : 172.16.1.0/24 et 172.16.2.0/24.

## Maquette

```
PC1 (172.16.1.10) -- LAN_A -- [PFA 172.16.1.1 | 192.2.0.1] ==== tunnel IPsec ==== [PFB 192.2.0.2 | 172.16.2.1] -- LAN_B -- PC2 (172.16.2.10)
                                         réseau PFA_PFB : 192.2.0.0/24
```

## Plan d'adressage

| Machine | Carte VirtualBox | Réseau | IP |
|---|---|---|---|
| PFA | 1 NAT (em0, WAN) | NAT | DHCP |
| PFA | 2 Host-only (em1, LAN) | administration | 192.168.56.11/24 |
| PFA | 3 Interne PFA_PFB (em2, TUNNEL) | tunnel | 192.2.0.1/24 |
| PFA | 4 Interne LAN_A (em3) | LAN A | 172.16.1.1/24 |
| PFB | 1 NAT (em0, WAN) | NAT | DHCP |
| PFB | 2 Host-only (em1, LAN) | administration | 192.168.56.12/24 |
| PFB | 3 Interne PFA_PFB (em2, TUNNEL) | tunnel | 192.2.0.2/24 |
| PFB | 4 Interne LAN_B (em3) | LAN B | 172.16.2.1/24 |
| PC1 | 1 Interne LAN_A | LAN A | 172.16.1.10/24, passerelle 172.16.1.1 |
| PC1 | 2 Host-only | administration | 192.168.56.21/24 |
| PC2 | 1 Interne LAN_B | LAN B | 172.16.2.10/24, passerelle 172.16.2.1 |
| PC2 | 2 Host-only | administration | 192.168.56.22/24 |

## Versions des systèmes et logiciels

| Élément | Version |
|---|---|
| Hyperviseur | VirtualBox (à compléter) |
| Pare-feux | pfSense CE 2.6.0-RELEASE amd64 |
| PC1, PC2 | Debian 12 (à compléter), sans interface graphique |
| Outils de test | tcpdump, iperf3, nmap, netcat, curl (versions à compléter) |

## Avancement

- [ ] Phase 1 : machines virtuelles et réseau
- [ ] Phase 2 : configuration pfSense et PCs
- [ ] Phase 3 : ping PC1 vers PC2 sans VPN
- [ ] Phase 4 : théorie SAD, SPD, choix IKE
- [ ] Phase 5 : tunnel IPsec et règles de pare-feu
- [ ] Phase 6 : SAD et tests de validation
- [ ] Phase 7 : vidéo et PDF final

## Documentation

Voir le dossier `docs/` (une page par phase) et `captures/` (captures d'écran numérotées).
