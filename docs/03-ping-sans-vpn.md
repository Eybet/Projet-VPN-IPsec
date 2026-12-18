# 03-ping-sans-vpn

## Objectif

Vérifier que le routage IP fonctionne entre les deux réseaux (LAN_A et LAN_B) à travers les deux pare-feux PFA et PFB, sans chiffrement, avant de mettre en place le tunnel IPsec. Le sujet impose de valider cette connectivité de base en premier.

4 tests de ping successifs depuis PC1 (172.16.1.10) :
1. 172.16.1.1 (interface LAN_A de PFA, sa propre passerelle)
2. 192.2.0.2 (interface TUNNEL de PFB, à travers le lien PFA-PFB)
3. 172.16.2.1 (interface LAN_B de PFB, à travers tout le chemin)
4. 172.16.2.10 (PC2, le test final de bout en bout)

## Étapes réalisées

1. Ajout de règles de pare-feu (Firewall → Rules) Pass / IPv4 / Any / Any / Any sur les interfaces LAN_A et TUNNEL de PFA, et LAN_B et TUNNEL de PFB, puis Apply Changes (pfSense bloque tout par défaut sur une interface OPT qui vient d'être activée, contrairement à LAN).
2. Ajout des routes statiques : sur PFA, 172.16.2.0/24 via une passerelle custom GW_PFB (192.2.0.2 par TUNNEL) ; sur PFB, 172.16.1.0/24 via GW_PFA (192.2.0.1 par TUNNEL).
3. Test 1 : ping 172.16.1.1 depuis PC1 : OK.
4. Test 2 : ping 192.2.0.2 depuis PC1 : échec au début, résolu après redémarrage de PFB.
5. Test 3 : ping 172.16.2.1 depuis PC1 : échec au début, résolu après redémarrage de PFA.
6. Test 4 : ping 172.16.2.10 (PC2) depuis PC1 : échec persistant malgré les étapes précédentes. Diagnostic détaillé ci-dessous.
7. Correction de la route par défaut sur PC1 et PC2 (suppression du flag `onlink`).
8. Les 4 tests relancés avec succès, 0% de perte.

## Captures

- `captures/phase3-ping-sans-vpn/00-ping-172.16.2.10-premier-essai.png` : premier essai du test 4, avant la correction du routage (échec)
- `captures/phase3-ping-sans-vpn/01-ping-172.16.1.1-ok.png` : test 1 réussi
- `captures/phase3-ping-sans-vpn/02-ping-192.2.0.2-tunnel-ok.png` : test 2 réussi
- `captures/phase3-ping-sans-vpn/03-ping-172.16.2.1-ok.png` : test 3 réussi
- `captures/phase3-ping-sans-vpn/04-ping-172.16.2.10-ok.png` : test 4 réussi (connectivité complète PC1 vers PC2)

## Problèmes rencontrés et solutions

- **Ping 172.16.1.1 (PFA, son interface LAN_A) impossible depuis PC1** : aucune règle de pare-feu sur LAN_A ni sur TUNNEL. Solution : ajout de règles Pass Any/Any sur ces interfaces, puis clic sur Apply Changes (le simple ajout de la règle sans Apply Changes ne suffit pas, le trafic restait bloqué par la règle de deny par défaut).
- **Ping 192.2.0.2 (interface TUNNEL de PFB) échouait avec des réponses "Destination Host Unreachable"** : la capture de paquets montrait que PC1 essayait de résoudre l'adresse MAC de 192.2.0.2 directement au lieu de passer par sa passerelle. Résolu après un redémarrage complet de PFB.
- **Ping 172.16.2.1 (interface LAN_B de PFB) échouait** : même type de blocage. Résolu après un redémarrage complet de PFA.
- **Ping 172.16.2.10 (PC2) échouait alors que les 3 tests précédents fonctionnaient** : les captures de paquets ont montré que la requête ICMP de PC1 arrivait bien jusqu'à l'interface TUNNEL de PFB, mais n'était jamais transmise vers LAN_B, et surtout PC2 ne renvoyait jamais de réponse. Cause réelle : la route par défaut de PC1 et de PC2 (`/etc/network/interfaces`, option `gateway`) était installée avec le flag `onlink`, ce qui poussait le noyau Linux à essayer de résoudre en ARP l'adresse IP distante directement au lieu de passer par la passerelle. Solution : suppression de la route par défaut et recréation sans le flag `onlink` (`ip route del default` puis `ip route add default via <passerelle>`) sur PC1 et sur PC2.
- **Constat général** : sur pfSense, après une modification de règles ou de routes, un simple "Apply Changes" n'a pas toujours suffi à faire fonctionner correctement le trafic ICMP transitant par le pare-feu lui-même ; un redémarrage complet de la machine a été nécessaire à deux reprises (PFB puis PFA).
