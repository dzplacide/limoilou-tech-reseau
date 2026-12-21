# Tests de basculement

Méthode : pendant chaque panne, un `ping -t 203.0.113.1` tourne sur PC-A (VLAN 10). On compte les paquets perdus, on capture la preuve, puis on rétablit et on vérifie le retour à la normale. Mesures faites dans le prototype Packet Tracer.

## 1. Extinction de R1 (HSRP)

- **Paquets perdus : 3.**
- R2 ne reçoit plus les hellos de R1 et passe de *Standby* à *Active* pour les groupes 10, 30 et 99 après le temps de maintien (10 s) ; il était déjà actif pour 20 et 40.
- Au retour de R1, *preempt* (priorité 150 contre 100) lui rend les groupes 10, 30 et 99.
- Preuves : [ping](../captures/02-panne-r1-ping.png) · [R2 actif partout](../captures/03-panne-r1-r2-active.png) · [retour de R1](../captures/04-retour-r1-preempt.png)

## 2. Perte d'un câble de Po1 (EtherChannel LACP)

- **Paquets perdus : 1 sur 251.**
- Fa0/3 passe à l'état D (down), Po1 reste (SU) avec Fa0/4 (P). STP ne voit aucun changement : Po1 reste un seul lien logique.
- Preuve : [show etherchannel summary](../captures/05-etherchannel-po1-un-lien.png)

## 3. Perte des deux câbles de Po2 (RSTP)

- **Paquets perdus : 0 sur 118** (un seul délai de 117 ms).
- S3 perd son port racine pour le VLAN 10 ; Fa0/4, port alternatif, devient aussitôt *Root FWD*. Le coût vers la racine passe de 12 à 31.
- Preuves : [show spanning-tree vlan 10](../captures/06-stp-perte-po2.png) · [ping](../captures/07-ping-perte-po2.png)

## 4. Coupure du lien FAI de R1 (routes flottantes)

- **Paquets perdus : 2 sur 278.**
- R1 installe sa route par défaut flottante `S* 0.0.0.0/0 [10/0] via 172.20.11.44` (R2) ; R-FAI installe `S 172.20.8.0/22 [10/0] via 198.51.100.6`. R1 reste actif HSRP : le trafic fait PC-A → R1 → R2 → R-FAI.
- Preuves : [route flottante sur R1](../captures/08-route-flottante-r1.png) · [route flottante sur R-FAI](../captures/09-route-flottante-r-fai.png)

## 5. Observation de HSRP et du relais DHCP

- Après l'extinction de R1, seuls les hellos de R2 circulent (priorité 100, même adresse virtuelle). La MAC virtuelle de la passerelle (`0000.0c9f.f00a` pour le groupe 10) ne change pas : les postes n'ont rien à réapprendre. Preuves : [hello de R2](../captures/11-hsrp-hello-r2.png) · [arp -a](../captures/12-arp-mac-virtuelle.png)
- Relais DHCP : R2 inscrit `172.20.10.124` dans le champ *giaddr* ; le serveur choisit ainsi le pool du VLAN 20. Preuve : [Discover relayé](../captures/10-dhcp-relais-giaddr.png)

## Interprétation

Les pannes absorbées par la couche 2 (EtherChannel, RSTP) sont quasi instantanées. Celles qui dépendent d'un temporisateur (temps de maintien HSRP, remplacement par les routes flottantes) coûtent quelques paquets, puis le service revient seul.
