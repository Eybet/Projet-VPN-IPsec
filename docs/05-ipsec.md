# 05-ipsec

## Objectif

Configurer le tunnel IPsec ESP en mode tunnel, avec authentification par clé pré-partagée (PSK), entre PFA et PFB, selon les paramètres choisis en Phase 4. Puis s'assurer qu'aucun trafic ne peut passer entre les deux réseaux sans passer par ce tunnel (exigence du sujet : "N'accepter de forwarder un paquet entre les deux réseaux que s'il est protégé par IPsec").

## Étapes réalisées

1. Création de la Phase 1 (IKE) sur PFA : interface TUNNEL, Remote Gateway 192.2.0.2, IKEv2, Mutual PSK, AES 256, SHA256, DH 14, lifetime 28800.
2. Création de la Phase 2 (IPsec SA) sur PFA : mode tunnel, Local Network 172.16.1.0/24, Remote Network 172.16.2.0/24, ESP, AES 256, SHA256, PFS DH 14, lifetime 3600.
3. Même configuration en miroir sur PFB : Remote Gateway 192.2.0.1, Local Network 172.16.2.0/24, Remote Network 172.16.1.0/24, même clé PSK, mêmes algorithmes.
4. Activation d'IPsec (VPN → IPsec → Enable IPsec) sur les deux pare-feux.
5. Ajout d'une règle Pass Any/Any sur l'onglet Firewall → Rules → IPsec, sur PFA et PFB, pour autoriser le trafic déchiffré sortant du tunnel.
6. Vérification du tunnel : Status → IPsec sur PFA et PFB, les deux Phase 1 affichent "Established", avec les SA (SPI) visibles.
7. Test de connectivité PC1 → PC2 (172.16.2.10) : premier ping avec 1 paquet perdu (le temps que l'IKE négocie la SA), puis 0% de perte.
8. Durcissement conformément au sujet : suppression des routes statiques ajoutées en Phase 3 (172.16.2.0/24 via GW_PFB sur PFA, 172.16.1.0/24 via GW_PFA sur PFB), qui permettaient au trafic de passer en clair en contournant IPsec.
9. Restriction de la règle sur l'interface TUNNEL (PFA et PFB) : au lieu d'un Any/Any, la règle n'autorise plus que le trafic à destination de l'IP TUNNEL du pare-feu distant (nécessaire à IKE/ESP), ce qui empêche tout trafic brut d'être forwardé directement entre LAN_A et LAN_B sans passer par le tunnel IPsec.
10. Nouveau test de ping après durcissement : toujours 0% de perte, confirmant que le trafic passe désormais uniquement par le tunnel chiffré.

## Captures

- `captures/phase5-ipsec/01-pfa-tunnel-p1-p2.png` : configuration P1/P2 sur PFA
- `captures/phase5-ipsec/02-pfb-tunnel-p1-p2.png` : configuration P1/P2 sur PFB
- `captures/phase5-ipsec/03-pfa-status-ipsec-established.png` : Status IPsec PFA, tunnel établi
- `captures/phase5-ipsec/04-pfb-status-ipsec-established.png` : Status IPsec PFB, tunnel établi
- `captures/phase5-ipsec/05-ping-pc1-pc2-via-tunnel-ok.png` : ping PC1 → PC2 réussi via le tunnel

## Problèmes rencontrés et solutions

- **P2 de PFA avec deux algorithmes de chiffrement cochés (AES 256 et AES128-GCM)** : incohérent avec la configuration documentée en Phase 4 et avec PFB (qui n'avait que AES 256). Corrigé en décochant AES128-GCM pour ne garder que AES 256 bits des deux côtés.
- **Premier ping après activation du tunnel avec 1 paquet perdu sur 3** : normal, le premier paquet déclenche la négociation IKE (établissement de la Phase 1 puis de la Phase 2), ce qui prend un court instant. Les pings suivants passent sans perte une fois la SA établie.
- **Risque de fuite de la clé PSK dans les captures** : la page d'édition de la Phase 1 affiche la clé PSK en clair (champ non masqué). Attention à ne jamais capturer/publier cette page ; seules les vues "liste" (tableau IPsec Tunnels) et "Status" ont été utilisées pour les captures, qui n'exposent pas la clé.
