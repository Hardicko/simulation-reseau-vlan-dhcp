# simulation-reseau-vlan-dhcp

Projet simple de simulation reseau pour une Licence 3 Reseaux.

## Objectif

Ce projet documente une petite infrastructure d'entreprise simulee avec Cisco Packet Tracer. Il met en place :

- une segmentation en VLAN ;
- un plan d'adressage IPv4 ;
- un routage inter-VLAN ;
- un service DHCP par VLAN ;
- un service DNS interne ;
- une procedure de test avec captures.

## Scenario

Une petite entreprise souhaite separer son reseau en trois services :

| VLAN | Service | Reseau | Passerelle |
| --- | --- | --- | --- |
| 10 | Administration | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Etudiants | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Serveurs | 192.168.30.0/24 | 192.168.30.1 |

Le routeur assure le routage inter-VLAN avec la methode router-on-a-stick. Le switch gere les VLAN et le lien trunk vers le routeur. Le serveur du VLAN 30 fournit le DNS interne.

## Structure du depot

```text
simulation-reseau-vlan-dhcp/
  README.md
  configs/
    routeur-r1.txt
    switch-s1.txt
    serveur-dhcp-dns.md
  docs/
    plan-adressage-ip.md
    procedure-packet-tracer.md
    rapport.md
    tests-validation.md
  packet-tracer/
    README.md
  captures/
    README.md
```

## Materiel simule

- 1 routeur Cisco 2911 ou equivalent ;
- 1 switch Cisco 2960 ;
- 1 serveur ;
- 4 postes clients ;
- cables Ethernet droits.

## Competences mises en avant

- Conception d'un plan d'adressage IP ;
- configuration VLAN sur switch ;
- configuration trunk 802.1Q ;
- configuration DHCP ;
- configuration DNS ;
- verification avec ping, ipconfig et resolution DNS ;
- redaction d'un mini rapport technique.

## Comment utiliser le projet

1. Ouvrir Cisco Packet Tracer.
2. Reproduire la topologie decrite dans `docs/procedure-packet-tracer.md`.
3. Appliquer les configurations dans `configs/`.
4. Realiser les tests dans `docs/tests-validation.md`.
5. Ajouter les captures dans `captures/`.
6. Completer le fichier Packet Tracer dans `packet-tracer/`.

## Resultat attendu

Chaque poste recoit une adresse IP automatiquement via DHCP, peut joindre sa passerelle, peut joindre le serveur DNS, et peut resoudre le nom interne `intranet.local`.
