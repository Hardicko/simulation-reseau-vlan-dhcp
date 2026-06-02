# Tests de validation

## Test 1 - Attribution DHCP

Sur chaque PC, ouvrir `Desktop > Command Prompt` puis executer :

```text
ipconfig
```

Resultat attendu :

| Poste | VLAN | Adresse attendue |
| --- | --- | --- |
| PC-ADMIN-1 | 10 | `192.168.10.x` |
| PC-ADMIN-2 | 10 | `192.168.10.x` |
| PC-ETUD-1 | 20 | `192.168.20.x` |
| PC-ETUD-2 | 20 | `192.168.20.x` |

Si un poste affiche `0.0.0.0`, repasser dans `Desktop > IP Configuration`, choisir `DHCP`, puis verifier le cablage et le VLAN du port switch.

## Test 2 - Connectivite avec la passerelle

Depuis PC-ADMIN-1 :

```text
ping 192.168.10.1
```

Depuis PC-ETUD-1 :

```text
ping 192.168.20.1
```

Resultat attendu : les pings repondent.

## Test 3 - Routage inter-VLAN

Depuis PC-ADMIN-1 :

```text
ping 192.168.20.21
ping 192.168.30.10
```

Resultat attendu : les pings repondent lorsque les machines sont allumees et que les adresses correspondent aux postes actifs.

## Test 4 - Resolution DNS

Depuis un PC client :

```text
ping intranet.local
```

Resultat attendu : le nom `intranet.local` est resolu vers `192.168.30.10`.

## Test 5 - Verification switch

Sur S1 :

```text
show vlan brief
show interfaces trunk
```

Resultat attendu :

- les ports F0/1 et F0/2 sont dans le VLAN 10 ;
- les ports F0/3 et F0/4 sont dans le VLAN 20 ;
- le port F0/5 est dans le VLAN 30 ;
- G0/1 est en trunk et autorise les VLAN 10, 20 et 30.
