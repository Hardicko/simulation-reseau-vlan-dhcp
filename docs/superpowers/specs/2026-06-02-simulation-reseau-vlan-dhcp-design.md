# Design - simulation-reseau-vlan-dhcp

## Objectif

Creer un depot GitHub presentable pour un mini projet de Licence 3 Reseaux autour d'une simulation Cisco Packet Tracer avec VLAN, DHCP, DNS, plan d'adressage IP, rapport et emplacements de captures.

## Approche retenue

Le projet est documentaire et reproductible. Il ne genere pas automatiquement un fichier `.pkt`, car Cisco Packet Tracer est une application graphique. A la place, le depot fournit les configurations, la procedure de creation et le mini rapport.

## Livrables

- `README.md` presente le projet et les competences.
- `docs/plan-adressage-ip.md` documente les VLAN, sous-reseaux, passerelles et plages DHCP.
- `docs/procedure-packet-tracer.md` guide la creation de la simulation.
- `docs/tests-validation.md` liste les tests attendus.
- `docs/rapport.md` sert de mini rapport avec emplacements de captures.
- `configs/routeur-r1.txt` contient la configuration du routeur.
- `configs/switch-s1.txt` contient la configuration du switch.
- `configs/serveur-dhcp-dns.md` explique la configuration DNS.
- `captures/README.md` indique les captures a produire.
- `packet-tracer/README.md` indique ou placer le fichier `.pkt`.

## Validation

La validation consiste a relire la structure, verifier que chaque VLAN est coherent entre les documents et les configurations, puis initialiser un depot Git local pret a publier sur GitHub.
