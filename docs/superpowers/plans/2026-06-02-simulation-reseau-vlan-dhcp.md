# Simulation Reseau VLAN DHCP Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Creer un depot documentaire complet pour une simulation reseau VLAN, DHCP et DNS.

**Architecture:** Le projet est organise par responsabilite : documentation dans `docs/`, configurations Cisco dans `configs/`, captures dans `captures/`, et simulation Packet Tracer dans `packet-tracer/`. Les fichiers restent courts et lisibles pour faciliter la presentation GitHub.

**Tech Stack:** Markdown, configurations Cisco IOS, Git, GitHub.

---

### Task 1: Structure du depot

**Files:**
- Create: `README.md`
- Create: `.gitignore`
- Create: `captures/README.md`
- Create: `packet-tracer/README.md`

- [x] **Step 1: Creer les fichiers de base**

Creer un README qui presente le projet, une structure de depot claire, un `.gitignore`, et deux fichiers README pour les dossiers de livrables.

- [x] **Step 2: Verifier la lisibilite**

Run: `Get-ChildItem -Recurse`
Expected: les fichiers de base sont presents.

### Task 2: Documentation technique

**Files:**
- Create: `docs/plan-adressage-ip.md`
- Create: `docs/procedure-packet-tracer.md`
- Create: `docs/tests-validation.md`
- Create: `docs/rapport.md`

- [x] **Step 1: Documenter le plan IP**

Decrire les VLAN 10, 20 et 30 avec reseaux, passerelles et plages DHCP.

- [x] **Step 2: Documenter la procedure Packet Tracer**

Decrire la topologie, le cablage, la configuration du switch, la configuration du routeur, la configuration du serveur et la sauvegarde du fichier `.pkt`.

- [x] **Step 3: Documenter les tests**

Lister les commandes `ipconfig`, `ping`, `show vlan brief` et `show interfaces trunk`.

- [x] **Step 4: Rediger le mini rapport**

Creer un rapport en sections avec emplacements de captures.

### Task 3: Configurations reseau

**Files:**
- Create: `configs/routeur-r1.txt`
- Create: `configs/switch-s1.txt`
- Create: `configs/serveur-dhcp-dns.md`

- [x] **Step 1: Ecrire la configuration routeur**

Configurer les sous-interfaces 802.1Q et les pools DHCP.

- [x] **Step 2: Ecrire la configuration switch**

Configurer les VLAN, les ports d'acces et le trunk.

- [x] **Step 3: Ecrire la configuration DNS**

Documenter l'adresse du serveur et les enregistrements DNS internes.

### Task 4: Git et publication

**Files:**
- Modify: depot Git local

- [ ] **Step 1: Initialiser Git**

Run: `git init`
Expected: depot Git cree dans `simulation-reseau-vlan-dhcp`.

- [ ] **Step 2: Faire le premier commit**

Run: `git add .` puis `git commit -m "Initial network simulation project"`
Expected: commit initial cree.

- [ ] **Step 3: Publier sur GitHub**

Run: `gh repo create simulation-reseau-vlan-dhcp --public --source . --remote origin --push`
Expected: depot GitHub public cree et branche poussee.

Si `gh` est indisponible, installer GitHub CLI ou fournir un depot distant GitHub existant.
