# LimoilouTech – Réseau d'entreprise redondant (Cisco)

Conception, prototypage et déploiement d'un réseau de siège social redondant : **VLSM, VLAN/VTP, EtherChannel (LACP et PAgP), Rapid PVST+, HSRP, routes statiques flottantes, IP SLA et DHCP relayé**.
Projet de fin de session du cours *Architecture réseau II* (420-FBL-LI), AEC Administration et sécurité des réseaux, Cégep Limoilou (automne 2026), réalisé en équipe de deux.

![Diagramme en couches](docs/diagramme-couches.png)

## En bref

| | |
|---|---|
| **Équipements** | 3 routeurs Cisco 2911 / ISR (R-FAI, R1, R2), 3 commutateurs Catalyst 2960 (S1, S2, S3), serveur DHCP, 2 postes |
| **Démarche** | Prototype dans Cisco Packet Tracer, puis déploiement sur le matériel physique du laboratoire et démonstration |
| **Résultat** | Les 4 pannes provoquées ont été absorbées automatiquement, avec 0 à 3 paquets perdus ; une limite de conception a été identifiée et documentée |
| **Livrables** | Rapport de déploiement (~100 pages), configurations, 30 tests de validation, tests de basculement, analyse de trames |

## Architecture

- **Fournisseur simulé (R-FAI)** : Loopback0 `203.0.113.1/24` joue le rôle d'Internet. Il joint tout le siège par **une seule route récapitulative** `172.20.8.0/22`, principale par R1 et flottante (distance 10) par R2.
- **Passerelles (R1, R2)** : routage inter-VLAN en *router-on-a-stick*, une passerelle virtuelle **HSRP v2** par VLAN. R1 est actif pour les VLAN 10, 30 et 99, R2 pour les VLAN 20 et 40 : les deux routeurs travaillent en même temps.
- **Distribution (S1, S2)** : S1 est serveur VTP et **racine STP** des VLAN de R1, S2 racine de ceux de R2 (le chemin de couche 2 est aligné sur la passerelle active). Ils sont reliés par **Po1 (LACP)**.
- **Accès (S3)** : postes et serveur DHCP. S3 est relié à S1 par **Po2 (PAgP)** et à S2 par un lien simple, bloqué ou actif selon le VLAN.

### Plan d'adressage (bloc 172.20.8.0/22, VLSM)

| VLAN | Nom | Hôtes requis | Réseau | Passerelle (VIP HSRP) | Racine STP / routeur actif |
|---|---|---|---|---|---|
| 10 | EMPLOYES | 300 | 172.20.8.0/23 | 172.20.9.254 | S1 / R1 |
| 20 | ADMIN | 120 | 172.20.10.0/25 | 172.20.10.126 | S2 / R2 |
| 40 | INVITES | 100 | 172.20.10.128/25 | 172.20.10.254 | S2 / R2 |
| 30 | SERVEURS | 20 | 172.20.11.0/27 | 172.20.11.30 | S1 / R1 |
| 99 | GESTION | 10 | 172.20.11.32/28 | 172.20.11.46 | S1 / R1 |
| 666 | PARKING | – | aucune adresse | – | ports inutilisés, désactivés |
| 999 | NATIF | – | aucune adresse | – | VLAN natif des trunks |

Les sous-réseaux sont attribués du plus grand au plus petit : ils restent contigus et laissent `172.20.11.48 – 172.20.11.255` libres pour la croissance, sans toucher la route du fournisseur.

## Sécurité et bonnes pratiques appliquées

- Administration **SSH v2 uniquement** (compte local, Telnet refusé), `enable secret`, chiffrement des mots de passe, bannière légale.
- **VLAN natif inutilisé (999)** et exclu des trunks, `switchport nonegotiate` (pas de DTP), VLAN 1 neutralisé : protection contre le saut de VLAN.
- Ports d'accès : **PortFast, BPDU Guard, sécurité des ports** (2 adresses MAC au plus, *sticky*, mode *restrict*).
- Ports inutilisés dans un **VLAN « parking »** et désactivés.
- **VTP** avec mot de passe, un seul serveur, remise à zéro de la révision (`vlan.dat`) avant chaque montage.

## Tests de basculement (ping continu de PC-A vers 203.0.113.1)

| Panne provoquée | Paquets perdus | Ce qui a pris le relais |
|---|---|---|
| Extinction de R1 | 3 | R2 devient actif HSRP pour tous les VLAN ; R1 reprend la main à son retour (*preempt*) |
| Perte d'un câble de Po1 | 1 sur 251 | L'EtherChannel continue sur le câble restant, sans recalcul STP |
| Perte des deux câbles de Po2 | 0 sur 118 | RSTP : le port alternatif de S3 devient port racine immédiatement |
| Coupure du lien FAI de R1 | 2 sur 278 | Routes flottantes (distance 10) sur R1 et sur R-FAI, trafic détourné par R2 |

Détails, captures et analyse : [tests/basculement.md](tests/basculement.md).

## Dépannage : problèmes rencontrés et résolus

- **Basculement incomplet à l'extinction de R1 sur le matériel physique** : la route du fournisseur vers R1 n'était pas retirée tant que son lien restait actif. Correction par un **suivi IP SLA** (`track`) lié à la route principale.
- **Matériel du labo différent du simulateur** (interfaces `G0/0/x` et `Gi1/0/x`, 28 ports, clé RSA de 2048 bits) : configurations adaptées et vérifiées par des commandes `show` avant le collage.
- **Interface WAN restée down/down** malgré `no shutdown` : diagnostic de couche 1 (câble, port de l'autre extrémité, type de port RJ45/SFP).
- **Comportements propres à Packet Tracer** (ports STP bloqués, HSRP instable après réouverture, compte SSH refusé sur un seul commutateur) : isolés en comparant la configuration aux sorties `show`, puis résolus.

## Limite identifiée et amélioration proposée

Si R1 perd **seulement** son lien vers le LAN, R2 prend bien le relais, mais le fournisseur continue d'envoyer le trafic de retour à R1, qui le renvoie vers le fournisseur : le paquet tourne en boucle jusqu'à l'expiration du TTL (démontré par [captures/13-limite-route-r-fai.png](captures/13-limite-route-r-fai.png) et [captures/14-limite-tracert.png](captures/14-limite-tracert.png)).
**Solution proposée** : faire suivre par IP SLA une adresse du LAN de R1 (et non son adresse WAN), ou, à terme, un routage dynamique (OSPF, BGP avec le fournisseur). Autres améliorations : NAT/PAT, second serveur DHCP, suivi du lien WAN par HSRP.

## Contenu du dépôt

```
docs/        diagramme en couches (PNG et draw.io modifiable)
tests/       tests de basculement détaillés
captures/    preuves : HSRP, EtherChannel, STP, routes flottantes, DHCP relayé, limite identifiée
```

Les configurations complètes des équipements ne sont pas publiées, avec l'accord de l'enseignant, afin que ce projet reste un exercice formateur pour les prochaines cohortes. Ce dépôt présente la conception, les tests et les résultats.

## Compétences démontrées

Conception d'adressage VLSM et récapitulation · VLAN, trunks 802.1Q et VTP · EtherChannel LACP/PAgP · Rapid PVST+ et choix des ponts racines · HSRP v2 et partage de charge · routage statique, routes flottantes et IP SLA · relais DHCP · durcissement des commutateurs · tests de basculement et analyse de trames (Wireshark / mode Simulation) · dépannage méthodique · documentation technique.

---
**Placide DZEUGANG** · [LinkedIn](https://www.linkedin.com/in/placide-dzeugang) · [Portfolio](https://dzplacide.github.io)
