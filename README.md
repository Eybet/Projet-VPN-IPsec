# Projet VPN IPsec (pfSense) : ECE B2-Cyber 2026/2027

Auteur : Azzouz Khalil Mohamed

Tunnel IPsec ESP en mode tunnel (IKEv2, clé partagée PSK) entre deux pare-feux pfSense (PFA et PFB), qui relie deux LAN : 172.16.1.0/24 et 172.16.2.0/24.

## Maquette

```
PC1 (172.16.1.10) -- LAN_A -- [PFA 172.16.1.1 | 192.2.0.1] ==== tunnel IPsec ==== [PFB 192.2.0.2 | 172.16.2.1] -- LAN_B -- PC2 (172.16.2.10)
                                         réseau PFA_PFB : 192.2.0.0/24
```

## Plan d'adressage

<table>
<tr><th>Machine</th><th>Carte VirtualBox</th><th>Réseau</th><th>IP</th></tr>
<tr><td rowspan="4">PFA</td><td>1 NAT (em0, WAN)</td><td>NAT</td><td>DHCP</td></tr>
<tr><td>2 Host-only (em1, LAN)</td><td>administration</td><td>192.168.56.11/24</td></tr>
<tr><td>3 Interne PFA_PFB (em2, TUNNEL)</td><td>tunnel</td><td>192.2.0.1/24</td></tr>
<tr><td>4 Interne LAN_A (em3)</td><td>LAN A</td><td>172.16.1.1/24</td></tr>
<tr><td rowspan="4">PFB</td><td>1 NAT (em0, WAN)</td><td>NAT</td><td>DHCP</td></tr>
<tr><td>2 Host-only (em1, LAN)</td><td>administration</td><td>192.168.56.12/24</td></tr>
<tr><td>3 Interne PFA_PFB (em2, TUNNEL)</td><td>tunnel</td><td>192.2.0.2/24</td></tr>
<tr><td>4 Interne LAN_B (em3)</td><td>LAN B</td><td>172.16.2.1/24</td></tr>
<tr><td rowspan="2">PC1</td><td>1 Interne LAN_A</td><td>LAN A</td><td>172.16.1.10/24, passerelle 172.16.1.1</td></tr>
<tr><td>2 Host-only</td><td>administration</td><td>192.168.56.21/24</td></tr>
<tr><td rowspan="2">PC2</td><td>1 Interne LAN_B</td><td>LAN B</td><td>172.16.2.10/24, passerelle 172.16.2.1</td></tr>
<tr><td>2 Host-only</td><td>administration</td><td>192.168.56.22/24</td></tr>
</table>

## Versions des systèmes et logiciels

| Élément | Version |
|---|---|
| Hyperviseur | VirtualBox (à compléter, voir Aide > À propos) |
| Pare-feux | pfSense CE 2.6.0-RELEASE amd64 |
| PC1, PC2 | Debian 13.8, sans interface graphique |
| Outils de test | tcpdump, iperf3, nmap, netcat, curl (versions à compléter) |

## Avancement

- [x] Phase 1 : machines virtuelles et réseau
- [x] Phase 2 : configuration pfSense et PCs
- [x] Phase 3 : ping PC1 vers PC2 sans VPN
- [ ] Phase 4 : théorie SAD, SPD, choix IKE
- [x] Phase 5 : tunnel IPsec et règles de pare-feu
- [x] Phase 6 : SAD et tests de validation
- [ ] Phase 7 : vidéo et PDF final

## Documentation

Voir le dossier `docs/` (une page par phase) et `captures/` (captures d'écran numérotées).
