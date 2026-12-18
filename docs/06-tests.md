# 06-tests

## Objectif

Valider le bon fonctionnement du tunnel IPsec selon les critères du sujet :
- le trafic passe entre PC1 et PC2 pour différents protocoles ;
- idem dans l'autre sens ;
- le trafic passe bien dans le VPN et non en direct (chiffré) ;
- le trafic est bien stoppé quand on stoppe le VPN.

## Étapes réalisées

1. Test ICMP (ping) PC1 → PC2 : OK, 0% de perte (voir Phase 5).
2. Test TCP via netcat, PC1 → PC2 : serveur `nc -l -p 5000` sur PC2, envoi `echo "test depuis PC1" | nc 172.16.2.10 5000` depuis PC1. Message bien reçu sur PC2.
3. Test TCP via netcat, PC2 → PC1 (sens inverse) : serveur `nc -l -p 5000` sur PC1, envoi `echo "test depuis PC2" | nc 172.16.1.10 5000` depuis PC2. Message bien reçu sur PC1.
4. Vérification que le trafic passe chiffré dans le tunnel : capture de paquets sur l'interface TUNNEL de PFA pendant un ping PC1 → PC2. Les paquets apparaissent comme `IP 192.2.0.1 > 192.2.0.2: ESP(spi=...,seq=...)`, donc chiffrés en ESP entre les deux passerelles, et non comme de l'ICMP en clair entre 172.16.1.10 et 172.16.2.10 (contrairement à la capture équivalente faite en Phase 3 sans VPN).
5. Test d'arrêt du VPN (désactivation de la Phase 1 sur PFA, nouveau ping, réactivation) : non réalisé faute de temps.

## Captures

- `captures/phase6-tests/01-nc-pc1-vers-pc2-envoi.png` : commande d'envoi sur PC1
- `captures/phase6-tests/02-nc-pc2-recoit-pc1.png` : réception du message sur PC2
- `captures/phase6-tests/03-nc-pc2-vers-pc1-envoi.png` : commande d'envoi sur PC2 (sens inverse)
- `captures/phase6-tests/04-nc-pc1-recoit-pc2.png` : réception du message sur PC1
- `captures/phase6-tests/05-capture-esp-tunnel.png` : capture de paquets sur TUNNEL montrant le trafic chiffré en ESP

## Problèmes rencontrés et solutions

- **Premières captures de paquets sur l'interface TUNNEL ne montrant que du trafic ICMP en clair entre 192.2.0.1 et 192.2.0.2** : il s'agissait du trafic `dpinger`, le service interne de pfSense qui surveille l'état de la passerelle, sans rapport avec le test. Il fallait lancer la capture puis déclencher le ping PC1 → PC2 pendant que la capture tournait pour voir apparaître les vrais paquets ESP correspondant au test.
- **Test d'arrêt/reprise du VPN non effectué** : faute de temps avant la deadline, ce test (qui aurait confirmé qu'aucun trafic ne passe quand le tunnel est désactivé) n'a pas été réalisé. À refaire si le temps le permet.
