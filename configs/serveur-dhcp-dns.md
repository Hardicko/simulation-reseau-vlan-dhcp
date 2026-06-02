# Configuration du serveur DNS

Le DHCP est fourni par le routeur R1. Le serveur du VLAN 30 est utilise pour le DNS interne.

## Adresse IP du serveur

Dans Packet Tracer, ouvrir le serveur puis `Desktop > IP Configuration`.

| Parametre | Valeur |
| --- | --- |
| IP Address | `192.168.30.10` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.30.1` |
| DNS Server | `192.168.30.10` |

## Service DNS

Dans Packet Tracer, ouvrir `Services > DNS`, puis activer le service DNS.

Ajouter les enregistrements suivants :

| Nom | Type | Adresse |
| --- | --- | --- |
| `intranet.local` | A | `192.168.30.10` |
| `serveur.local` | A | `192.168.30.10` |

## Verification

Depuis un poste client :

```text
ping 192.168.30.10
ping intranet.local
```

Les deux commandes doivent repondre.
