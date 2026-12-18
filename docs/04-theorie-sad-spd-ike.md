# 04-theorie-sad-spd-ike

## Objectif

Répondre aux questions 2 et 3 du sujet avant de configurer le tunnel IPsec :
- Expliquer le rôle de la SAD et de la SPD dans IPsec.
- Choisir les éléments de sécurité des deux phases d'échange de clé IKE (algorithmes de chiffrement, d'intégrité, durée de vie, etc.).

## Étapes réalisées

### 1. Rôle de la SPD (Security Policy Database)

La SPD est la base de données des **politiques de sécurité**. Elle est consultée pour chaque paquet qui sort (ou qui entre) de la passerelle, avant même qu'IPsec n'agisse, pour décider quoi faire du trafic : le laisser passer en clair, le rejeter, ou le protéger par IPsec. C'est elle qui définit, pour chaque flux (en général identifié par les adresses IP source/destination, le protocole et le port), la règle à appliquer.

Dans ce projet, la SPD de PFA et de PFB doit être configurée pour dire : « tout le trafic entre le réseau 172.16.1.0/24 et le réseau 172.16.2.0/24 doit être protégé par IPsec (ESP, mode tunnel) », et rien d'autre ne doit pouvoir passer d'un réseau à l'autre sans cette protection (c'est l'exigence du point 6 du sujet).

### 2. Rôle de la SAD (Security Association Database)

La SAD est la base de données des **associations de sécurité (SA)** actives. Une SA, c'est l'ensemble concret des paramètres utilisés pour chiffrer/authentifier un flux particulier une fois que la négociation IKE a abouti : les clés de session, les algorithmes choisis, le SPI (Security Parameter Index, qui identifie la SA), la durée de vie restante, les compteurs de paquets, etc.

Alors que la SPD dit « ce trafic doit être protégé », la SAD contient les clés et paramètres qui servent réellement à le protéger. Une SA est unidirectionnelle (il en faut donc au moins deux par tunnel, une dans chaque sens) et est créée automatiquement par IKE au moment où un paquet correspond à une politique de la SPD qui demande une protection IPsec.

### 3. Lien entre les deux

Le fonctionnement est donc : paquet sortant → consultation de la SPD → si la politique dit "protéger", recherche d'une SA correspondante dans la SAD → si elle n'existe pas encore, IKE la négocie et la stocke dans la SAD → le paquet est chiffré/authentifié avec les paramètres de cette SA avant d'être envoyé.

### 4. Choix des éléments de sécurité IKE

Le sujet demande de choisir les paramètres des deux phases de l'échange de clé IKE. Dans pfSense, ces deux phases apparaissent sous les noms "Phase 1" (négociation du canal IKE lui-même) et "Phase 2" (négociation du tunnel IPsec qui protégera les données).

**Phase 1 (IKE SA, négociation du canal sécurisé IKE) :**
- Version du protocole : IKEv2 (plus moderne et plus simple qu'IKEv1).
- Méthode d'authentification : PSK (clé pré-partagée), comme demandé par le sujet.
- Algorithme de chiffrement : AES 256 bits.
- Algorithme d'intégrité (hash) : SHA-256.
- Groupe Diffie-Hellman : Groupe 14 (2048 bits), pour l'échange de clé.
- Durée de vie (lifetime) : 28800 secondes (8 heures).

**Phase 2 (IPsec SA, négociation du tunnel qui protège le trafic) :**
- Protocole : ESP (Encapsulating Security Payload), en mode tunnel (toute l'IP d'origine est encapsulée, ce qui cache aussi les adresses des réseaux internes).
- Algorithme de chiffrement : AES 256 bits.
- Algorithme d'intégrité : SHA-256.
- PFS (Perfect Forward Secrecy) : activé, groupe Diffie-Hellman 14 (une nouvelle clé est recalculée à chaque renégociation, indépendamment des clés précédentes).
- Durée de vie (lifetime) : 3600 secondes (1 heure), plus courte que la phase 1 pour renouveler les clés de session plus souvent.

Ces mêmes paramètres doivent être identiques des deux côtés (PFA et PFB), sinon la négociation IKE échoue.

## Captures

Aucune capture requise pour cette phase (réponses théoriques uniquement).

## Problèmes rencontrés et solutions

Aucun, phase purement documentaire.
