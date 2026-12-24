# Dépannage Avancé d'EIGRP sous GNS3

Ce dépôt présente la résolution complète d'un laboratoire de dépannage (*troubleshooting*) sur le protocole de routage dynamique **EIGRP**, réalisé sous **GNS3** avec des routeurs **Cisco 3725** (modules séries `NM-4T`) et des postes clients **VPCS**.

![Topologie EIGRP](images/topology_eigrp.png)

## Objectifs du laboratoire
* Diagnostiquer et rétablir les relations de voisinage EIGRP rompues entre trois routeurs (`R1`, `R2`, `R3`).
* Sécuriser le plan de contrôle via l'authentification **MD5**.
* Optimiser la bande passante et la convergence sur des liaisons séries lentes (`128 Kb/s`).
* Remplacer le résumé automatique (`auto-summary`) par un résumé manuel CIDR (`/21`).
* Diffuser une route statique par défaut vers Internet dans le domaine de routage.

## Plan d'adressage

| Équipement | Interface GNS3 | Adresse IPv4 / Masque | Rôle |
| :--- | :--- | :--- | :--- |
| **R1** | `FastEthernet0/0` | `192.168.1.1 /24` | Passerelle LAN PC-A |
| **R1** | `Serial1/0` / `Serial1/1` | `192.168.12.1 /30` \| `192.168.13.1 /30` | Liaisons séries vers R2 et R3 |
| **R1** | `Loopback1` à `4` | `172.16.11.1` à `.14.1 /24` | Réseaux de succursales (résumés en `172.16.8.0/21`) |
| **R2** | `FastEthernet0/0` | `192.168.2.1 /24` | Passerelle LAN PC-B |
| **R2** | `Serial1/0` / `Serial1/1` | `192.168.12.2 /30` \| `192.168.23.1 /30` | Liaisons séries vers R1 et R3 |
| **R2** | `Loopback0` | `209.165.200.225 /30` | Simulation accès Internet (ISP) |
| **R3** | `FastEthernet0/0` | `192.168.3.1 /24` | Passerelle LAN PC-C |
| **R3** | `Serial1/0` / `Serial1/1` | `192.168.13.2 /30` \| `192.168.23.2 /30` | Liaisons séries vers R1 et R2 |
| **R3** | `Loopback3` à `6` | `172.16.33.1` à `.36.1 /24` | Réseaux de succursales (résumés en `172.16.32.0/21`) |

## 1. Phase de diagnostic (Avant correction)

À l'état initial, aucune relation de voisinage EIGRP ne s'établit entre les trois routeurs (`R1`, `R2` et `R3`), ce qui isole complètement chaque réseau local :

* **Absence d'adjacence sur R1, R2 et R3 (`show ip eigrp neighbors`) :**

![Voisins R1 avant](images/r1_neighbors_before.png)
![Voisins R2 avant](images/r2_neighbors_before.png)
![Voisins R3 avant](images/r3_neighbors_before.png)

* **Échec de connectivité depuis PC-A (`Destination host unreachable`) :**

![Ping avant correction](images/ping_before.png)

## 2. Anomalies diagnostiquées et corrections

### Routeur R1
* **Anomalies :** Mot de passe MD5 en minuscules (`cisco123` au lieu de `Cisco123`), commande `bandwidth 128` absente sur `S1/0`, timers Hello/Hold (`30/90`) absents sur `S1/1`, `auto-summary` activé et absence de résumé manuel `/21`.
* **Correction :**
```ios
key chain EIGRP-KEYS
 key 1
  key-string Cisco123
interface s1/0
 bandwidth 128
 ip summary-address eigrp 1 172.16.8.0 255.255.248.0
interface s1/1
 ip hello-interval eigrp 1 30
 ip hold-time eigrp 1 90
 ip summary-address eigrp 1 172.16.8.0 255.255.248.0
router eigrp 1
 no auto-summary
```

### Routeur R2
* **Anomalies :** Chaîne de clés `EIGRP-KEYS` non appliquée sur `S1/1`, `clock rate 128000` manquant côté DCE et absence de redistribution de la route par défaut vers EIGRP.
* **Correction :**
```ios
interface s1/1
 clock rate 128000
 ip authentication key-chain eigrp 1 EIGRP-KEYS
router eigrp 1
 redistribute static
```

### Routeur R3
* **Anomalies :** Nom de la `key-chain` en minuscules (`eigrp-keys` au lieu de `EIGRP-KEYS`) sur `S1/1`, limite de bande passante EIGRP à `40 %` manquante sur `S1/0` et `S1/1`, `auto-summary` activé et absence de résumé manuel `/21`.
* **Correction :**
```ios
interface s1/0
 ip bandwidth-percent eigrp 1 40
 ip summary-address eigrp 1 172.16.32.0 255.255.248.0
interface s1/1
 ip authentication key-chain eigrp 1 EIGRP-KEYS
 ip bandwidth-percent eigrp 1 40
 ip summary-address eigrp 1 172.16.32.0 255.255.248.0
router eigrp 1
 no auto-summary
```

## 3. Vérification et preuves (Après correction)

* **Adjacences EIGRP rétablies sur R1, R2 et R3 (`show ip eigrp neighbors`) :**

![Voisins R1 après](images/r1_neighbors_after.png)
![Voisins R2 après](images/r2_neighbors_after.png)
![Voisins R3 après](images/r3_neighbors_after.png)

* **Table de routage EIGRP avec résumés `/21` et route par défaut `D*EX` (`show ip route eigrp`) :**

![Table de routage R3](images/r3_routing_table.png)

* **Connectivité bout en bout validée par `ping` (`192.168.3.3` et `209.165.200.225`) :**

![Ping après correction](images/ping_after.png)

## Compétences acquises
* **Méthodologie de dépannage (*Troubleshooting*) :** Diagnostic structuré par couches (vérification physique des liaisons séries, contrôle des adjacences, analyse de la table de routage et tests de bout en bout).
* **Sécurisation du plan de contrôle (*Control Plane*) :** Déploiement et audit de l'authentification MD5 (`key-chain`) pour prévenir l'injection de fausses routes et le *Route Hijacking*.
* **Ingénierie et optimisation WAN :** Ajustement des temporisateurs Hello/Hold (`30/90`) et plafonnement de la bande passante EIGRP (`40 %`) sur des liaisons bas débit.
* **Calcul CIDR et stabilisation du routage :** Remplacement de l'agrégation automatique (`auto-summary`) par des résumés manuels `/21` et diffusion maîtrisée d'une route par défaut (`redistribute static`).


## Structure du dépôt
* `configs/` : Configurations finales sauvegardées (`R1_fixed.cfg`, `R2_fixed.cfg`, `R3_fixed.cfg`).
* `images/` : Topologie GNS3 et captures de validation avant/après correction.

