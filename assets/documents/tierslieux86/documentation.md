# TiersLieux86 – Documentation technique du projet E6

[Dépôt du projet sur GitLab](https://gitlab.com/bts-sio-option-sisr/TiersLieux86-Infrastructure)

## Sommaire

- **Atelier 1 – Infrastructure de Chasseneuil**
  - [Mission 1 – Inventaire et maquette réseau](#atelier-1-mission-1)
  - [Mission 2 – Infrastructure Hyper-V et services Windows](#atelier-1-mission-2)
- **Atelier 2 – Accueil de ValorElec**
  - [Mission 1 – Intégration de ValorElec au domaine](#atelier-2-mission-1)
  - [Mission 2 – Serveur de fichiers iSCSI et étude DFS](#atelier-2-mission-2)
  - [Mission 3 – Sécurisation des partages](#atelier-2-mission-3)
  - [Mission 4 – Stratégies de groupe](#atelier-2-mission-4)

## Atelier 1 – Infrastructure de Chasseneuil

<a id="atelier-1-mission-1"></a>

### Mission 1 – Inventaire et maquette réseau

#### 1. Présentation du site TiersLieux86 — Chasseneuil

##### 1.1 Contexte

TiersLieux86 met à disposition des entreprises adhérentes et des particuliers des espaces de travail ainsi que des services informatiques mutualisés.

Le site de Chasseneuil est composé de deux bâtiments, A et B, comprenant chacun un rez-de-chaussée et deux étages.

Les étages accueillent les bureaux des entreprises adhérentes. Le rez-de-chaussée regroupe les salles de réunion, les espaces informatiques, les bureaux administratifs et la reprographie.

##### 1.2 Infrastructure informatique

Le site dispose d'une infrastructure réseau qui relie les équipements des deux bâtiments et fournit des services aux utilisateurs.

Elle comprend :

- Des commutateurs et des équipements de routage.
- Des liaisons fibre optique entre les baies de brassage.
- Des bornes Wi-Fi.
- Des serveurs internes et des services accessibles depuis l'extérieur.
- Un accès Internet mutualisé.

Les équipements réseau centraux et l'armoire des serveurs sont situés au rez-de-chaussée du bâtiment B.

##### 1.3 Organisation des réseaux

L'infrastructure distingue plusieurs réseaux :

- LAN Bureaux : postes de l'administration et adhérents individuels.
- LAN Serveurs : serveurs internes.
- DMZ : services accessibles depuis l'extérieur.
- Réseaux dédiés aux entreprises adhérentes.
- Réseaux dédiés aux événements et réunions.

Cette organisation répond aux besoins de connexion et d'accès aux services de chaque utilisateur.

---

#### 2. Présentation du projet

##### 2.1 Contexte

Ce document présente l'atelier 1 – mission 1 du projet TiersLieux86. L'ensemble de la documentation technique ainsi que le suivi du projet sont réalisés sur GitLab et accessibles publiquement à l'adresse suivante : [Consulter le dépôt GitLab - TiersLieux86-Infrastructure](https://gitlab.com/bts-sio-option-sisr/TiersLieux86-Infrastructure)

##### 2.2 Objectifs de la documentation

Cette documentation doit permettre :

- De comprendre l'organisation du projet.
- D'identifier les éléments nécessaires à la réalisation.
- De présenter l'architecture technique retenue.
- De décrire les procédures de configuration.
- De conserver les résultats des tests.

---

#### 3. Plateforme de gestion et organisation du travail

Les captures suivantes présentent le dépôt GitLab et le tableau de suivi des tâches.

_Figure 1 — Présentation du dépôt GitLab._

[Présentation du dépôt GitLab](https://gitlab.com/bts-sio-option-sisr/TiersLieux86-Infrastructure)

_Figure 2 — Suivi des tickets GitLab._

![Organisation des tickets](images/suivi-gitlab.png)

---

#### 4. Inventaire de l'infrastructure

##### 4.1 Objectif

L'inventaire identifie les équipements, les ressources et les logiciels nécessaires à la réalisation technique de l'atelier.

L'inventaire est également disponible dans le dépôt GitLab :

[Consulter l'inventaire matériel](https://gitlab.com/bts-sio-option-sisr/TiersLieux86-Infrastructure/-/blob/main/documentation/02-inventaire-materiel.md)

##### 4.2 Inventaire matériel

L'inventaire recense les équipements informatiques et réseau présents dans les deux bâtiments.

Il est organisé par bâtiment, étage et espace.

###### 4.2.1 Bâtiment A

###### Étages de bureaux

| Emplacement                  | Équipements et connectique                           |
| ---------------------------- | ---------------------------------------------------- |
| 1er étage                    | Bureaux équipés de 2 prises RJ45 par bureau          |
| 1er étage — Baie de brassage | 1 commutateur 24 ports RJ45 + 2 ports combo RJ45/SFP |
| 2e étage                     | Bureaux équipés de 2 prises RJ45 par bureau          |
| 2e étage — Baie de brassage  | 1 commutateur 24 ports RJ45 + 2 ports combo RJ45/SFP |

###### Infrastructure réseau

Chaque baie secondaire du bâtiment A regroupe 22 prises Ethernet :

- 20 prises pour les bureaux ;
- 1 prise pour la borne Wi-Fi ;
- 1 prise pour la salle de réunion.

Les baies secondaires sont reliées par fibre optique à la baie principale située au rez-de-chaussée du bâtiment B.

###### 4.2.2 Bâtiment B

###### Étages de bureaux

| Emplacement                  | Équipements et connectique                  |
| ---------------------------- | ------------------------------------------- |
| 1er étage                    | Bureaux équipés de 3 prises RJ45 par bureau |
| 1er étage — Baie de brassage | 2 commutateurs empilés                      |
| 2e étage                     | Bureaux équipés de 3 prises RJ45 par bureau |

###### Infrastructure réseau des étages

La baie de brassage située au 1er étage regroupe 64 prises Ethernet, soit 32 prises par étage :

- 30 prises pour les bureaux ;
- 1 prise pour la salle de réunion ;
- 1 prise pour la borne Wi-Fi.

Cette baie est reliée par fibre optique à la baie principale située au rez-de-chaussée.

###### 4.2.3 Rez-de-chaussée — Espaces mutualisés

###### Bâtiment A

| Espace                        | Équipements et connectique                         |
| ----------------------------- | -------------------------------------------------- |
| Salle de formation multimédia | 19 PC, 1 imprimante, 1 borne Wi-Fi, 23 prises RJ45 |
| Salle de réunion A            | 1 prise RJ45, vidéoprojecteur                      |
| Administration                | 12 prises RJ45 pour 4 bureaux                      |
| Reprographie                  | 4 prises RJ45                                      |
| Bureaux TiersLieux86          | —                                                  |

###### Bâtiment B

| Espace                           | Équipements et connectique                   |
| -------------------------------- | -------------------------------------------- |
| Salle informatique libre-service | 24 PC, 1 imprimante, 1 borne Wi-Fi           |
| Salle de convivialité            | —                                            |
| Salle de réunion B               | 1 prise RJ45, vidéoprojecteur, 1 borne Wi-Fi |
| Local technique                  | —                                            |

##### 4.3 Inventaire logiciel

**État : À compléter.**

L'outil Cisco Packet Tracer est prévu pour la réalisation de la topologie réseau.

---

#### 5. Architecture réseau

##### 5.1 Présentation

Cette section décrit l'architecture réseau du site de Chasseneuil.  
Elle présente la topologie, les équipements logiques et les connexions entre les éléments de l'infrastructure.  
Dans la maquette Packet Tracer du site de Chasseneuil, le commutateur Cisco 3560 joue le rôle de cœur de réseau de niveau 3.  
Il assure le routage entre les réseaux internes et relaie les requêtes DHCP vers le serveur situé dans le LAN Serveurs.  
Le routeur Cisco 2911 est réservé à la liaison WAN.

##### 5.2 Plan d'adressage IP — TiersLieux86 Chasseneuil

###### 5.2.1 Présentation

Le site de Chasseneuil correspond au site numéro 2 de TiersLieux86.

###### 5.2.2 Réseaux du site

| Réseau                                | Adresse réseau  | Masque          |
| ------------------------------------- | --------------- | --------------- |
| LAN Bureaux                           | 192.168.2.0/24  | 255.255.255.0   |
| LAN Serveurs                          | 10.2.0.0/24     | 255.255.255.0   |
| DMZ                                   | 172.16.2.0/24   | 255.255.255.0   |
| Wifi visiteurs - VLAN 40              | 192.168.40.0/24 | 255.255.255.0   |
| Transit coeur de reseau ↔ routeur WAN | 10.0.0.0/30     | 255.255.255.252 |

###### Réseaux des entreprises et des réunions

Les entreprises et les réunions disposent de réseaux distincts, dont l'adressage dépend de leur numéro.

| Type de réseau | Convention d'adressage | Exemple                         |
| -------------- | ---------------------- | ------------------------------- |
| Entreprise     | 172.17.1ent.0/24       | Entreprise 06 : 172.17.106.0/24 |
| Réunion        | 172.17.2reu.0/24       | Réunion 01 : 172.17.201.0/24    |

Le masque utilisé pour ces réseaux est 255.255.255.0.

###### 5.2.3 Adressage des serveurs

###### LAN Serveurs

| Équipement               | Adresse IP | Masque        | Fonction                                |
| ------------------------ | ---------- | ------------- | --------------------------------------- |
| Serveur Active Directory | 10.2.0.1   | 255.255.255.0 | AD, DNS, DHCP                           |
| Serveur de gestion       | 10.2.0.2   | 255.255.255.0 | Gestion des configurations et incidents |
| Serveur NAS              | 10.2.0.3   | 255.255.255.0 | Sauvegarde des données                  |

Un serveur d'impression et antivirus est également présent dans le LAN Serveurs.

###### DMZ

| Service    | Adresse IP  | Masque        | Fonction                |
| ---------- | ----------- | ------------- | ----------------------- |
| DNS        | 172.16.2.10 | 255.255.255.0 | Résolution DNS externe  |
| Web        | 172.16.2.11 | 255.255.255.0 | Hébergement du site web |
| Messagerie | 172.16.2.12 | 255.255.255.0 | Service de messagerie   |

Les services DNS, Web et messagerie sont hébergés sur une machine Debian située dans la DMZ.

###### 5.2.4 Accès WAN

| Équipement  | Adresse IP    | Fonction                      |
| ----------- | ------------- | ----------------------------- |
| Routeur WAN | 192.36.253.20 | Connexion au réseau extérieur |

L'adresse WAN est définie selon la convention d'adressage du site de Chasseneuil.

---

##### 5.3 Organisation de l'infrastructure réseau

###### 5.3.1 Présentation

L'infrastructure réseau du site de Chasseneuil dessert les bâtiments A et B. Elle relie les postes de travail, les équipements réseau et les serveurs aux services informatiques du site.

Les équipements principaux sont regroupés dans une baie de brassage située au rez-de-chaussée du bâtiment B.

Les baies secondaires sont reliées à cette baie principale par des liaisons en fibre optique.

###### 5.3.2 Organisation des équipements réseau

**Bâtiment A**

Les étages de bureaux disposent chacun d'une baie secondaire équipée d'un commutateur de 26 ports (24 ports RJ45 et 2 ports combo RJ45/SFP).

Chaque baie dessert les bureaux, une borne Wi-Fi et une salle de réunion.

**Bâtiment B**

Une baie de brassage située au premier étage regroupe deux commutateurs empilés qui raccordent les bureaux des premier et deuxième étages.

Au rez-de-chaussée, la baie principale centralise les connexions réseau du site : salles mutualisées, serveurs et accès Internet.

Elle comprend des commutateurs, des équipements de routage et les connexions vers les baies secondaires.

###### 5.3.3 Organisation logique

Le réseau est organisé en plusieurs sous-réseaux :

- LAN Bureaux : administration et adhérents individuels.
- LAN Serveurs : services informatiques internes.
- DMZ : services accessibles depuis l'extérieur.
- Réseaux des entreprises : espaces réseau dédiés aux entreprises adhérentes.
- Réseaux des réunions : espaces réseau dédiés aux événements.

###### 5.3.4 Maquette réseau

![maquette réseau](images/reseau-chasseneuil.png)

#### 6. Configuration des équipements

La configuration des équipements réseau a été réalisée avec Cisco Packet Tracer dans le cadre de l'Atelier 1 — Mission 1.

##### 6.1 Présentation

La maquette repose sur les équipements suivants :

- Cisco 3560 : commutateur de niveau 3 assurant le routage inter-VLAN et le relais DHCP.
- Cisco 2911 : routeur assurant la liaison WAN.
- Cisco 2960 : commutateurs d'accès pour les bâtiments A et B, le LAN Serveurs et la DMZ.
- Serveur DHCP : attribution automatique des adresses IP aux postes clients.
- Borne Wi-Fi : accès des visiteurs au VLAN 40.

##### 6.2 Configuration du commutateur Cisco 3560

Le commutateur SW-CORE-CHASSENEUIL constitue le cœur du réseau. Il sépare les réseaux locaux à l'aide de VLAN.

Les VLAN suivants ont été configurés :

| VLAN | Nom            | Réseau          |
| ---- | -------------- | --------------- |
| 10   | LAN-BUREAUX    | 192.168.2.0/24  |
| 20   | LAN-SERVEURS   | 10.2.0.0/24     |
| 30   | DMZ            | 172.16.2.0/24   |
| 40   | WIFI-VISITEURS | 192.168.40.0/24 |

Le routage inter-VLAN est activé avec la commande ip routing sur le SW-CORE.  
Le relais DHCP est configuré sur les interfaces VLAN 10 et 40 à l'aide de la commande ip helper-address 10.2.0.1.  
Une liste de contrôle d'accès est appliqué au VLAN 40 afin de bloquer l'accès des visiteurs aux réseaux LAN excepté le protocole pour le service DHCP.

###### 6.3 Configuration du routeur Cisco 2911

Le routeur RT-WAN-CHASSENEUIL représente l'équipement assurant la liaison entre le réseau interne et le réseau extérieur.  
Il est relié au commutateur Cisco 3560 par le réseau de transit 10.0.0.0/30.

| Équipement | Interface | Adresse IP  |
| ---------- | --------- | ----------- |
| Cisco 3560 | Gi0/1     | 10.0.0.1/30 |
| Cisco 2911 | Gi0/1     | 10.0.0.2/30 |

Des routes statiques ont été configurées sur le routeur Cisco 2911 pour joindre les réseaux Bureaux, Serveurs et DMZ via le commutateur Cisco 3560.  
La connectivité a été vérifiée à l'aide de commandes ping et show ip route.

###### 6.4 Configuration des commutateurs Cisco 2960

Quatre commutateurs Cisco 2960 ont été utilisés pour représenter les équipements d'accès du site de Chasseneuil.

| Commutateur  | Fonction             | VLAN |
| ------------ | -------------------- | ---- |
| SW-ACC-BAT-A | Postes du bâtiment A | 10   |
| SW-ACC-BAT-B | Postes du bâtiment A | 10   |
| SW-SERVEURS  | Serveurs internes    | 20   |
| SW-DMZ       | Serveur en DMZ       | 30   |

Les ports utilisés ont été configurés en mode access et associés au VLAN correspondant.  
Chaque commutateur est relié au cœur de réseau Cisco 3560.

###### 6.5 Configuration du serveur DHCP

Le serveur SRV-AD-DNS-DHCP, situé dans le LAN Serveurs, possède l'adresse IP fixe 10.2.0.1/24.  
Le serveur DHCP a des pools pour les clients du réseau 192.168.2.0/24 (LAN-BUREAUX) et du réseau 192.168.40.0/24 (WIFI-VISITEURS).

###### 6.6 Configuration du Wi-Fi visiteurs

Une borne Wi-Fi a été configurée afin que les visiteurs puissent se connecter au réseau sans fil.

| Paramètre  | Configuration          |
| ---------- | ---------------------- |
| SSID       | TiersLieux86-Visiteurs |
| Sécurité   | WPA2-PSK (AES)         |
| VLAN       | 40                     |
| Réseau     | 192.168.40.0/24        |
| Passerelle | 192.168.40.254         |

Une liste de contrôle d'accès (ACL) nommée ACL-WIFI-VISITEURS a été appliquée en entrée sur l'interface VLAN 40 du commutateur Cisco 3560.  
Cette ACL autorise les requêtes DHCP et bloque les communications des visiteurs vers les réseaux Bureaux, Serveurs et DMZ.

---

#### 7. Procédures de vérification et tests

##### 7.1 Test de connectivité réseau

Les premiers tests ont été réalisés dans Cisco Packet Tracer afin de vérifier le fonctionnement des réseaux du site de Chasseneuil.

| Test                                                   | Résultat          |
| ------------------------------------------------------ | ----------------- |
| Serveur DHCP (10.2.0.1) → passerelle (10.2.0.254)      | Réussi            |
| Attribution DHCP aux PC des bâtiments A et B           | Réussi            |
| PC bâtiment A → passerelle LAN Bureaux (192.168.2.254) | Réussi            |
| PC bâtiment A → serveur DHCP (10.2.0.1)                | Réussi            |
| PC bâtiment A → interface DMZ (172.16.2.254)           | Réussi            |
| PC bâtiment B → passerelle LAN Bureaux (192.168.2.254) | Réussi            |
| PC bâtiment B → serveur DHCP (10.2.0.1)                | Réussi            |
| Serveur DMZ (172.16.2.11) → passerelle (172.16.2.254)  | Réussi            |
| PC bâtiment A → serveur DMZ (172.16.2.11)              | Réussi            |
| Laptop Wi-Fi → passerelle 192.168.40.254               | Réussi            |
| Laptop Wi-Fi → LAN Bureaux                             | Bloqué (conforme) |
| Laptop Wi-Fi → serveur 10.2.0.1                        | Bloqué (conforme) |
| Laptop Wi-Fi → serveur DMZ 172.16.2.11                 | Bloqué (conforme) |

Les tests confirment le fonctionnement du routage entre les réseaux simulés, du relais DHCP et du filtrage du Wi-Fi visiteurs.

---

#### 8. Conclusion

Le projet TiersLieux86 dispose désormais d'un environnement de gestion et de suivi sur GitLab.

La configuration des commutateurs, du routage inter-VLAN, du serveur DHCP et du relais DHCP assure la communication entre les réseaux simulés.

Le réseau Wi-Fi visiteurs a également été configuré avec un filtrage ACL afin de limiter son accès aux réseaux internes.

Les tests réalisés ont permis de valider le fonctionnement des principales configurations. L'accès à Internet n'a toutefois pas été simulé.

<a id="atelier-1-mission-2"></a>

### Mission 2 – Infrastructure Hyper-V et services Windows

**BTS SIO — Option SISR — 2e année**

**Site de Chasseneuil**

**Atelier 1 — Mission 2**

---

#### 1. Présentation de la mission

L'objectif est de reproduire, dans Hyper-V, une petite partie de l'infrastructure du site de Chasseneuil. Cette maquette servira pour les tests de domaine, de DHCP et de partage de fichiers.

La maquette comprend :

- Un serveur Windows Server 2025.
- Un poste client Windows 11 Pro.
- Un routeur virtuel OPNsense.

#### 2. Architecture de la plateforme virtuelle

##### 2.1 Les machines utilisées

Hyper-V est installé sur un poste Windows 11 Pro. Trois machines virtuelles ont été préparées :

- **Windows Server 2025** : futur contrôleur de domaine, serveur DNS et DHCP ;
- **Windows 11 Pro** : poste client qui devra rejoindre le domaine ;
- **OPNsense** : routeur entre les deux réseaux et relais DHCP.

##### 2.2 Organisation réseau

| Réseau       | Adresse        | Passerelle    | Commutateur Hyper-V |
| ------------ | -------------- | ------------- | ------------------- |
| LAN Serveurs | 10.2.0.0/24    | 10.2.0.254    | SW-SERVEURS         |
| LAN Bureaux  | 192.168.2.0/24 | 192.168.2.254 | SW-BUREAUX          |

Le serveur Windows possède l'adresse IP fixe `10.2.0.1`.

Les deux commutateurs servent à séparer les réseaux. OPNsense possède une carte dans chacun d'eux, ce qui lui permet de faire le routage.

Lors des premiers essais de connectivité, `PC01` utilisait l'adresse fixe `192.168.2.10`. Il reçoit désormais une adresse par DHCP ; le bail obtenu est présenté dans la section 4.6.

![architecture réseau](images/architecture-chasseneuil.png)

#### 3. Installation des machines virtuelles

##### 3.1 Windows Server 2025 — SRV-DC01

| Paramètre            | Configuration          |
| -------------------- | ---------------------- |
| Nom                  | SRV-DC01               |
| Génération           | 2                      |
| Mémoire RAM          | 4 Go                   |
| Processeurs virtuels | 2                      |
| Disque               | 60 Go (VHDX dynamique) |
| Réseau               | SW-SERVEURS            |
| Démarrage sécurisé   | Activé                 |
| TPM virtuel          | Activé                 |

##### 3.2 OPNsense — FW-CHASSENEUIL

| Paramètre            | Configuration          |
| -------------------- | ---------------------- |
| Nom                  | FW-CHASSENEUIL         |
| Génération           | 2                      |
| Mémoire RAM          | 2 Go                   |
| Processeurs virtuels | 1                      |
| Disque virtuel       | 20 Go (VHDX dynamique) |
| Système de fichiers  | UFS                    |
| Démarrage sécurisé   | Désactivé              |
| Carte réseau 1       | SW-SERVEURS            |
| Carte réseau 2       | SW-BUREAUX             |

Les deux interfaces réseau ont été configurées avec des adresses IPv4 statiques.

##### 3.3 Windows 11 Pro — PC01

| Paramètre            | Configuration          |
| -------------------- | ---------------------- |
| Nom de la VM         | PC01                   |
| Génération           | 2                      |
| Mémoire RAM          | 4 Go                   |
| Processeurs virtuels | 2                      |
| Disque virtuel       | 50 Go (VHDX dynamique) |
| Réseau               | SW-BUREAUX             |

#### 4. Configuration réseau et services

##### 4.1 Configuration des interfaces OPNsense

Les deux interfaces du routeur ont reçu une adresse IPv4 fixe.

| Interface  | Réseau   | Adresse IP       |
| ---------- | -------- | ---------------- |
| hn0 (LAN)  | Serveurs | 10.2.0.254/24    |
| hn1 (OPT1) | Bureaux  | 192.168.2.254/24 |

La configuration a été vérifiée avec la commande `ifconfig`.

![Vérification des interfaces OPNsense](images/interfaces-opnsense.png)

##### 4.2 Vérification de la connectivité réseau

Au premier essai, OPNsense ne pouvait pas joindre le serveur en ping. Le pare-feu Windows Server bloquait les requêtes entrantes.

Une règle ICMPv4 a été ajoutée pour les réseaux `10.2.0.0/24` et `192.168.2.0/24`. Le ping entre `SRV-DC01` (`10.2.0.1`) et OPNsense (`10.2.0.254`) fonctionne désormais dans les deux sens, sans désactiver le pare-feu.

##### 4.3 Configuration du pare-feu OPNsense

Par défaut, l'interface OPT1 bloque le ping. Une règle a donc été ajoutée pour que les postes du réseau Bureaux puissent joindre leur passerelle.

![Règles OPNsense du réseau Bureaux vers les services du serveur](../../images/projet1/OPNsense1.png)

*Règles de l'interface OPT1 pour le réseau Bureaux.*

| Paramètre   | Configuration                 |
| ----------- | ----------------------------- |
| Interface   | OPT1                          |
| Action      | Pass                          |
| Direction   | In                            |
| Protocole   | ICMPv4 — Echo Request         |
| Source      | OPT1 network (192.168.2.0/24) |
| Destination | OPT1 address (192.168.2.254)  |

Après application de cette règle, `PC01` répond bien au test vers `192.168.2.254`.

##### 4.4 Politique de filtrage et règles de pare-feu

###### 4.4.1 Principe retenu

OPNsense contrôle les communications entre les réseaux Bureaux et Serveurs. Les pare-feu OPNsense et Windows restent actifs. Les règles ajoutées sont limitées au réseau Bureaux et au contrôleur de domaine `SRV-DC01`, plutôt que d'autoriser tous les échanges entre les deux réseaux.

###### 4.4.2 Règles du pare-feu OPNsense

Les règles ci-dessous ont été ajoutées sur l'interface OPT1, dans le sens entrant, du côté du réseau Bureaux (`192.168.2.0/24`).

| Règle                                             | Source                        | Destination                  | Protocole / Port      | Action | Objectif                                                          |
| ------------------------------------------------- | ----------------------------- | ---------------------------- | --------------------- | ------ | ----------------------------------------------------------------- |
| Autoriser ICMP LAN Bureaux vers passerelle        | OPT1 network (192.168.2.0/24) | OPT1 address (192.168.2.254) | ICMPv4 — Echo Request | Pass   | Autoriser les tests de connectivité vers la passerelle            |
| Autoriser ICMP Bureaux vers Serveurs              | OPT1 network (192.168.2.0/24) | LAN network (10.2.0.0/24)    | ICMPv4 — Echo Request | Pass   | Autoriser les tests de connectivité entre les réseaux             |
| Autoriser DNS Bureaux vers SRV-DC01               | OPT1 network (192.168.2.0/24) | 10.2.0.1                     | TCP/UDP 53            | Pass   | Autoriser la résolution DNS depuis les postes clients             |
| Autoriser SMB Bureaux vers SRV-DC01               | OPT1 network (192.168.2.0/24) | 10.2.0.1                     | TCP 445               | Pass   | Permettre l'accès aux dossiers partagés du serveur                |
| Autoriser LDAP Bureaux vers SRV-DC01              | OPT1 network (192.168.2.0/24) | 10.2.0.1                     | TCP/UDP 389           | Pass   | Communication avec l'annuaire Active Directory                    |
| Autoriser Kerberos Bureaux vers SRV-DC01          | OPT1 network (192.168.2.0/24) | 10.2.0.1                     | TCP/UDP 88            | Pass   | Authentification Kerberos                                         |
| Autoriser RPC Bureaux vers SRV-DC01               | OPT1 network (192.168.2.0/24) | 10.2.0.1                     | TCP 135               | Pass   | Accès au service RPC Endpoint Mapper                              |
| Autoriser RPC dynamique Bureaux vers SRV-DC01     | OPT1 network (192.168.2.0/24) | 10.2.0.1                     | TCP 49152-65535       | Pass   | Communications RPC dynamiques avec Windows Server                 |
| Autoriser Kerberos Password Bureaux vers SRV-DC01 | OPT1 network (192.168.2.0/24) | 10.2.0.1                     | TCP/UDP 464           | Pass   | Opérations de changement et de gestion des mots de passe Kerberos |
| Autoriser NTP Bureaux vers SRV-DC01               | OPT1 network (192.168.2.0/24) | 10.2.0.1                     | UDP 123               | Pass   | Synchronisation horaire avec le serveur                           |

###### 4.4.3 Règles du pare-feu Windows Server 2025

Une règle entrante a été créée pour autoriser les requêtes ICMPv4 provenant des réseaux internes.

| Paramètre          | Configuration                   |
| ------------------ | ------------------------------- |
| Nom                | Autoriser ICMPv4 - LAN Serveurs |
| Direction          | Entrant                         |
| Action             | Autoriser                       |
| Protocole          | ICMPv4                          |
| Type ICMP          | Echo Request                    |
| Sources autorisées | 10.2.0.0/24 et 192.168.2.0/24   |
| Destination        | SRV-DC01 (10.2.0.1)             |
| Profils            | Domaine, Privé, Public          |

Elle a été ajoutée après l'échec du premier ping lancé depuis OPNsense vers le serveur.

###### 4.4.4 Règles du pare-feu Windows 11 Pro

Lors des tests réalisés avec l'adresse fixe `192.168.2.10`, une règle entrante a été créée sur `PC01` pour autoriser les requêtes ICMP provenant d'OPNsense et du serveur.

| Paramètre          | Configuration               |
| ------------------ | --------------------------- |
| Nom                | Autoriser ICMPv4 - OPNsense |
| Direction          | Entrant                     |
| Action             | Autoriser                   |
| Protocole          | ICMPv4                      |
| Type ICMP          | Echo Request                |
| Sources autorisées | 192.168.2.254 et 10.2.0.1   |
| Destination        | PC01 (192.168.2.10)         |
| Profils            | Domaine, Privé, Public      |

Elle permet donc de tester `PC01` sans couper le pare-feu Windows.

###### 4.4.5 Configuration du relais DHCP

Le service DHCRelay d'OPNsense a été configuré pour transmettre les requêtes DHCP du réseau Bureaux vers Windows Server 2025.

| Paramètre         | Configuration  |
| ----------------- | -------------- |
| Service           | DHCRelay       |
| Interface         | OPT1           |
| Réseau client     | 192.168.2.0/24 |
| Destination       | 10.2.0.1       |
| Serveur DHCP      | 10.2.0.1       |
| Agent Information | Désactivé      |
| Depend on (CARP)  | None           |

Le fonctionnement du relais DHCP a été validé : `PC01`, situé sur un sous-réseau différent du serveur DHCP, a reçu un bail par son intermédiaire.

###### 4.4.6 Résultats des tests

| Test                                                        | Résultat                      |
| ----------------------------------------------------------- | ----------------------------- |
| SRV-DC01 vers OPNsense LAN (10.2.0.254)                     | Réussi                        |
| OPNsense vers SRV-DC01 (10.2.0.1)                           | Réussi                        |
| PC01 vers OPNsense OPT1 (192.168.2.254)                     | Réussi                        |
| OPNsense vers PC01 (192.168.2.10, avant DHCP)               | Réussi                        |
| PC01 vers SRV-DC01 (10.2.0.1)                               | Réussi                        |
| SRV-DC01 vers PC01 (192.168.2.10, avant DHCP)               | Réussi                        |
| Découverte du contrôleur de domaine via DNS SRV depuis PC01 | Réussi                        |
| Connexion LDAP TCP 389 depuis PC01 vers SRV-DC01            | Réussi                        |
| Connexion Kerberos TCP 88                                   | Non vérifié individuellement  |
| Connexion RPC TCP 135                                       | Non vérifié individuellement  |
| Connexion RPC dynamique TCP 49152-65535                     | Non vérifié individuellement  |
| Connexion Kerberos Password TCP/UDP 464                     | Non vérifié individuellement  |
| Synchronisation NTP UDP 123                                 | Non vérifiée individuellement |
| Attribution DHCP à PC01                                     | Réussi                        |
| Adresse IPv4 attribuée                                      | 192.168.2.100                 |
| Nom du client                                               | PC01.tierslieux86.fr          |
| Attribution via le relais DHCP OPNsense                     | Réussi                        |
| Expiration du bail                                          | 09/11/2026 à 17:19:16         |
| Accès au partage SMB depuis PC01                            | Réussi (voir section 6.7)     |
| Jonction de PC01 au domaine tierslieux86.fr                 | Réussi                        |

###### 4.4.7 À compléter

Les règles actuelles suffisent pour les tests de communication. Elles seront revues lorsque le domaine, le DHCP et les partages seront utilisés, car ces services peuvent nécessiter des flux supplémentaires.

La jonction réussie de `PC01` au domaine confirme le fonctionnement global des communications nécessaires à cette opération. Elle ne constitue toutefois pas une validation individuelle des ports qui n'ont pas été testés séparément.

Les informations DHCP ci-dessus ont été vérifiées dans la console DHCP de Windows Server, dans **IPv4 → Étendue LAN-Bureaux → Baux d'adresses**.

##### 4.5 Vérification du service DNS

Le DNS est installé sur `SRV-DC01` (`10.2.0.1`) depuis la création du contrôleur de domaine.

Tests réalisés depuis `SRV-DC01` :

- `Get-Service DNS` : état **Running**.
- `Resolve-DnsName SRV-DC01.tierslieux86.fr -Server 10.2.0.1 -Type A` : résolution vers `10.2.0.1` réussie.

##### 4.6 Installation du service DHCP Windows

Le rôle **Serveur DHCP** a été installé sur `SRV-DC01`. L'étendue IPv4 `LAN-Bureaux` a été créée et activée. Le serveur DHCP fonctionne dans l'environnement Active Directory `tierslieux86.fr`.

| Paramètre                | Configuration                 |
| ------------------------ | ----------------------------- |
| Serveur DHCP             | SRV-DC01                      |
| Adresse du serveur       | 10.2.0.1                      |
| Nom de l'étendue         | LAN-Bureaux                   |
| Réseau                   | 192.168.2.0/24                |
| Plage d'attribution      | 192.168.2.100 à 192.168.2.199 |
| Masque                   | 255.255.255.0                 |
| Passerelle (option 003)  | 192.168.2.254                 |
| Serveur DNS (option 006) | 10.2.0.1                      |
| Domaine DNS (option 015) | tierslieux86.fr               |
| Durée du bail            | 8 jours                       |
| État de l'étendue        | Activée                       |

#### 5. Active Directory, utilisateurs et groupes

##### 5.1 Installation du domaine Active Directory

Le rôle AD DS a été installé sur `SRV-DC01` et le serveur a été promu en contrôleur de domaine. Le serveur a redémarré après la promotion.

| Paramètre             | Valeur              |
| --------------------- | ------------------- |
| Contrôleur de domaine | SRV-DC01            |
| Système               | Windows Server 2025 |
| Domaine DNS           | tierslieux86.fr     |
| Nom NetBIOS           | TIERSLIEUX86        |

La commande `Get-ADDomain` a permis de vérifier le nom du domaine et le nom NetBIOS.

Le poste `PC01`, sous Windows 11 Pro, reçoit actuellement l'adresse `192.168.2.100` par DHCP. Le contrôleur de domaine `SRV-DC01` utilise l'adresse `10.2.0.1`. La jonction de `PC01` au domaine `tierslieux86.fr`, puis l'ouverture d'une session avec un utilisateur du domaine, ont été réalisées avec succès.

##### 5.2 Compte d'administration nominatif

Les unités d’organisation (OU) du domaine `tierslieux86.fr` sont organisées comme suit :

```text
tierslieux86.fr
├── OU-Administration
│   └── adm.alsack
├── OU-Personnel
│   ├── OU-Employes
│   └── OU-Responsables
├── OU-Adherents
├── OU-ESporting
├── OU-Ordinateurs
│   └── PC01
└── OU-Groupes
```

| OU                             | Rôle / contenu                                    |
| ------------------------------ | ------------------------------------------------- |
| `OU-Administration`            | Comptes administrateurs nominatifs                |
| `OU-Personnel`                 | Employés et responsables                          |
| `OU-Personnel/OU-Employes`     | Comptes des employés                              |
| `OU-Personnel/OU-Responsables` | Comptes des responsables                          |
| `OU-Adherents`                 | Comptes des adhérents                             |
| `OU-ESporting`                 | Comptes de l’entreprise e-sporting                |
| `OU-Ordinateurs`               | Postes clients du domaine                         |
| `OU-Groupes`                   | Groupes de sécurité et de distribution du domaine |

Le compte ordinateur `PC01` est déplacé de son emplacement par défaut vers l’OU `OU-Ordinateurs`.

Le compte administrateur nominatif de **Kévin Alsack**, `adm.alsack`, a été créé selon la convention `adm.nomInitialePrénom` et ajouté au groupe **Admins du domaine**. Il appartient également au groupe **Utilisateurs du domaine**.

La connexion avec `TIERSLIEUX86\adm.alsack` a été testée sur `SRV-DC01` et fonctionne. Le compte `Administrateur` intégré n'a pas été supprimé.

Aucun mot de passe n'est consigné dans ce document.

##### 5.3 Utilisateurs et groupes configurés

Les comptes ci-dessous ont été créés dans les OU prévues. Les groupes globaux associés sont placés dans l’OU `OU-Groupes`.

| Nom complet    | Identifiant  | OU                  | Groupe              |
| -------------- | ------------ | ------------------- | ------------------- |
| Kévin Alsack   | `adm.alsack` | `OU-Administration` | `Admins du domaine` |
| Thomas Bernard | `bernardt`   | `OU-Employes`       | `GG-Employes`       |
| Julie Moreau   | `moreauj`    | `OU-Employes`       | `GG-Employes`       |
| Sophie Laurent | `laurents`   | `OU-Responsables`   | `GG-Responsables`   |
| Nicolas Petit  | `petitn`     | `OU-Responsables`   | `GG-Responsables`   |
| Lucas Martin   | `martinl`    | `OU-Adherents`      | `GG-Adherents`      |
| Emma Dubois    | `duboise`    | `OU-Adherents`      | `GG-Adherents`      |
| Hugo Lefebvre  | `lefebvreh`  | `OU-ESporting`      | `GG-ESporting`      |
| Camille Roux   | `rouxc`      | `OU-ESporting`      | `GG-ESporting`      |

#### 6. Dossiers partagés et autorisations

##### 6.1 Création du partage SMB

Un dossier partagé nommé `Commun` a été configuré sur le serveur Windows Server 2025 `SRV-DC01`.

Ce partage permet aux utilisateurs du domaine `tierslieux86.fr` d'accéder aux ressources correspondant à leur service.

| Paramètre                           | Configuration        |
| ----------------------------------- | -------------------- |
| Serveur                             | SRV-DC01             |
| Chemin local                        | `C:\Partages\Commun` |
| Nom du partage                      | Commun               |
| Chemin réseau                       | `\\SRV-DC01\Commun`  |
| Protocole                           | SMB                  |
| Énumération basée sur l'accès (ABE) | Désactivée           |

L'énumération basée sur l'accès est désactivée afin de permettre aux utilisateurs de voir les différents dossiers de service, sans nécessairement pouvoir accéder à leur contenu.

##### 6.2 Organisation des dossiers

Le partage `Commun` contient quatre sous-dossiers :

```text
C:\Partages\Commun\
├── Employes
├── Responsables
├── Adherents
└── ESporting
```

Chaque dossier dispose d'autorisations NTFS adaptées aux utilisateurs concernés.

##### 6.3 Autorisations du partage SMB

Les autorisations SMB permettent de contrôler l'accès au partage depuis le réseau.

| Groupe                    | Autorisation SMB        |
| ------------------------- | ----------------------- |
| Utilisateurs authentifiés | Lecture et modification |
| Admins du domaine         | Contrôle total          |

Les autorisations SMB permettent l'accès au partage, tandis que les permissions NTFS définissent précisément les droits sur les dossiers et les fichiers.

##### 6.4 Gestion des autorisations avec AGDLP

Les autorisations sont organisées selon le principe AGDLP :

**Accounts → Global → Domain Local → Permissions**

- Les utilisateurs sont membres de groupes globaux (GG), selon leur fonction.
- Les groupes globaux sont ajoutés aux groupes de domaine local (GL).
- Les permissions NTFS sont attribuées aux groupes GL.

Les groupes suivants ont été créés dans `OU-Groupes` :

| Groupe GL          | Fonction                             |
| ------------------ | ------------------------------------ |
| GL-Commun-R        | Lecture du dossier racine Commun     |
| GL-Employes-RW     | Modification du dossier Employes     |
| GL-Responsables-RW | Modification du dossier Responsables |
| GL-Adherents-RW    | Modification du dossier Adherents    |
| GL-ESporting-RW    | Modification du dossier ESporting    |
| GL-Commun-FC       | Administration du partage Commun     |

Un groupe global `GG-Admins-Fichiers` a également été créé pour regrouper les comptes chargés de l'administration des fichiers.

##### 6.5 Autorisations NTFS

L'héritage NTFS provenant du dossier parent a été désactivé sur `C:\Partages\Commun`.

Les autorisations suivantes ont été définies sur le dossier racine :

| Groupe                  | Autorisation         | Application                           |
| ----------------------- | -------------------- | ------------------------------------- |
| BUILTIN\Administrateurs | Contrôle total       | Ce dossier, sous-dossiers et fichiers |
| SYSTÈME                 | Contrôle total       | Ce dossier, sous-dossiers et fichiers |
| GL-Commun-FC            | Contrôle total       | Ce dossier, sous-dossiers et fichiers |
| GL-Commun-R             | Lecture et exécution | Ce dossier uniquement                 |

Chaque sous-dossier conserve les autorisations administratives héritées du dossier `Commun` et possède une autorisation supplémentaire :

| Dossier      | Groupe autorisé    | Permission NTFS |
| ------------ | ------------------ | --------------- |
| Employes     | GL-Employes-RW     | Modification    |
| Responsables | GL-Responsables-RW | Modification    |
| Adherents    | GL-Adherents-RW    | Modification    |
| ESporting    | GL-ESporting-RW    | Modification    |

Les autres groupes métiers ne disposent pas d'autorisation NTFS sur les dossiers qui ne leur sont pas destinés.

##### 6.6 Associations entre les groupes GG et GL

Les groupes globaux sont associés aux groupes de domaine local afin de centraliser la gestion des permissions.

| Groupe GL          | Groupe(s) GG membre(s)                                   |
| ------------------ | -------------------------------------------------------- |
| GL-Commun-R        | GG-Employes, GG-Responsables, GG-Adherents, GG-ESporting |
| GL-Employes-RW     | GG-Employes                                              |
| GL-Responsables-RW | GG-Responsables                                          |
| GL-Adherents-RW    | GG-Adherents                                             |
| GL-ESporting-RW    | GG-ESporting                                             |
| GL-Commun-FC       | GG-Admins-Fichiers                                       |

Les responsables bénéficient également des autorisations correspondant à leurs autres appartenances de groupe.

##### 6.7 Tests des autorisations

Les tests ont été effectués depuis `PC01`, sous Windows 11 Pro, avec différents comptes du domaine.

Le partage a été accessible depuis l'Explorateur Windows à l'adresse :

`\\SRV-DC01\Commun`

| Compte testé | Groupe métier   | Résultat                                           |
| ------------ | --------------- | -------------------------------------------------- |
| bernardt     | GG-Employes     | Accès et modification du dossier Employes réussis  |
| laurents     | GG-Responsables | Accès aux dossiers autorisés réussi                |
| martinl      | GG-Adherents    | Accès et modification du dossier Adherents réussis |
| lefebvreh    | GG-ESporting    | Accès et modification du dossier ESporting réussis |

Les tests avec les différents profils ont confirmé que les utilisateurs disposent des droits correspondant à leurs groupes et que les accès non autorisés sont refusés.

Les autorisations SMB et NTFS fonctionnent conformément à l'organisation AGDLP mise en place.

#### 7. Tests de fonctionnement

##### 7.1 Connectivité réseau

Des tests de connectivité ont été réalisés entre les machines virtuelles des réseaux Serveurs et Bureaux.

| Test                                  | Résultat |
| ------------------------------------- | -------- |
| SRV-DC01 vers OPNsense                | Réussi   |
| OPNsense vers SRV-DC01                | Réussi   |
| PC01 vers sa passerelle 192.168.2.254 | Réussi   |
| PC01 vers SRV-DC01 (10.2.0.1)         | Réussi   |
| SRV-DC01 vers PC01                    | Réussi   |

Le routage entre les deux sous-réseaux fonctionne conformément aux règles de pare-feu configurées.

##### 7.2 Active Directory et DNS

| Test                                                | Résultat |
| --------------------------------------------------- | -------- |
| Fonctionnement des services AD DS, DNS et Netlogon  | Réussi   |
| Résolution DNS de SRV-DC01.tierslieux86.fr          | Réussi   |
| Découverte du contrôleur de domaine avec nltest     | Réussi   |
| Jonction de PC01 au domaine tierslieux86.fr         | Réussi   |
| Ouverture de session avec un utilisateur du domaine | Réussi   |
| Actualisation des stratégies avec gpupdate /force   | Réussi   |
| Vérification des stratégies avec gpresult /r        | Réussi   |

##### 7.3 DHCP

Le serveur DHCP Windows attribue les configurations IPv4 aux postes du réseau Bureaux grâce au relais DHCP configuré sur OPNsense.

| Test                                | Résultat        |
| ----------------------------------- | --------------- |
| Attribution d'une adresse IP à PC01 | Réussi          |
| Adresse attribuée                   | 192.168.2.100   |
| Passerelle DHCP                     | 192.168.2.254   |
| Serveur DNS DHCP                    | 10.2.0.1        |
| Domaine DNS                         | tierslieux86.fr |
| Fonctionnement du relais DHCP       | Réussi          |

Une anomalie a été constatée pendant les tests : l'option DHCP `003 Routeur` était absente.

L'ajout de la passerelle `192.168.2.254`, suivi du renouvellement du bail DHCP sur PC01, a permis de rétablir la connexion au domaine.

##### 7.4 Partage SMB et autorisations NTFS

Les tests ont été effectués depuis PC01 avec différents comptes utilisateurs du domaine.

| Profil                           | Résultat                                   |
| -------------------------------- | ------------------------------------------ |
| Employés                         | Accès et modification du dossier Employes  |
| Responsables                     | Accès aux dossiers autorisés               |
| Adhérents                        | Accès et modification du dossier Adherents |
| E-sporting                       | Accès et modification du dossier ESporting |
| Accès aux dossiers non autorisés | Refusé                                     |

La gestion des autorisations repose sur le principe AGDLP, avec des groupes globaux (GG) et des groupes de domaine local (GL).

Les permissions SMB et NTFS ont été vérifiées avec succès.

##### 7.5 Bilan des tests

Les tests confirment que la maquette virtuelle de TiersLieux86 Chasseneuil fonctionne dans les cas prévus.

Les services réseau, Active Directory, DNS, DHCP et le partage SMB ont été vérifiés.

Les droits d'accès obtenus correspondent aux groupes de sécurité configurés.

#### 8. Conclusion

J'ai mis en place un prototype virtuel de l'infrastructure du site de Chasseneuil à l'aide d'Hyper-V.

L'environnement comprend un serveur Windows Server 2025, un poste client Windows 11 Pro et un pare-feu OPNsense assurant le routage entre les réseaux Serveurs et Bureaux.

Les services Active Directory, DNS et DHCP ont été configurés et testés. Le poste PC01 a été intégré au domaine `tierslieux86.fr` et reçoit sa configuration réseau automatiquement grâce au relais DHCP d'OPNsense.

Un partage SMB nommé `Commun` a également été mis en place. Les autorisations NTFS sont gérées à l'aide des groupes de sécurité Active Directory, selon le principe AGDLP.

Les différents tests réalisés ont permis de valider la connectivité réseau, l'authentification au domaine et les droits d'accès aux dossiers partagés.

## Atelier 2 – Accueil de ValorElec

<a id="atelier-2-mission-1"></a>

### Mission 1 – Intégration de ValorElec au domaine

#### 1. Présentation de la mission

##### 1.1 Contexte

Dans le cadre de l'évolution de l'infrastructure TiersLieux86, le site de Chasseneuil doit accueillir une nouvelle entreprise : ValorElec.

L'objectif est de lui fournir un réseau dédié, isolé des autres réseaux internes, tout en conservant l'accès aux services mutualisés nécessaires.

##### 1.2 Objectifs techniques

- Adapter le plan d'adressage réseau.
- Intégrer ValorElec à la maquette Cisco Packet Tracer.
- Configurer le VLAN et les équipements associés.
- Adapter le DHCP et le routage.
- Isoler les communications réseau.
- Organiser les utilisateurs et groupes Active Directory.
- Automatiser les opérations demandées avec PowerShell.

#### 2. Évolution de la maquette Packet Tracer

##### 2.1 Infrastructure existante

La maquette initiale comporte un commutateur central de niveau 3, un routeur WAN, un réseau Serveurs, un réseau Bureaux, une DMZ et un réseau Wi-Fi visiteurs.

Les configurations existantes ont été conservées lors de l'ajout de ValorElec.

| VLAN                 | Réseau          | Passerelle     |
| -------------------- | --------------- | -------------- |
| 10 — Bureaux         | 192.168.2.0/24  | 192.168.2.254  |
| 20 — Serveurs        | 10.2.0.0/24     | 10.2.0.254     |
| 30 — DMZ             | 172.16.2.0/24   | 172.16.2.254   |
| 40 — Wi-Fi visiteurs | 192.168.40.0/24 | 192.168.40.254 |

##### 2.2 Réseau ValorElec

Un nouveau réseau a été créé pour l'entreprise ValorElec.

| Paramètre    | Configuration   |
| ------------ | --------------- |
| VLAN         | 101             |
| Nom du VLAN  | VALORELEC       |
| Réseau       | 172.17.101.0/24 |
| Masque       | 255.255.255.0   |
| Passerelle   | 172.17.101.254  |
| Serveur DHCP | 10.2.0.1        |
| Serveur DNS  | 10.2.0.1        |

##### 2.3 Équipements ajoutés

| Équipement      | Fonction            |
| --------------- | ------------------- |
| SW-VALORELEC    | Commutateur dédié   |
| PC-VALORELEC-01 | Poste de validation |

Le commutateur ValorElec est raccordé au cœur de réseau.

| Équipement          | Interface | Connexion           |
| ------------------- | --------- | ------------------- |
| SW-CORE-CHASSENEUIL | Fa0/6     | SW-VALORELEC Gi0/1  |
| SW-VALORELEC        | Fa0/1     | PC-VALORELEC-01 Fa0 |

Les ports concernés ont été configurés en mode access dans le VLAN 101.

La figure ci-dessous présente la maquette Packet Tracer après l'intégration du réseau ValorElec.

![Architecture réseau comprenant le réseau ValorElec](images/architecture-valorelec.png)

##### 2.4 Configuration du routage

Le routage inter-VLAN est assuré par le commutateur central SW-CORE-CHASSENEUIL.

Une interface VLAN 101 a été créée avec la configuration suivante :

```cisco
interface Vlan101
 description Passerelle-VALORELEC
 ip address 172.17.101.254 255.255.255.0
 ip helper-address 10.2.0.1
 no shutdown
```

Le routage IPv4 était déjà activé sur le commutateur central avec la commande `ip routing`.

##### 2.5 Configuration DHCP

Une nouvelle étendue DHCP a été ajoutée sur le serveur SRV-AD-DNS-DHCP dans Packet Tracer.

Le relais DHCP du VLAN 101 utilise l'adresse `10.2.0.1`.

Configuration obtenue sur le poste de test :

| Paramètre    | Valeur obtenue |
| ------------ | -------------- |
| Adresse IPv4 | 172.17.101.100 |
| Masque       | 255.255.255.0  |
| Passerelle   | 172.17.101.254 |
| Serveur DHCP | 10.2.0.1       |
| DNS          | 10.2.0.1       |

L'attribution automatique a été testée avec succès.

#### 3. Sécurité et isolation réseau

##### 3.1 ACL ValorElec

Une ACL étendue nommée `ACL-VALORELEC` a été créée sur le commutateur central pour filtrer les communications provenant du VLAN 101.

Application demandée : interface `Vlan101`, direction entrante (`in`).

| N°  | Action | Protocole | Source          | Destination         | Ports        |
| --- | ------ | --------- | --------------- | ------------------- | ------------ |
| 10  | Permit | UDP       | Any, source 68  | Any, destination 67 | DHCP 68 → 67 |
| 20  | Permit | IP        | 172.17.101.0/24 | 10.2.0.1            | Tous         |
| 30  | Deny   | IP        | 172.17.101.0/24 | 192.168.2.0/24      | Tous         |
| 40  | Deny   | IP        | 172.17.101.0/24 | 172.16.2.0/24       | Tous         |
| 50  | Deny   | IP        | 172.17.101.0/24 | 192.168.40.0/24     | Tous         |
| 60  | Deny   | IP        | 172.17.101.0/24 | 10.2.0.0/24         | Tous         |
| 70  | Permit | IP        | 172.17.101.0/24 | Any                 | Tous         |

La règle 20 autorise les communications avec le serveur mutualisé `10.2.0.1` avant le blocage général du réseau Serveurs.

La règle 70 conserve les autres destinations autorisées par défaut, hors réseaux explicitement bloqués.

##### 3.2 Adaptation de l'ACL Wi-Fi visiteurs

L'ACL existante `ACL-WIFI-VISITEURS` a été complétée pour empêcher les visiteurs d'accéder à ValorElec.

Nouvelle règle :

```cisco
45 deny ip 192.168.40.0 0.0.0.255 172.17.101.0 0.0.0.255
```

Cette règle est placée avant la règle 50 autorisant les autres destinations.

Application demandée : interface `Vlan40`, direction entrante (`in`).

##### 3.3 Vérifications et tests

| Source          | Destination                    | Résultat observé |
| --------------- | ------------------------------ | ---------------- |
| PC-VALORELEC-01 | Passerelle 172.17.101.254      | Ping réussi      |
| PC-VALORELEC-01 | Serveur 10.2.0.1               | Ping réussi      |
| PC-VALORELEC-01 | Réseau Bureaux                 | Ping bloqué      |
| PC-VALORELEC-01 | DMZ                            | Ping bloqué      |
| PC-VALORELEC-01 | Wi-Fi visiteurs                | Ping bloqué      |
| Wi-Fi visiteurs | Poste ValorElec 172.17.101.100 | Ping bloqué      |
| Wi-Fi visiteurs | Passerelle 192.168.40.254      | Ping réussi      |
| PC-VALORELEC-01 | Attribution DHCP               | Réussie          |

Les essais de filtrage ont donné les résultats attendus.

#### 4. Adaptation de l'infrastructure Hyper-V

##### 4.1 Objectif

L'objectif est de fournir un réseau dédié à ValorElec, tout en préservant les réseaux Bureaux et Serveurs existants.

##### 4.2 Création du réseau virtuel ValorElec

Un nouveau commutateur virtuel privé a été créé dans Hyper-V.

| Élément             | Configuration   |
| ------------------- | --------------- |
| Nom                 | SW-VALORELEC    |
| Type                | Privé           |
| Réseau IPv4         | 172.17.101.0/24 |
| Passerelle          | 172.17.101.254  |
| Pare-feu et routage | OPNsense 26.7   |

Les commutateurs existants `SW-BUREAUX` et `SW-SERVEURS` ont été conservés sans modification.

Une troisième carte réseau a été ajoutée à la VM OPNsense et connectée à `SW-VALORELEC`.

##### 4.3 Configuration des interfaces OPNsense

| Interface        | Carte | Adresse IPv4      | Fonction         |
| ---------------- | ----- | ----------------- | ---------------- |
| LAN              | hn0   | 10.2.0.254/24     | Réseau Serveurs  |
| OPT1             | hn1   | 192.168.2.254/24  | Réseau Bureaux   |
| OPT2 / VALORELEC | hn2   | 172.17.101.254/24 | Réseau ValorElec |

L'interface OPT2 a été activée et renommée `VALORELEC`.

Elle utilise une adresse IPv4 statique. Aucune passerelle amont n'a été configurée sur cette interface.

Les interfaces LAN et OPT1 ont été préservées.

##### 4.4 Configuration du relais DHCP

Le service DHCRelay d'OPNsense a été utilisé pour transmettre les demandes DHCP du réseau ValorElec au serveur Windows Server 2025.

| Paramètre                   | Valeur           |
| --------------------------- | ---------------- |
| Interface                   | VALORELEC / OPT2 |
| Serveur DHCP de destination | 10.2.0.1         |
| Destination configurée      | DHCP-SRV-DC01    |
| État du relais              | Actif            |

##### 4.5 Création de l'étendue DHCP sur Windows Server

Une nouvelle étendue DHCP a été créée sur `SRV-DC01`, serveur Windows Server 2025.

| Paramètre             | Valeur                          |
| --------------------- | ------------------------------- |
| Nom de l'étendue      | LAN-ValorElec                   |
| Réseau                | 172.17.101.0/24                 |
| Plage de distribution | 172.17.101.100 à 172.17.101.199 |
| Masque                | 255.255.255.0                   |
| Passerelle            | 172.17.101.254                  |
| Serveur DNS           | 10.2.0.1                        |
| Domaine DNS           | tierslieux86.fr                 |
| État                  | Activée                         |

##### 4.6 Création de la VM cliente ValorElec

Une nouvelle machine virtuelle Windows 11 Pro a été créée.

| Paramètre           | Valeur          |
| ------------------- | --------------- |
| Nom de la VM        | PC-VALORELEC-01 |
| Hyperviseur         | Hyper-V         |
| Système             | Windows 11 Pro  |
| Commutateur virtuel | SW-VALORELEC    |
| Configuration IP    | DHCP            |
| Domaine AD          | tierslieux86.fr |

Après installation de Windows 11, la commande `ipconfig /all` a confirmé l'attribution automatique des paramètres suivants :

| Paramètre    | Valeur obtenue |
| ------------ | -------------- |
| Adresse IPv4 | 172.17.101.101 |
| Masque       | 255.255.255.0  |
| Passerelle   | 172.17.101.254 |
| Serveur DHCP | 10.2.0.1       |
| Serveur DNS  | 10.2.0.1       |

Le fonctionnement du serveur DHCP Windows et du relais DHCP OPNsense a ainsi été validé.

##### 4.7 Configuration du pare-feu OPNsense

Afin de permettre à ValorElec d'utiliser les services mutualisés sans accéder librement aux autres réseaux internes, des règles de filtrage ont été créées sur l'interface `VALORELEC`.

![Règles OPNsense pour le réseau ValorElec](../../images/projet1/OPNsense2.png)

*Règles ValorElec ; la capture montre également les règles SMB vers le serveur de fichiers ajoutées pour la suite du projet.*

Toutes les règles ci-dessous sont :

- activées ;
- configurées en action `Pass` ;
- appliquées en direction entrante (`In`) ;
- configurées en IPv4.

| Service           | Protocole         | Source          | Destination    | Port destination | Objectif                      |
| ----------------- | ----------------- | --------------- | -------------- | ---------------- | ----------------------------- |
| ICMP              | ICMP Echo Request | 172.17.101.0/24 | 172.17.101.254 | Sans objet       | Tester la passerelle          |
| DNS               | TCP/UDP           | 172.17.101.0/24 | 10.2.0.1       | 53               | Résolution DNS                |
| Kerberos          | TCP/UDP           | 172.17.101.0/24 | 10.2.0.1       | 88               | Authentification AD           |
| SMB               | TCP               | 172.17.101.0/24 | 10.2.0.1       | 445              | Accès SMB                     |
| LDAP              | TCP/UDP           | 172.17.101.0/24 | 10.2.0.1       | 389              | Services d'annuaire           |
| RPC               | TCP               | 172.17.101.0/24 | 10.2.0.1       | 135              | Services RPC                  |
| RPC dynamique     | TCP               | 172.17.101.0/24 | 10.2.0.1       | 49152-65535      | Communications RPC dynamiques |
| Kerberos Password | TCP/UDP           | 172.17.101.0/24 | 10.2.0.1       | 464              | Changement de mot de passe    |
| NTP               | UDP               | 172.17.101.0/24 | 10.2.0.1       | 123              | Synchronisation horaire       |

Les ports source sont laissés sur `any`.

Les règles ont été créées en reprenant la configuration des services Active Directory déjà utilisée pour le réseau Bureaux, puis en adaptant l'interface et la source à VALORELEC.

Les règles d'origine du réseau Bureaux n'ont pas été modifiées.

En l'absence d'une règle autorisant d'autres flux, le filtrage par défaut d'OPNsense bloque les communications non autorisées sur cette interface.

##### 4.8 Tests de fonctionnement

Les tests suivants ont été réalisés depuis `PC-VALORELEC-01`.

| Test                                | Résultat observé                                | Validation                              |
| ----------------------------------- | ----------------------------------------------- | --------------------------------------- |
| Attribution DHCP                    | Adresse 172.17.101.101 obtenue                  | Réussi                                  |
| Ping 172.17.101.254                 | Réponses reçues après création de la règle ICMP | Réussi                                  |
| Résolution DNS tierslieux86.fr      | Adresse 10.2.0.1 retournée                      | Réussi                                  |
| Jonction au domaine tierslieux86.fr | Ordinateur intégré à Active Directory           | Réussi                                  |
| Ping 192.168.2.254                  | Aucune réponse                                  | Conforme au filtrage attendu            |
| Ping 10.2.0.1                       | Aucune réponse                                  | ICMP non autorisé par les règles créées |
| Connexion TCP vers 10.2.0.1:445     | TcpTestSucceeded : True                         | Réussi                                  |

La commande PowerShell utilisée pour vérifier l'accès SMB était :

```powershell
Test-NetConnection 10.2.0.1 -Port 445
```

La résolution DNS et la jonction au domaine ont confirmé la disponibilité des services Active Directory nécessaires à ces opérations.

##### 4.9 Bilan de l'adaptation Hyper-V

L'infrastructure virtuelle TiersLieux86 a été étendue pour accueillir ValorElec.

Le nouveau réseau dispose :

- d'un commutateur virtuel dédié ;
- d'une interface OPNsense dédiée ;
- d'un service DHCP assuré par Windows Server ;
- de règles de filtrage autorisant les services mutualisés nécessaires ;
- d'une machine virtuelle Windows 11 intégrée au domaine.

Les tests DHCP, DNS, SMB et de jonction au domaine ont été réalisés avec succès.

#### 5. Organisation Active Directory ValorElec

##### 5.1 Objectif

Intégration des collaborateurs de ValorElec au domaine Active Directory de TiersLieux86.

L'organisation comprend :

- 10 collaborateurs Recherche et Développement ;
- 1 collaborateur Commercial ;
- 8 collaborateurs Direction.

Soit 19 comptes utilisateurs à créer.

L'objectif est de proposer une organisation structurée et d'automatiser son déploiement avec PowerShell.

##### 5.2 Organisation des unités d'organisation

Une OU principale nommée `OU_ValorElec` a été créée à la racine du domaine `tierslieux86.fr`.

Quatre sous-OU ont ensuite été créées automatiquement par script PowerShell.

```text
tierslieux86.fr
└── OU_ValorElec
    ├── OU_RD
    ├── OU_Commercial
    ├── OU_Direction
    └── OU_Groupes
```

Cette organisation permet de séparer les comptes utilisateurs par service et de centraliser les groupes de sécurité.

L'arborescence ci-dessous confirme la création de l'OU `OU_ValorElec` et de ses sous-unités d'organisation dans Active Directory.

![Arborescence Active Directory de ValorElec](images/annuaire-valorelec.png)

##### 5.3 Groupes de sécurité

Trois groupes de sécurité Active Directory ont été créés.

| Groupe                  | Service                    | Membres attendus |
| ----------------------- | -------------------------- | ---------------: |
| GG_ValorElec_RD         | Recherche et Développement |               10 |
| GG_ValorElec_Commercial | Commercial                 |                1 |
| GG_ValorElec_Direction  | Direction                  |                8 |

Ces groupes permettent de regrouper les utilisateurs par service.

##### 5.4 Comptes utilisateurs

Le script PowerShell a créé 19 comptes utilisateurs fictifs.

| Service                    | Identifiants        | Nombre |
| -------------------------- | ------------------- | -----: |
| Recherche et Développement | ve.rd01 à ve.rd10   |     10 |
| Commercial                 | ve.com01            |      1 |
| Direction                  | ve.dir01 à ve.dir08 |      8 |
| **Total**                  |                     | **19** |

Chaque compte a été affecté au groupe de sécurité correspondant à son service.

Un mot de passe temporaire commun a été défini pour faciliter la connexion lors de ma présentation, avec changement obligatoire à la première connexion.

##### 5.5 Automatisation PowerShell

Un script nommé `script_principal.ps1` a été utilisé pour automatiser le déploiement Active Directory de ValorElec.

Le script réalise les opérations suivantes :

1. Chargement du module ActiveDirectory.
2. Vérification de l'existence de l'OU principale.
3. Création des sous-OU manquantes.
4. Création des groupes de sécurité.
5. Création des 19 comptes utilisateurs fictifs.
6. Affectation des comptes dans leurs groupes.
7. Génération d'un document Word contenant les identifiants.
8. Vérification des objets créés.

Le script vérifie l'existence des objets avant création afin de limiter les doublons lors d'une nouvelle exécution.

Il ne supprime aucun objet Active Directory existant.

##### 5.6 Génération du document Word

Un document Word a été généré automatiquement par PowerShell.

Nom du fichier :

`ValorElec-Identifiants-CONFIDENTIEL.docx`

Ce document est destiné à regrouper les identifiants des collaborateurs fictifs et les informations nécessaires à leur première connexion.

Il constitue un livrable distinct de la documentation technique.

##### 5.7 Résultat de l'exécution

Le script PowerShell a été exécuté sur `SRV-DC01`.

Les messages affichés ont confirmé :

- la création des 4 sous-OU ;
- la création des 3 groupes de sécurité ;
- la création des 19 utilisateurs ;
- l'affectation de chaque utilisateur à son groupe ;
- la génération du document Word.

Le script s'est terminé avec le message :

`Déploiement terminé. Vérifiez les OU, les groupes et les 19 comptes dans AD.`

##### 5.8 Validation de l'authentification Active Directory

Un test d'authentification a été réalisé depuis la machine virtuelle `PC-VALORELEC-01`, intégrée au domaine `tierslieux86.fr`.

Le compte `ve.rd01`, créé par le script PowerShell, a été utilisé pour vérifier l'ouverture d'une session Windows.

**Résultats :**

| Test                                             | Résultat |
| ------------------------------------------------ | -------- |
| Présence du compte ve.rd01 dans Active Directory | Validé   |
| Connexion au domaine depuis PC-VALORELEC-01      | Validé   |
| Authentification avec le compte ve.rd01          | Validé   |
| Ouverture d'une session Windows                  | Validé   |
| Changement obligatoire du mot de passe           | validé   |

---

#### 6. Synthèse des tests de validation

Cette section récapitule les vérifications effectuées durant la Mission 1.

| Domaine          | Vérification                                       | Résultat                     |
| ---------------- | -------------------------------------------------- | ---------------------------- |
| Packet Tracer    | Création du VLAN 101                               | Validé                       |
| Packet Tracer    | Attribution DHCP ValorElec                         | Validé                       |
| Packet Tracer    | Routage vers le serveur mutualisé                  | Validé                       |
| Packet Tracer    | ACL d'isolation ValorElec                          | Validé pour les flux testés  |
| Packet Tracer    | Isolation du Wi-Fi visiteurs                       | Validé pour les flux testés  |
| Hyper-V          | Création du commutateur SW-VALORELEC               | Validé                       |
| OPNsense         | Configuration de OPT2 / VALORELEC                  | Validé                       |
| OPNsense         | Configuration du relais DHCP                       | Validé                       |
| Windows Server   | Création de l'étendue DHCP ValorElec               | Validé                       |
| Windows 11       | Attribution automatique de l'adresse IPv4          | Validé                       |
| DNS              | Résolution du domaine tierslieux86.fr              | Validé                       |
| Pare-feu         | Accès TCP 445 au serveur 10.2.0.1                  | Validé                       |
| Pare-feu         | Blocage ICMP vers le réseau Bureaux                | Conforme au résultat attendu |
| Active Directory | Jonction de PC-VALORELEC-01 au domaine             | Validé                       |
| PowerShell       | Création automatisée des OU                        | Validé                       |
| PowerShell       | Création des 3 groupes de sécurité                 | Validé                       |
| PowerShell       | Création des 19 utilisateurs                       | Validé                       |
| PowerShell       | Affectation des utilisateurs aux groupes           | Validé                       |
| PowerShell       | Génération du document Word                        | Validé                       |
| Active Directory | Authentification de ve.rd01                        | Validé                       |
| Active Directory | Changement de mot de passe à la première connexion | Validé                       |

Les tests réalisés confirment le fonctionnement des principaux services nécessaires à l'intégration de ValorElec.

---

#### 7. Livrables de la Mission 1

Les livrables suivants ont été produits dans le cadre de la mission.

| Livrable                      | Description                                       | État                |
| ----------------------------- | ------------------------------------------------- | ------------------- |
| Maquette Cisco Packet Tracer  | Réseau ValorElec et ACL                           | Réalisé             |
| Infrastructure Hyper-V        | Réseau privé SW-VALORELEC et VM cliente           | Réalisé             |
| Configuration OPNsense        | Interface OPT2, relais DHCP et règles de pare-feu | Réalisé             |
| Configuration DHCP            | Étendue LAN-ValorElec sur SRV-DC01                | Réalisé             |
| Organisation Active Directory | OU, groupes et utilisateurs ValorElec             | Réalisé             |
| Script PowerShell             | Automatisation du déploiement Active Directory    | Exécuté avec succès |
| Document Word                 | Identifiants des collaborateurs fictifs           | Généré              |
| Documentation Markdown        | Configurations, tests et bilan                    | Rédigé              |

#### 8. Bilan

La Mission 1 de l'Atelier 2 avait pour objectif de préparer l'infrastructure informatique du site de Chasseneuil à l'arrivée de l'entreprise ValorElec.

Les travaux réalisés ont permis :

- De créer un réseau dédié à ValorElec dans Cisco Packet Tracer.
- De mettre en place des règles de filtrage réseau.
- D'adapter l'infrastructure virtuelle Hyper-V.
- De configurer une nouvelle interface réseau dans OPNsense.
- De fournir un service DHCP au réseau ValorElec.
- D'autoriser les communications nécessaires avec les services mutualisés.
- D'intégrer un poste Windows 11 au domaine Active Directory.
- D'organiser les comptes ValorElec en unités d'organisation et groupes de sécurité.
- D'automatiser la création de 19 utilisateurs avec PowerShell.
- De générer un document Word contenant leurs informations de connexion.

Les tests de connectivité, de résolution DNS, d'authentification au domaine et d'automatisation ont donné les résultats attendus sur les fonctionnalités vérifiées.

##### Conclusion

L'intégration de ValorElec au système d'information de TiersLieux86 a été réalisée dans l'environnement de formation.

La maquette réseau et l'infrastructure virtuelle permettent de démontrer l'ajout d'une entreprise résidente, l'utilisation de services mutualisés et la gestion centralisée des utilisateurs.

<a id="atelier-2-mission-2"></a>

### Mission 2 – Serveur de fichiers iSCSI et étude DFS

#### 1. Présentation de la mission

##### 1.1 Contexte

Dans le cadre du projet TiersLieux86, le client ValorElec souhaite disposer d'un espace de stockage centralisé pour ses documents professionnels.

L'entreprise est composée de trois services :

- Recherche et développement ;
- Commercial ;
- Direction.

Chaque service doit pouvoir stocker et modifier ses fichiers tout en empêchant les utilisateurs des autres services d'y accéder.

La solution doit s'intégrer à l'infrastructure Active Directory existante.

##### 1.2 Objectifs

La mission comporte deux tâches :

**Tâche 1 — Mise en place d'un serveur de fichiers iSCSI**

Déployer un serveur de fichiers utilisant un stockage iSCSI, avec des partages SMB et des autorisations adaptées aux différents services de ValorElec.

**Tâche 2 — Étude DFS**

Étudier les avantages et les inconvénients de l'implémentation d'une racine DFS dédiée au client ValorElec.

##### 1.3 Environnement technique

L'infrastructure est virtualisée avec Microsoft Hyper-V.

| Machine         | Système d'exploitation          | Adresse IPv4                | Fonction                      |
| --------------- | ------------------------------- | --------------------------- | ----------------------------- |
| FW-CHASSENEUIL  | OPNsense                        | 10.2.0.254 / 172.17.101.254 | Routage et pare-feu           |
| SRV-DC01        | Windows Server 2025             | 10.2.0.1                    | Active Directory, DNS et DHCP |
| SRV-TRUENAS01   | TrueNAS SCALE Community 25.10.8 | 10.2.0.3                    | Stockage iSCSI                |
| SRV-FICHIERS-01 | Windows Server 2025             | 10.2.0.4                    | Serveur de fichiers SMB       |
| PC-VALORELEC-01 | Windows 11                      | 172.17.101.101              | Poste client de test          |

**Domaine Active Directory :** `tierslieux86.fr`

##### 1.4 Architecture réseau

Deux réseaux sont utilisés pour cette mission :

| Réseau    | Adresse         | Passerelle     | Usage                        |
| --------- | --------------- | -------------- | ---------------------------- |
| SERVEURS  | 10.2.0.0/24     | 10.2.0.254     | Serveurs de l'infrastructure |
| VALORELEC | 172.17.101.0/24 | 172.17.101.254 | Postes clients ValorElec     |

Les communications entre les réseaux sont contrôlées par OPNsense.

Architecture logique :

```text
                     HYPER-V
                        |
                 FW-CHASSENEUIL
                    OPNsense
                        |
           +------------+-------------+
           |                          |
     Réseau SERVEURS            Réseau VALORELEC
      10.2.0.0/24               172.17.101.0/24
           |                          |
     +-----+------+             PC-VALORELEC-01
     |     |      |             172.17.101.101
     |     |      |
   SRV-  SRV-   SRV-
   DC01  TRUENAS01 FICHIERS-01
   .1    .3       .4
          |        |
          +--iSCSI-+
                   |
              Partage SMB
              \\SRV-FICHIERS-01\valorelec
```

Le serveur TrueNAS fournit un disque iSCSI au serveur Windows.

Le serveur Windows utilise ce disque pour héberger les fichiers, puis les partage aux utilisateurs via SMB.

---

#### 2. Déploiement du serveur TrueNAS

##### 2.1 Création de la machine virtuelle

Une machine virtuelle nommée `SRV-TRUENAS01` a été créée sous Hyper-V.

Configuration :

| Élément           | Configuration                   |
| ----------------- | ------------------------------- |
| Nom               | SRV-TRUENAS01                   |
| Hyperviseur       | Hyper-V                         |
| Génération        | 2                               |
| Mémoire RAM       | 8 Go                            |
| Disque système    | 32 Go                           |
| Disque de données | 20 Go                           |
| Système           | TrueNAS SCALE Community 25.10.8 |
| Réseau            | SW-SERVEURS                     |
| Adresse IPv4      | 10.2.0.3/24                     |

##### 2.2 Configuration réseau

Une adresse IPv4 statique a été configurée sur l'interface `eth0` :

```text
Adresse IPv4 : 10.2.0.3
Masque       : 255.255.255.0
Passerelle   : 10.2.0.254
```

L'interface d'administration Web est accessible depuis :

```text
http://10.2.0.3
```

##### 2.3 Création du pool ZFS

Un disque virtuel de 20 Go a été ajouté à la machine virtuelle.

Un pool ZFS nommé `POOL_VALORELEC` a ensuite été créé.

![Pool et volume ValorElec dans TrueNAS](../../images/projet1/TrueNas.png)

*Pool de stockage et volume iSCSI ValorElec dans TrueNAS.*

| Paramètre                  | Valeur         |
| -------------------------- | -------------- |
| Pool                       | POOL_VALORELEC |
| Type                       | Stripe         |
| Nombre de disques          | 1              |
| Capacité du disque virtuel | 20 Go          |

##### 2.4 Création du volume ZFS

Un volume de type Zvol a été créé pour le stockage iSCSI.

| Paramètre        | Valeur         |
| ---------------- | -------------- |
| Nom              | ZVOL_VALORELEC |
| Pool             | POOL_VALORELEC |
| Taille           | 10 GiB         |
| Provisionnement  | Thick          |
| Compression      | LZ4            |
| Taille des blocs | 16 KiB         |
| Chiffrement      | Désactivé      |

Le Zvol sera présenté au serveur Windows comme un disque de stockage.

---

#### 3. Configuration iSCSI sur TrueNAS

##### 3.1 Principe

iSCSI permet de transporter des commandes de stockage SCSI sur un réseau IP.

Dans notre infrastructure :

- TrueNAS joue le rôle de **cible iSCSI (Target)** ;
- Windows Server joue le rôle d'**initiateur iSCSI (Initiator)**.

Le disque est présenté au serveur Windows comme un disque local, bien que les données soient stockées sur TrueNAS.

##### 3.2 Création de la cible iSCSI

La configuration iSCSI a été réalisée depuis l'interface Web de TrueNAS.

| Paramètre             | Valeur                                    |
| --------------------- | ----------------------------------------- |
| Nom de la cible       | ext-valorelec                             |
| IQN                   | iqn.2005-10.org.freenas.ctl:ext-valorelec |
| Extent                | ext-valorelec                             |
| Stockage utilisé      | ZVOL_VALORELEC                            |
| Adresse du portail    | 10.2.0.3                                  |
| Port                  | TCP 3260                                  |
| Plateforme de partage | Modern OS                                 |

Le service iSCSI a été activé avec démarrage automatique.

##### 3.3 Sécurité iSCSI

La configuration du laboratoire repose sur un réseau de serveurs dédié.

Aucune authentification CHAP n'a été configurée lors de la mise en place initiale.

Pour une utilisation en production, il serait recommandé de :

- Restreindre les initiateurs autorisés ;
- Mettre en place une authentification CHAP lorsque cela est approprié ;
- Isoler les communications iSCSI ;
- Contrôler les accès réseau au port TCP 3260 ;
- Prévoir une supervision et une politique de sauvegarde.

---

#### 4. Déploiement du serveur de fichiers Windows

##### 4.1 Création de la machine virtuelle

Une deuxième machine virtuelle a été créée sous Hyper-V.

| Élément        | Configuration       |
| -------------- | ------------------- |
| Nom            | SRV-FICHIERS-01     |
| Système        | Windows Server 2025 |
| Adresse IPv4   | 10.2.0.4/24         |
| Passerelle     | 10.2.0.254          |
| DNS            | 10.2.0.1            |
| Domaine        | tierslieux86.fr     |
| Réseau Hyper-V | SW-SERVEURS         |

Le serveur a été intégré au domaine Active Directory `tierslieux86.fr`.

##### 4.2 Connexion au stockage iSCSI

Depuis Windows Server, l'outil **Initiateur iSCSI** a été ouvert.

La cible TrueNAS a été recherchée à l'adresse :

```text
10.2.0.3
```

La cible suivante a été détectée :

```text
iqn.2005-10.org.freenas.ctl:ext-valorelec
```

Une connexion iSCSI a ensuite été établie.

**Résultat :** la cible apparaît avec l'état `Connecté`.

##### 4.3 Initialisation du disque

Depuis l'outil **Gestion des disques** de Windows Server :

1. Le disque iSCSI a été détecté.
2. Le disque a été initialisé au format GPT.
3. Un volume NTFS a été créé.
4. Une lettre de lecteur lui a été attribuée.

Configuration obtenue :

| Paramètre           | Valeur          |
| ------------------- | --------------- |
| Disque              | Disque 1        |
| Capacité            | Environ 9,98 Go |
| Table de partition  | GPT             |
| Système de fichiers | NTFS            |
| Lettre              | E:              |
| Nom du volume       | DATA_VALORELEC  |

Le stockage est désormais utilisable par Windows Server.

---

#### 5. Configuration du serveur de fichiers SMB

##### 5.1 Installation du rôle

Le rôle **Serveur de fichiers** a été installé depuis le Gestionnaire de serveur Windows.

Ce rôle permet de proposer des partages de fichiers SMB aux utilisateurs du domaine.

##### 5.2 Création du dossier principal

Le dossier suivant a été créé sur le disque iSCSI :

```text
E:\ValorElec
```

Trois sous-dossiers ont été créés :

```text
E:\ValorElec
│
├── Recherche
│
├── Commercial
│
└── Direction
```

Chaque sous-dossier correspond à un service de ValorElec.

##### 5.3 Création du partage SMB

Un partage SMB a été créé depuis le Gestionnaire de serveur.

| Paramètre      | Valeur       |
| -------------- | ------------ |
| Nom du partage | valorelec    |
| Chemin local   | E:\ValorElec |
| Protocole      | SMB          |
| Port réseau    | TCP 445      |

Chemin d'accès réseau :

```text
\\SRV-FICHIERS-01\valorelec
```

Les autorisations NTFS complètent les autorisations du partage SMB.

**Principe :** les permissions effectives lors d'un accès réseau sont limitées par les permissions du partage et par les permissions NTFS.

##### 5.4 Gestion des autorisations

La gestion des droits repose sur le principe **AGDLP** :

```text
A : Accounts (comptes utilisateurs)
G : Global Groups (groupes globaux)
DL : Domain Local Groups (groupes locaux de domaine)
P : Permissions (autorisations)
```

Organisation retenue :

```text
Utilisateur AD
      |
      v
Groupe global (GG)
      |
      v
Groupe local de domaine (DL)
      |
      v
Permission NTFS
```

Cette organisation permet de gérer les droits par groupes plutôt que de multiplier les autorisations individuelles.

##### 5.5 Groupes Active Directory

Les groupes globaux existants sont :

| Groupe global           | Service                    |
| ----------------------- | -------------------------- |
| GG_ValorElec_RD         | Recherche et développement |
| GG_ValorElec_Commercial | Commercial                 |
| GG_ValorElec_Direction  | Direction                  |

Les groupes locaux de domaine utilisés sont :

| Groupe local de domaine   | Rôle                                 |
| ------------------------- | ------------------------------------ |
| DL_ValorElec_Commun       | Lecture du dossier principal         |
| DL_ValorElec_RD_M         | Modification du dossier Recherche    |
| DL_ValorElec_Commercial_M | Modification du dossier Commercial   |
| DL_ValorElec_Direction_M  | Modification du dossier Direction    |
| DL_ValorElec_Admin_F      | Administration du stockage ValorElec |

Les groupes globaux des trois services sont membres du groupe `DL_ValorElec_Commun`.

Chaque groupe global de service est également membre du groupe local de domaine correspondant à son dossier.

L'administration est réalisée par des groupes de sécurité, sans attribuer de permissions NTFS individuelles aux administrateurs.

##### 5.6 Autorisations NTFS du dossier principal

Sur `E:\ValorElec`, les permissions suivantes ont été configurées :

| Groupe               | Permission           | Application                        |
| -------------------- | -------------------- | ---------------------------------- |
| SYSTEM               | Contrôle total       | Dossier, sous-dossiers et fichiers |
| Administrateurs      | Contrôle total       | Dossier, sous-dossiers et fichiers |
| DL_ValorElec_Admin_F | Contrôle total       | Dossier, sous-dossiers et fichiers |
| DL_ValorElec_Commun  | Lecture et exécution | Ce dossier seulement               |

L'objectif est de permettre aux utilisateurs de parcourir le dossier principal, sans pouvoir y modifier directement des fichiers.

##### 5.7 Autorisations NTFS des services

| Dossier    | Groupe                    | Permission   |
| ---------- | ------------------------- | ------------ |
| Recherche  | DL_ValorElec_RD_M         | Modification |
| Commercial | DL_ValorElec_Commercial_M | Modification |
| Direction  | DL_ValorElec_Direction_M  | Modification |

Les groupes d'administration et `SYSTEM` conservent leurs droits sur les sous-dossiers.

Les utilisateurs ne doivent pouvoir modifier que les fichiers appartenant à leur service.

##### 5.8 Principe de moindre privilège

La configuration respecte le principe du moindre privilège :

- Les droits sont accordés aux groupes AD appropriés ;
- Chaque service dispose d'un espace dédié ;
- Les utilisateurs ne reçoivent pas de droits administratifs ;
- Les administrateurs sont gérés par groupes ;
- Les accès aux dossiers des autres services sont refusés.

---

#### 6. Configuration du pare-feu

##### 6.1 Routage entre les réseaux

Les utilisateurs ValorElec sont situés sur le réseau :

```text
172.17.101.0/24
```

Le serveur de fichiers est situé sur le réseau :

```text
10.2.0.0/24
```

Les communications transitent par le pare-feu OPNsense `FW-CHASSENEUIL`.

##### 6.2 Règle OPNsense pour le partage SMB

Une règle a été ajoutée sur l'interface VALORELEC pour permettre l'accès au serveur de fichiers.

| Paramètre           | Configuration                                |
| ------------------- | -------------------------------------------- |
| Équipement          | FW-CHASSENEUIL                               |
| Interface           | VALORELEC                                    |
| Action              | Autoriser                                    |
| Direction           | Entrante                                     |
| Protocole           | TCP                                          |
| Source              | 172.17.101.0/24                              |
| Destination         | 10.2.0.4                                     |
| Port de destination | 445                                          |
| Objectif            | Autoriser l'accès SMB au serveur de fichiers |

Cette règle autorise les clients du réseau ValorElec à accéder au partage SMB.

Elle ne donne pas accès à l'ensemble des ports du serveur.

##### 6.3 Pare-feu Windows Server

Le serveur Windows doit également autoriser les communications SMB entrantes sur le port TCP 445.

La connectivité SMB a été validée depuis le poste client.

Les autorisations de partage et les permissions NTFS restent nécessaires pour contrôler l'accès aux fichiers.

##### 6.4 Séparation des flux

Les flux sont séparés selon leur objectif :

| Flux                                | Destination | Usage                     |
| ----------------------------------- | ----------- | ------------------------- |
| Clients ValorElec → SRV-DC01        | 10.2.0.1    | Services Active Directory |
| Clients ValorElec → SRV-FICHIERS-01 | 10.2.0.4    | Partage SMB               |
| SRV-FICHIERS-01 → SRV-TRUENAS01     | 10.2.0.3    | Stockage iSCSI            |

Cette séparation facilite la maintenance et le contrôle des accès réseau.

---

#### 7. Tests de fonctionnement

##### 7.1 Validation du stockage iSCSI

| Test                                  | Résultat |
| ------------------------------------- | -------- |
| Accès à l'interface Web TrueNAS       | Validé   |
| Création du pool ZFS                  | Validé   |
| Création du Zvol                      | Validé   |
| Démarrage du service iSCSI            | Validé   |
| Découverte de la cible depuis Windows | Validé   |
| Connexion à la cible iSCSI            | Validé   |
| Détection du disque dans Windows      | Validé   |
| Création du volume NTFS E:            | Validé   |

##### 7.2 Validation du partage SMB

Le partage suivant a été utilisé pour les tests :

```text
\\SRV-FICHIERS-01\valorelec
```

L'accès a été testé depuis `PC-VALORELEC-01`, à l'aide de comptes Active Directory des différents services.

##### 7.3 Tests des autorisations

###### Service Commercial

Compte utilisé : `ve.com01`

| Test                                     | Résultat  |
| ---------------------------------------- | --------- |
| Connexion au partage SMB                 | Validé    |
| Accès au dossier Commercial              | Autorisé  |
| Création d'un fichier dans Commercial    | Autorisée |
| Suppression d'un fichier dans Commercial | Autorisée |
| Accès au dossier Recherche               | Refusé    |
| Accès au dossier Direction               | Refusé    |

**Conclusion :** le compte Commercial ne peut modifier que les fichiers de son service.

###### Service Recherche

Compte utilisé : `ve.rd01`

| Test                                | Résultat   |
| ----------------------------------- | ---------- |
| Accès au dossier Recherche          | Autorisé   |
| Création et suppression de fichiers | Autorisées |
| Accès au dossier Commercial         | Refusé     |
| Accès au dossier Direction          | Refusé     |

**Conclusion :** le compte Recherche dispose des permissions attendues.

###### Service Direction

Compte utilisé : `ve.dir01`

| Test                                | Résultat   |
| ----------------------------------- | ---------- |
| Accès au dossier Direction          | Autorisé   |
| Création et suppression de fichiers | Autorisées |
| Accès au dossier Commercial         | Refusé     |
| Accès au dossier Recherche          | Refusé     |

**Conclusion :** le compte Direction dispose des permissions attendues.

##### 7.4 Bilan des tests

| Service    | Accès au dossier autorisé | Modification des fichiers | Isolation des autres services |
| ---------- | ------------------------- | ------------------------- | ----------------------------- |
| Commercial | OK                        | OK                        | OK                            |
| Recherche  | OK                        | OK                        | OK                            |
| Direction  | OK                        | OK                        | OK                            |

Les tests confirment que :

- Le stockage iSCSI fonctionne ;
- Le serveur Windows accède au disque distant ;
- Le partage SMB est accessible depuis le réseau ValorElec ;
- Les autorisations NTFS sont appliquées correctement ;
- Les trois services sont isolés les uns des autres.

---

#### 8. Étude de l'implémentation d'une racine DFS dédiée à ValorElec

**Projet :** TiersLieux86 — Atelier 2, Mission 2  
**Client :** ValorElec  
**Nature du livrable :** étude technique (avantages et inconvénients)

##### 8.1. Objet et périmètre de l'étude

L'objectif est d'examiner ce qu'apporterait un espace de noms DFS propre à ValorElec.

L'étude porte principalement sur **DFS Namespaces (DFS-N)**, qui fournit la racine DFS. **DFS Replication (DFS-R)** est présenté comme une fonctionnalité complémentaire, distincte de la racine.

Il s'agit d'une **étude de faisabilité et d'opportunité**, et non d'un compte rendu d'installation.

##### 8.2. État de l'infrastructure existante

L'environnement repose sur le domaine Active Directory `tierslieux86.fr` et sur les machines suivantes :

| Équipement        | Adresse                         | Rôle                                     |
| ----------------- | ------------------------------- | ---------------------------------------- |
| `SRV-DC01`        | `10.2.0.1`                      | Active Directory et DNS                  |
| `SRV-TRUENAS01`   | `10.2.0.3`                      | Stockage iSCSI                           |
| `SRV-FICHIERS-01` | `10.2.0.4`                      | Serveur Windows Server 2025, partage SMB |
| `FW-CHASSENEUIL`  | `10.2.0.254` / `172.17.101.254` | Routage et filtrage OPNsense             |
| `PC-VALORELEC-01` | `172.17.101.101`                | Poste client de validation               |

Le stockage est fourni en iSCSI par TrueNAS au serveur `SRV-FICHIERS-01`, qui expose le dossier `E:\ValorElec` sous le partage :

```text
\\SRV-FICHIERS-01\valorelec
├── Recherche
├── Commercial
└── Direction
```

Les autorisations sont gérées par groupes Active Directory selon la méthode **AGDLP**, avec des droits NTFS différents selon le service. Les accès SMB et l'isolation entre les trois services ont été testés avec succès.

**Constat :** il n'existe actuellement qu'un seul serveur Windows hébergeant le partage ValorElec. Le nom de ce serveur apparaît dans le chemin UNC utilisé pour accéder aux données.

##### 8.3. Fonctionnement d'une racine DFS

###### 8.3.1. Définition de DFS-N

**DFS-N (Distributed File System Namespaces)** est un service de rôle de Windows Server qui présente des partages réseau sous une arborescence logique commune.

Les dossiers peuvent physiquement se trouver sur un ou plusieurs serveurs, mais les utilisateurs consultent un chemin d'accès uniforme.

Une racine DFS est le **point d'entrée** de cet espace de noms.

Deux types d'espaces de noms existent :

- **Autonome :** chemin dépendant d'un serveur, par exemple `\\SERVEUR\Partages` ; il n'est pas intégré comme espace de noms de domaine dans Active Directory.
- **Basé sur un domaine :** chemin utilisant le nom du domaine, par exemple `\\tierslieux86.fr\ValorElec` ; les informations de l'espace de noms sont stockées dans Active Directory.

###### 8.3.2. Chemin DFS envisagé

L'organisation suivante est une **proposition théorique**, non déployée :

```text
Racine DFS de domaine : \\tierslieux86.fr\ValorElec
       |
       +-- Fichiers   (lien DFS)
              |
              +--> Cible SMB : \\SRV-FICHIERS-01\valorelec
                       |
                       +-- Recherche
                       +-- Commercial
                       +-- Direction
```

L'utilisateur accéderait ainsi au dossier Commercial par :

```text
\\tierslieux86.fr\ValorElec\Fichiers\Commercial
```

La destination réelle resterait :

```text
\\SRV-FICHIERS-01\valorelec\Commercial
```

La racine DFS ne remplace pas le partage SMB, le stockage iSCSI ni les permissions NTFS : elle ajoute une **couche logique de présentation des chemins réseau**.

###### 8.3.3. Comment le client trouve-t-il le serveur ?

1. L'utilisateur ouvre un chemin situé sous la racine DFS.
2. Le poste Windows obtient une **référence DFS** contenant une ou plusieurs destinations réseau configurées.
3. Le client sélectionne une destination selon l'ordre des références et les paramètres DFS.
4. L'accès aux fichiers s'effectue ensuite directement en **SMB** vers le serveur cible, sous réserve des autorisations de partage et NTFS.

Si plusieurs destinations sont configurées pour un même lien, DFS-N peut tenir compte des **sites Active Directory**, des coûts de sites et des priorités définies par l'administrateur.

Il ne s'agit toutefois **pas d'un répartiteur de charge dynamique**.

##### 8.4. Avantages d'une racine DFS dédiée

| Avantage                                | Intérêt concret pour ValorElec                                                                                                                 |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Chemin stable**                       | L'adresse `\\tierslieux86.fr\ValorElec\...` peut rester identique même si le partage est déplacé vers un autre serveur.                        |
| **Centralisation des accès**            | Les partages ValorElec sont regroupés sous une racine logique propre au client.                                                                |
| **Maintenance et migration facilitées** | Lors d'une migration, l'administrateur peut modifier une cible DFS plutôt que de modifier tous les raccourcis et chemins diffusés.             |
| **Intégration au domaine**              | Une racine DFS de domaine s'appuie sur l'Active Directory déjà présent.                                                                        |
| **Évolution multisite possible**        | Plusieurs cibles peuvent être proposées, avec des préférences selon les sites AD, si l'architecture et la cohérence des données le permettent. |
| **Compatibilité avec les GPO**          | Une GPO peut monter un lecteur réseau pointant vers le chemin DFS, sans exposer le nom physique du serveur de fichiers.                        |

L'intérêt principal est donc **l'indépendance entre le chemin présenté aux utilisateurs et l'emplacement réel du partage**.

##### 8.5. Inconvénients, contraintes et risques

| Inconvénient ou limite                       | Conséquence pour ValorElec                                                                                                                   |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Complexité supplémentaire**                | Il faut administrer et dépanner l'espace de noms DFS en plus du serveur SMB, d'AD et du DNS.                                                 |
| **Dépendance à l'infrastructure de domaine** | Les opérations de découverte et de gestion d'une racine de domaine reposent sur les services AD/DNS ; les pannes peuvent compliquer l'accès. |
| **Dépannage moins direct**                   | Le chemin affiché ne révèle pas immédiatement le serveur réellement contacté ; il faut vérifier les références DFS.                          |
| **Absence de redondance des données**        | Avec une seule cible SMB, DFS-N ne protège pas contre la panne de `SRV-FICHIERS-01` ou du stockage iSCSI.                                    |
| **Disponibilité de la racine à prévoir**     | Pour rendre la racine elle-même plus disponible, plusieurs serveurs d'espace de noms peuvent être nécessaires.                               |
| **Travail initial de migration**             | Les lecteurs montés par GPO et les raccourcis existants doivent être adaptés au nouveau chemin DFS au moins une fois.                        |
| **Choix d'un serveur spécifique**            | Un administrateur souhaitant intervenir sur une machine précise doit utiliser son chemin UNC direct ou une entrée DFS distincte.             |

**Point essentiel :** DFS-N ne duplique pas les données, ne remplace pas les sauvegardes et ne rend pas automatiquement un serveur de fichiers hautement disponible.

##### 8.6. Différence entre DFS-N et DFS-R

| Élément                              | DFS-N                                 | DFS-R                                         |
| ------------------------------------ | ------------------------------------- | --------------------------------------------- |
| Fonction principale                  | Présenter des chemins réseau logiques | Répliquer des dossiers entre serveurs Windows |
| Fournit une racine DFS               | **Oui**                               | **Non**                                       |
| Copie les fichiers                   | Non                                   | Oui                                           |
| Oriente les clients vers une cible   | Oui, par références DFS               | Non                                           |
| Fonctionne indépendamment de l'autre | Oui                                   | Oui                                           |
| Assure une sauvegarde                | Non                                   | Non                                           |

**DFS-R (DFS Replication)** permet de répliquer automatiquement des dossiers entre plusieurs serveurs Windows.

Ses limites doivent être prises en compte :

- La réplication n'est **pas instantanée**.
- Les fichiers verrouillés exclusivement ne sont pas répliqués tant que le verrou empêche leur lecture.
- Les suppressions et certaines erreurs peuvent se propager aux autres copies.
- DFS-R ne fournit pas de **verrouillage distribué** entre plusieurs serveurs : des modifications concurrentes sur deux copies peuvent provoquer des conflits.
- Il ne remplace pas une solution de **sauvegarde et de restauration**.

**Dans l'infrastructure actuelle**, DFS-R n'a pas de rôle immédiat : un seul serveur Windows héberge les fichiers.

Mettre en place DFS-R exigerait au minimum une autre destination de stockage et un serveur Windows supplémentaire, ainsi qu'une étude de la cohérence des fichiers et des sauvegardes.

##### 8.7. Cas d'usage multisite : exemple hypothétique

Supposons que ValorElec dispose ultérieurement de deux sites : **Site1** et **Site2**, avec un serveur de fichiers par site.

Si les serveurs hébergent **des copies cohérentes du même dossier Commercial**, un lien DFS-N pourrait présenter les deux cibles :

```text
\\tierslieux86.fr\ValorElec\Commercial
   |-- \\SRV-FICHIERS01\Commercial  (Site1)
   +-- \\SRV-FICHIERS02\Commercial  (Site2)
```

Avec une configuration adaptée des sites AD et des références DFS, le client pourrait privilégier une cible de son site.

**DFS-N ne synchronise cependant pas le contenu des deux dossiers** : la cohérence des copies doit être organisée séparément, éventuellement par DFS-R si les usages s'y prêtent.

Si les deux serveurs possèdent **des données différentes**, il serait préférable de prévoir des entrées DFS distinctes plutôt que de présenter les deux dossiers comme interchangeables.

Pour atteindre un serveur précis, l'administrateur conserverait la possibilité d'utiliser son UNC direct.

##### 8.8. Conditions à étudier avant une éventuelle implémentation

Si une mise en place était décidée dans un projet ultérieur, les points suivants devraient être vérifiés :

1. **Choix du type de racine :** une racine de domaine `\\tierslieux86.fr\ValorElec` serait adaptée à l'AD existant.
2. **Hébergement :** installation du rôle _Espaces de noms DFS_ sur un serveur Windows autorisé à héberger la racine.
3. **Cibles :** association du lien `Fichiers` au partage SMB existant `\\SRV-FICHIERS-01\valorelec`.
4. **Sécurité :** conservation des autorisations de partage, des permissions NTFS et des groupes AGDLP ; vérification des droits de gestion de DFS.
5. **Réseau :** vérification de la résolution DNS, des communications AD et des flux SMB nécessaires entre les clients et la cible.
6. **Déploiement utilisateur :** adaptation éventuelle de la GPO de lecteurs réseau, suivie de tests avec les trois services ValorElec.
7. **Continuité :** distinction entre disponibilité de la racine DFS et disponibilité des serveurs contenant réellement les fichiers.
8. **Exploitation :** documentation des cibles, des procédures de migration, du dépannage et des sauvegardes.

##### 8.9. Synthèse comparative appliquée à ValorElec

| Critère                                           | Partage SMB actuel                | Avec une racine DFS-N de domaine                                        |
| ------------------------------------------------- | --------------------------------- | ----------------------------------------------------------------------- |
| Accès utilisateur                                 | `\\SRV-FICHIERS-01\valorelec`     | `\\tierslieux86.fr\ValorElec\Fichiers`                                  |
| Stockage des données                              | TrueNAS iSCSI + Windows NTFS      | **Inchangé**                                                            |
| Permissions                                       | Groupes AD, partage SMB et NTFS   | **Inchangées**                                                          |
| Montage d'un lecteur par GPO                      | Possible                          | Possible                                                                |
| Changement de serveur                             | Mise à jour des chemins concernés | Mise à jour des cibles DFS, sous réserve de préparer le nouveau partage |
| Charge d'administration                           | Plus faible                       | Plus élevée                                                             |
| Protection contre la panne du serveur de fichiers | Non                               | Non, avec une seule cible                                               |
| Intérêt avec un seul serveur                      | Solution simple et opérationnelle | Gain surtout organisationnel et pour les migrations futures             |

##### 8.10. Conclusion de l'étude

L'étude met en évidence qu'une **racine DFS de domaine dédiée à ValorElec** apporterait principalement une **adresse réseau stable**, une organisation logique des accès et une meilleure souplesse lors des futures migrations du serveur de fichiers.

En contrepartie, l'infrastructure actuelle comporte **un seul serveur de fichiers**, et les utilisateurs peuvent déjà accéder au partage SMB, y compris par lecteur réseau monté via GPO.

Dans ce contexte, DFS-N ajouterait une couche d'administration sans améliorer à lui seul la disponibilité des données.

DFS-R constitue une fonction distincte de réplication, qui pourrait présenter un intérêt dans une architecture future à plusieurs serveurs ou sites, mais avec des contraintes de synchronisation, de conflits et de sauvegarde.

**Bilan :** l'implémentation d'une racine DFS pour ValorElec est techniquement envisageable et présente des avantages d'organisation et d'évolution, mais ses bénéfices immédiats doivent être mis en balance avec son coût d'administration.

L'étude ne conclut pas à une obligation de déployer DFS.

##### 8.11. Sources techniques

- **Microsoft Learn**, [DFS Namespaces overview](https://learn.microsoft.com/en-us/windows-server/storage/dfs-namespaces/dfs-overview).
- **Microsoft Learn**, [Create a DFS Namespace](https://learn.microsoft.com/en-us/windows-server/storage/dfs-namespaces/create-a-dfs-namespace).
- **Microsoft Learn**, [Choose a Namespace Type](https://learn.microsoft.com/en-us/windows-server/storage/dfs-namespaces/choose-a-namespace-type).
- **Microsoft Learn**, [Set the Ordering Method for Targets in Referrals](https://learn.microsoft.com/en-us/windows-server/storage/dfs-namespaces/set-the-ordering-method-for-targets-in-referrals).
- **Microsoft Learn**, [DFS Replication overview](https://learn.microsoft.com/fr-fr/windows-server/storage/dfs-replication/dfs-replication-overview).
- **Microsoft Learn**, [Comprendre l'absence de verrouillage de fichiers distribués dans DFSR](https://learn.microsoft.com/fr-fr/windows-server/troubleshoot/understanding-the-lack-of-distributed-file-locking-in-dfsr).

---

#### 9. Sécurité et limites de l'architecture

##### 9.1 Points de sécurité mis en place

La solution intègre :

- Une authentification des utilisateurs par Active Directory ;
- Des groupes de sécurité organisés selon la méthode AGDLP ;
- Des autorisations NTFS spécifiques à chaque service ;
- Un contrôle des flux réseau par OPNsense ;
- Une séparation entre serveur de stockage et serveur de fichiers ;
- Une administration reposant sur des groupes plutôt que sur des comptes individuels.

##### 9.2 Limites identifiées

**Stockage sans redondance**

Le pool TrueNAS utilise un seul disque. Une panne de ce disque entraînerait une indisponibilité des données.

**Serveur de fichiers unique**

Le partage SMB repose sur `SRV-FICHIERS-01`. Son indisponibilité empêcherait les utilisateurs d'accéder aux fichiers.

**Absence de sauvegarde dédiée validée**

Aucun dispositif de sauvegarde et de restauration des données ValorElec n'a encore été testé dans cette mission.

**Sécurité iSCSI perfectible**

L'accès iSCSI pourrait être renforcé par des restrictions réseau et une authentification adaptée.

**DFS non déployé**

---

#### 10. Conclusion

La Mission 2 de l'Atelier 2 du projet TiersLieux86 a permis de répondre aux deux objectifs demandés par le CNED pour le client ValorElec.

##### 10.1. Mise en place du serveur de fichiers iSCSI

Un serveur TrueNAS SCALE a été déployé sous Hyper-V afin de fournir un stockage iSCSI à `SRV-FICHIERS-01`, fonctionnant sous Windows Server 2025.

Le stockage a été initialisé en NTFS, puis utilisé pour héberger le partage SMB `\\SRV-FICHIERS-01\valorelec`.

Trois dossiers ont été créés : `Recherche`, `Commercial` et `Direction`.

Les autorisations ont été configurées à l'aide des groupes Active Directory selon la méthode AGDLP, afin de garantir une séparation des accès entre les services.

Les tests réalisés avec les comptes `ve.rd01`, `ve.com01` et `ve.dir01` ont confirmé :

- L'accès au partage SMB depuis le réseau ValorElec ;
- La création et la suppression de fichiers dans le dossier autorisé ;
- Le refus d'accès aux dossiers des autres services ;
- Le bon fonctionnement du stockage iSCSI et des permissions NTFS.

**La mise en place du serveur de fichiers iSCSI est donc réalisée et validée.**

---

##### 10.2. Étude de l'implémentation d'une racine DFS

Une étude technique a été réalisée sur l'intérêt d'une racine DFS dédiée à ValorElec.

L'analyse a permis de distinguer :

- **DFS-N**, qui permet de regrouper les partages sous un chemin réseau logique indépendant du nom du serveur ;
- **DFS-R**, qui permet de répliquer des fichiers entre plusieurs serveurs Windows.

L'étude a mis en évidence les avantages d'une racine DFS, notamment la centralisation des accès, la simplification des migrations et les possibilités d'évolution vers une architecture multisite.

Elle a également identifié plusieurs inconvénients : complexité d'administration supplémentaire, dépendance aux services de domaine et absence de haute disponibilité automatique avec une seule cible de stockage.

---

<a id="atelier-2-mission-3"></a>

### Mission 3 – Sécurisation des partages

**Projet :** TiersLieux86 — BTS SIO, option SISR  
**Entreprise concernée :** ValorElec  
**Objet :** Gestion des dossiers et automatisation des autorisations NTFS par PowerShell

#### 1. Contexte et objectifs

La Mission 3 demande de configurer le serveur de fichiers pour sécuriser les partages de ValorElec. Selon l'énoncé du CNED, elle comporte deux tâches :

1. Présenter sous forme de tableau les utilisateurs, groupes et droits associés aux partages (à l'aide du modèle Excel proposé).
2. Écrire un script PowerShell permettant d'automatiser la mise en place de la sécurité sur les partages.

La solution retenue repose sur la séparation des droits par groupes Active Directory et sur un **script interactif** permettant d'attribuer les permissions NTFS à un ou plusieurs groupes de domaine local (DL) pour un dossier choisi.

> **Périmètre du script final :** gestion des dossiers et des autorisations **NTFS**. La création et les autorisations du partage **SMB** principal ont été configurées et contrôlées séparément ; elles ne sont pas modifiées par ce script.

#### 2. Environnement technique

| Élément                  | Configuration                                                                              |
| ------------------------ | ------------------------------------------------------------------------------------------ |
| Domaine Active Directory | `tierslieux86.fr`                                                                          |
| Nom NetBIOS du domaine   | `TIERSLIEUX86`                                                                             |
| Contrôleur de domaine    | `SRV-DC01`                                                                                 |
| Serveur de fichiers      | `SRV-FICHIERS-01`                                                                          |
| Volume de données        | `E:` (`DATA_VALORELEC`)                                                                    |
| Racine des dossiers      | `E:\ValorElec`                                                                             |
| Dossiers métiers         | `Commercial`, `Direction`, `Recherche`                                                     |
| Partage existant         | `\\SRV-FICHIERS-01\ValorElec`                                                              |
| Script final             | `ValorElec-Gestion-Dossiers.ps1`                                                           |
| Exécution prévue         | Sur `SRV-FICHIERS-01`, dans une console PowerShell disposant des droits requis             |
| Prérequis                | Module PowerShell `ActiveDirectory`, accès à l'AD et autorisation de modifier les ACL NTFS |

##### 2.1 Arborescence

```text
E:\ValorElec\
├── Commercial\
├── Direction\
└── Recherche\
```

##### 2.2 Groupes de sécurité utilisés

| Dossier      | Groupe de domaine local (DL) métier | Droits NTFS métier observés avant automatisation |
| ------------ | ----------------------------------- | ------------------------------------------------ |
| `Commercial` | `DL_ValorElec_Commercial`           | Modification                                     |
| `Direction`  | `DL_ValorElec_Direction`            | Modification                                     |
| `Recherche`  | `DL_ValorElec_RD`                   | Modification                                     |

Autres groupes présents dans la configuration :

- `DL_ValorElec_Commun` : lecture et exécution sur la racine `E:\ValorElec`.
- `DL_ValorElec_Admin_F` : contrôle total sur la racine et droits hérités sur les dossiers métiers.
- `SYSTEM` et `Administrateurs` : contrôle total.

Les groupes globaux `GG_ValorElec_Commercial`, `GG_ValorElec_Direction` et `GG_ValorElec_RD` ont été associés à leurs DL métiers et au groupe commun. La vérification précédente de l'AD affichait **19 appartenances utilisateur** réparties entre les trois GG : 1 en Commercial, 8 en Direction et 10 en Recherche.

**Livrable de la tâche 1 :** joindre le tableau Excel demandé par le CNED, détaillant les utilisateurs, leurs groupes globaux, les groupes de domaine local et les droits attribués. Ce fichier constitue un livrable distinct du présent document.

#### 3. Partage SMB

Le partage SMB principal `ValorElec` était déjà présent sur `SRV-FICHIERS-01` et pointait vers `E:\ValorElec`.

Lors des contrôles, ses autorisations étaient :

| Principal                               | Autorisation SMB        |
| --------------------------------------- | ----------------------- |
| `AUTORITE NT\Utilisateurs authentifiés` | `Change` (modification) |
| `SRV-FICHIERS-01\Administrateur`        | `Full` (contrôle total) |

**Principe :** les autorisations SMB permettent l'accès au partage, tandis que les ACL NTFS des dossiers limitent les actions autorisées. Les droits effectifs dépendent de l'ensemble des permissions applicables, y compris des appartenances multiples aux groupes et des règles héritées.

#### 4. Script PowerShell retenu

**Nom :** `ValorElec-Gestion-Dossiers.ps1`

##### 4.1 Fonctionnement

1. L'administrateur indique le nom d'un dossier dans `E:\ValorElec`.
2. Il renseigne un ou plusieurs groupes DL ValorElec, séparés par des virgules.
3. Pour chaque groupe, le script vérifie dans Active Directory :
   - son existence ;
   - sa portée `DomainLocal` ;
   - sa catégorie `Security`.
4. Pour chaque DL valide, il propose le choix `1` = **Lecture seule** ou `2` = **Lecture + modification**.
5. Il affiche un récapitulatif et demande confirmation (`O/N`).
6. Après confirmation, il crée le dossier s'il n'existe pas, puis applique les règles NTFS sélectionnées.
7. Il affiche les permissions finales pour contrôle.

##### 4.2 Correspondance des droits

| Choix                        | Valeur PowerShell | Effet recherché                                           |
| ---------------------------- | ----------------- | --------------------------------------------------------- |
| `1` — Lecture seule          | `ReadAndExecute`  | Lire, parcourir et exécuter les éléments autorisés        |
| `2` — Lecture + modification | `Modify`          | Lire, créer, modifier et supprimer les éléments autorisés |

Les règles créées utilisent `ContainerInherit,ObjectInherit`, afin de s'appliquer au dossier, à ses sous-dossiers et à ses fichiers.

##### 4.3 Code du script final

```powershell
# =====================================================
# TiersLieux86 - Atelier 2 - Mission 3
# ValorElec - Gestion des dossiers et permissions NTFS
# =====================================================

Import-Module ActiveDirectory -ErrorAction Stop

# Configuration
$Racine = "E:\ValorElec"
$Domaine = "TIERSLIEUX86"

Write-Host "`n===== GESTION DES DOSSIERS VALORELEC =====" -ForegroundColor Cyan

# =====================================================
# Etape 1 : Saisie et verification du dossier
# =====================================================

$NomDossier = (Read-Host "Nom du dossier").Trim()

if (
    [string]::IsNullOrWhiteSpace($NomDossier) -or
    $NomDossier -in @(".", "..") -or
    $NomDossier.EndsWith(".") -or
    $NomDossier.IndexOfAny([char[]]'\/:*?"<>|') -ge 0
) {
    throw "Nom de dossier invalide."
}

if (-not (Test-Path -LiteralPath $Racine -PathType Container)) {
    throw "Dossier racine introuvable : $Racine"
}

$Chemin = Join-Path $Racine $NomDossier

# =====================================================
# Etape 2 : Saisie des groupes DL
# =====================================================

$Saisie = Read-Host "Groupes DL (separes par des virgules)"

$Groupes = @(
    $Saisie -split "," |
        ForEach-Object { $_.Trim() } |
        Where-Object { $_ } |
        Select-Object -Unique
)

if ($Groupes.Count -eq 0) {
    throw "Aucun groupe renseigne."
}

# =====================================================
# Etape 3 : Verification AD et choix des permissions
# =====================================================

$Permissions = @()

foreach ($Groupe in $Groupes) {

    Write-Host "`n[AD] Verification de $Groupe" -ForegroundColor Cyan

    if ($Groupe -notmatch '^DL_ValorElec_[A-Za-z0-9_]+$') {
        throw "Nom de groupe invalide : $Groupe"
    }

    # Verifier que le groupe existe dans Active Directory
    try {
        $GroupeAD = Get-ADGroup -Identity $Groupe -ErrorAction Stop
    }
    catch {
        throw "Groupe introuvable dans Active Directory : $Groupe"
    }

    # Verifier la portee DomainLocal
    if ($GroupeAD.GroupScope -ne "DomainLocal") {
        throw "Le groupe $Groupe n'est pas un groupe de domaine local."
    }

    # Verifier qu'il s'agit d'un groupe de securite
    if ($GroupeAD.GroupCategory -ne "Security") {
        throw "Le groupe $Groupe n'est pas un groupe de securite."
    }

    Write-Host "[OK] Groupe DL valide : $Groupe" -ForegroundColor Green

    # Choix des droits NTFS
    Write-Host "1 - Lecture seule"
    Write-Host "2 - Lecture + modification"

    do {
        $Choix = Read-Host "Votre choix (1 ou 2)"
    } until ($Choix -in @("1", "2"))

    if ($Choix -eq "1") {
        $Droit = "ReadAndExecute"
        $Libelle = "Lecture seule"
    }
    else {
        $Droit = "Modify"
        $Libelle = "Lecture + modification"
    }

    $Permissions += [PSCustomObject]@{
        Groupe  = $Groupe
        Droit   = $Droit
        Libelle = $Libelle
    }
}

# =====================================================
# Etape 4 : Recapitulatif et confirmation
# =====================================================

Write-Host "`n===== RECAPITULATIF =====" -ForegroundColor Cyan
Write-Host "Dossier : $Chemin"

$Permissions |
    Select-Object Groupe, Libelle |
    Format-Table -AutoSize

$Confirmation = Read-Host "Appliquer cette configuration ? (O/N)"

if ($Confirmation -notin @("O", "o")) {
    Write-Host "[ANNULATION] Aucune modification effectuee." -ForegroundColor Yellow
    return
}

# =====================================================
# Etape 5 : Creation du dossier si absent
# =====================================================

if (-not (Test-Path -LiteralPath $Chemin -PathType Container)) {

    New-Item `
        -ItemType Directory `
        -Path $Chemin `
        -ErrorAction Stop | Out-Null

    Write-Host "[CREATION] $Chemin" -ForegroundColor Green
}
else {
    Write-Host "[OK] Dossier existant : $Chemin" -ForegroundColor Green
}

# =====================================================
# Etape 6 : Attribution des permissions NTFS
# =====================================================

$ACL = Get-Acl -LiteralPath $Chemin -ErrorAction Stop

foreach ($Permission in $Permissions) {

    $Identite = "$Domaine\$($Permission.Groupe)"

    # Nouvelle regle NTFS
    $Regle = New-Object System.Security.AccessControl.FileSystemAccessRule(
        $Identite,
        $Permission.Droit,
        "ContainerInherit,ObjectInherit",
        "None",
        "Allow"
    )

    # Rechercher les anciennes autorisations explicites
    $Existantes = @($ACL.Access | Where-Object {
        $_.IdentityReference.Value -eq $Identite -and
        $_.AccessControlType -eq "Allow" -and
        -not $_.IsInherited
    })

    # Remplacer les autorisations explicites du groupe
    foreach ($Ancienne in $Existantes) {
        $ACL.RemoveAccessRuleSpecific($Ancienne)
    }

    # Ajouter la permission choisie
    $ACL.AddAccessRule($Regle)

    Write-Host "[CONFIGURATION] $($Permission.Groupe) : $($Permission.Libelle)" -ForegroundColor Yellow
}

# Appliquer les ACL
Set-Acl -LiteralPath $Chemin -AclObject $ACL -ErrorAction Stop

# =====================================================
# Etape 7 : Verification finale
# =====================================================

Write-Host "`n===== PERMISSIONS NTFS =====" -ForegroundColor Cyan

$ACLFinale = Get-Acl -LiteralPath $Chemin

$ACLFinale.Access |
    Select-Object IdentityReference, FileSystemRights, IsInherited |
    Format-Table -AutoSize

Write-Host "`n[OK] Configuration terminee." -ForegroundColor Green
```

##### 4.4 Exécution

Sur `SRV-FICHIERS-01`, ouvrir PowerShell avec un compte habilité, se placer dans le répertoire du script et lancer :

```powershell
.\ValorElec-Gestion-Dossiers.ps1
```

Exemple de saisie pour un **dossier de test** :

```text
Nom du dossier : Test_Permissions
Groupes DL : DL_ValorElec_RD, DL_ValorElec_Commercial
DL_ValorElec_RD : 1 - Lecture seule
DL_ValorElec_Commercial : 2 - Lecture + modification
Appliquer cette configuration ? (O/N) : O
```

#### 5. Vérifications et tests réalisés

Les vérifications suivantes ont été effectuées pendant la mise en place de l'infrastructure et des premières versions de l'automatisation :

| Contrôle                         | Observation                                                                 | Résultat                           |
| -------------------------------- | --------------------------------------------------------------------------- | ---------------------------------- |
| Service de partage de fichiers   | Service SMB en fonctionnement                                               | Validé                             |
| Arborescence                     | `Commercial`, `Direction`, `Recherche` détectés sur `E:`                    | Validé                             |
| ACL NTFS métiers                 | Permissions Modification trouvées pour les trois DL métiers                 | Validé                             |
| Partage SMB principal            | `ValorElec` présent avec le bon chemin                                      | Validé                             |
| Autorisations SMB                | `Change` pour Utilisateurs authentifiés, `Full` pour l'administrateur local | Validé                             |
| Simulation d'un dossier absent   | Détection sans création                                                     | Validé                             |
| Création de dossiers temporaires | Création et héritage des permissions observés                               | Validé                             |
| Ajout NTFS sur `Test_NTFS`       | Droit explicite `Modify` ajouté pour `DL_ValorElec_RD`                      | Validé                             |
| Partage SMB temporaire           | `ValorElec_TEST` créé avec les autorisations attendues                      | Validé                             |
| Nettoyage des tests              | Suppression des ressources temporaires signalée comme effectuée             | Validé selon le retour d'exécution |

#### 6. Points de vigilance

- Le script s'exécute **localement** sur `SRV-FICHIERS-01` ; il ne fait pas d'administration à distance.
- Le module `ActiveDirectory` doit être disponible et le compte exécutant doit pouvoir consulter les groupes AD.
- Pour chaque DL sélectionné, le script **remplace ses autorisations explicites d'autorisation** sur le dossier ciblé. Il conserve les autres entrées d'ACL, notamment les autorisations héritées.
- Les permissions héritées, les éventuels refus explicites et les appartenances à plusieurs groupes peuvent modifier les **droits effectifs**. Sélectionner « Lecture seule » ne garantit donc pas à lui seul un accès strictement limité à la lecture.
- Le script n'ajoute ni ne retire d'utilisateurs des groupes AD et ne crée pas de partage SMB.

#### 7. Bilan

La Mission 3 a permis de mettre en place une organisation de sécurité reposant sur les **groupes Active Directory**, les **permissions NTFS** et le **partage SMB** de ValorElec.

Le livrable PowerShell retenu est volontairement simple et adaptable : l'administrateur choisit un dossier, indique les DL à autoriser et définit le niveau d'accès de chaque groupe. Le script contrôle les DL dans l'AD, confirme la demande, crée éventuellement le dossier et applique les permissions NTFS correspondantes.

<a id="atelier-2-mission-4"></a>

### Mission 4 – Stratégies de groupe

#### 1. Contexte de la mission

Dans le cadre du projet TiersLieux86, l'entreprise ValorElec souhaite renforcer la sécurité de son infrastructure informatique et automatiser certaines opérations d'administration.

Cette mission consiste à mettre en place des stratégies de groupe (GPO) dans l'environnement Active Directory afin de :

- Déployer automatiquement Adobe Acrobat Reader sur les postes clients.
- Restreindre l'accès au Panneau de configuration Windows.
- Appliquer une politique de mots de passe standard.
- Appliquer une politique de mots de passe renforcée au service Direction.
- Vérifier l'application des stratégies sur les postes Windows 11.

---

#### 2. Infrastructure utilisée

##### 2.1 Environnement technique

| Équipement      | Fonction                                                       |
| --------------- | -------------------------------------------------------------- |
| SRV-DC01        | Contrôleur de domaine Active Directory, DNS et gestion des GPO |
| SRV-FICHIERS-01 | Hébergement des fichiers d'installation Adobe                  |
| PC01            | Poste client Windows 11 — Chasseneuil                          |
| PC ValorElec    | Poste client Windows 11 — ValorElec                            |
| OPNsense        | Routage et filtrage réseau entre les différents sous-réseaux   |

**Domaine Active Directory :** `tierslieux86.fr`

**Systèmes d'exploitation :**

- Serveurs : Windows Server 2025
- Postes clients : Windows 11

##### 2.2 Organisation Active Directory

L'infrastructure comprend plusieurs unités d'organisation (OU).

Pour le déploiement d'Acrobat Reader, deux OU contenant des ordinateurs sont concernées :

- `OU_Ordinateurs` : site principal de Chasseneuil.
- `OU_ValorElec/OU_Ordinateurs` : site ValorElec.

Les comptes utilisateurs ValorElec sont répartis dans les OU correspondant à leurs services :

- `OU_Commercial`
- `OU_Direction`
- `OU_RD`

Cette organisation permet de cibler les stratégies selon les ordinateurs, les utilisateurs ou les groupes Active Directory.

---

#### 3. Tâche 1 — Déploiement d'Adobe Acrobat Reader par GPO

##### 3.1 Objectif

Automatiser l'installation d'Adobe Acrobat Reader sur les postes Windows 11 à l'aide d'une stratégie de groupe.

Le logiciel doit être installé sans intervention manuelle des utilisateurs.

##### 3.2 Préparation du programme d'installation

L'installateur officiel d'Adobe Acrobat Reader a été téléchargé au format EXE.

Le contenu de l'installateur a ensuite été extrait afin de récupérer le package MSI nécessaire au déploiement par GPO.

Les fichiers obtenus comprennent notamment :

- `AcroRead.msi`
- `Data1.cab`
- `setup.exe`
- `setup.ini`
- Un fichier de configuration Adobe
- Un correctif au format `.msp`

Le fichier `AcroRead.msi` est utilisé pour configurer l'installation du logiciel dans la GPO.

Les autres fichiers sont conservés dans le dossier de déploiement afin de préserver les dépendances du package.

##### 3.3 Création du dossier de déploiement

Le serveur `SRV-FICHIERS-01` héberge les fichiers d'installation.

**Chemin local :**

`E:\Deploiement\AcrobatReader`

**Chemin réseau :**

`\\SRV-FICHIERS-01\Deploiement\AcrobatReader`

**Chemin du package MSI :**

`\\SRV-FICHIERS-01\Deploiement\AcrobatReader\AcroRead.msi`

Le dossier `E:\Deploiement` a été partagé sur le réseau sous le nom `Deploiement`.

###### Autorisations SMB

| Groupe                    | Autorisation   |
| ------------------------- | -------------- |
| Utilisateurs authentifiés | Lecture        |
| Administrateur local      | Contrôle total |

###### Autorisations NTFS

| Groupe                 | Autorisation         |
| ---------------------- | -------------------- |
| SYSTEM                 | Contrôle total       |
| Administrateurs        | Contrôle total       |
| DL_ValorElec_Admin_F   | Contrôle total       |
| Ordinateurs du domaine | Lecture et exécution |

Le groupe `Ordinateurs du domaine` dispose des permissions nécessaires pour permettre aux comptes ordinateurs d'accéder aux fichiers d'installation.

L'installation attribuée à un ordinateur par GPO utilise le contexte système du poste client.

##### 3.4 Création de la GPO

La console de gestion des stratégies de groupe (GPMC) a été utilisée sur `SRV-DC01`.

**Nom de la GPO :**

`GPO_Deploiement_AcrobatReader`

La stratégie a été créée dans le conteneur :

`Objets de stratégie de groupe`

Elle a ensuite été liée aux deux OU contenant les ordinateurs concernés :

- `OU_Ordinateurs`
- `OU_ValorElec/OU_Ordinateurs`

Une seule GPO est ainsi utilisée pour les deux sites.

##### 3.5 Configuration du package MSI

Dans l'éditeur de gestion des stratégies de groupe :

**Chemin de configuration :**

Configuration ordinateur
→ Stratégies
→ Paramètres du logiciel
→ Installation de logiciel

Un nouveau package a été ajouté avec le chemin UNC :

`\\SRV-FICHIERS-01\Deploiement\AcrobatReader\AcroRead.msi`

**Type de déploiement :** Attribué

Le logiciel est ainsi destiné aux ordinateurs concernés lors du traitement des stratégies au démarrage.

##### 3.6 Actualisation des stratégies

Sur les postes clients Windows 11, les commandes suivantes ont été utilisées :

```powershell
gpupdate /force
```

Puis :

```powershell
Restart-Computer
```

L'application de la stratégie peut être contrôlée avec :

```powershell
gpresult /r /scope computer
```

La stratégie `GPO_Deploiement_AcrobatReader` apparaît dans la liste des objets de stratégie de groupe appliqués.

##### 3.7 Problème de connectivité rencontré

Lors des premiers tests, Acrobat Reader s'installait sur le poste ValorElec, mais pas sur le poste Chasseneuil.

Le poste Chasseneuil recevait pourtant correctement la GPO.

Un diagnostic réseau a été réalisé avec :

```powershell
Test-NetConnection SRV-FICHIERS-01 -Port 445
```

###### Résultat initial

| Élément                    | Valeur        |
| -------------------------- | ------------- |
| Adresse du PC Chasseneuil  | 192.168.2.100 |
| Adresse de SRV-FICHIERS-01 | 10.2.0.4      |
| Résolution DNS             | Fonctionnelle |
| Connectivité ICMP          | Fonctionnelle |
| Port TCP 445               | Inaccessible  |

Le résultat affichait :

`TcpTestSucceeded : False`

L'accès au serveur de fichiers était donc bloqué sur le port utilisé par SMB.

###### Vérification du pare-feu Windows

Les règles entrantes de `SRV-FICHIERS-01` ont été examinées.

La règle SMB entrante était activée et autorisait les connexions.

Le filtre d'adresses indiquait :

- `LocalAddress : Any`
- `RemoteAddress : Any`

L'analyse s'est ensuite poursuivie sur le pare-feu OPNsense.

##### 3.8 Correction sur OPNsense

L'analyse des règles OPNsense a montré qu'une règle SMB existait entre le réseau ValorElec et le serveur de fichiers, mais qu'aucune règle équivalente n'autorisait Chasseneuil à accéder à ce serveur.

Une nouvelle règle a donc été créée.

**Règle : Autoriser SMB Chasseneuil vers SRV-FICHIERS-01**

| Paramètre        | Configuration                                                   |
| ---------------- | --------------------------------------------------------------- |
| Pare-feu         | OPNsense                                                        |
| Interface        | OPT1                                                            |
| Direction        | Entrante                                                        |
| Action           | Pass                                                            |
| Version IP       | IPv4                                                            |
| Protocole        | TCP                                                             |
| Source           | OPT1 net — réseau 192.168.2.0/24                                |
| Destination      | 10.2.0.4                                                        |
| Port destination | 445 (Microsoft-DS)                                              |
| Objectif         | Permettre l'accès SMB au serveur de fichiers depuis Chasseneuil |

Cette règle autorise les connexions SMB nécessaires à la récupération du package MSI depuis le site Chasseneuil.

Elle limite la destination au serveur concerné, sans autoriser indistinctement les connexions vers tous les équipements.

###### Validation

Après application de la règle OPNsense, le test a été relancé :

```powershell
Test-NetConnection SRV-FICHIERS-01 -Port 445
```

**Résultat : connexion SMB fonctionnelle.**

Le poste Chasseneuil a ensuite pu installer Acrobat Reader par GPO.

##### 3.9 Résultats de la tâche 1

| Vérification                                        | Résultat |
| --------------------------------------------------- | -------- |
| Package MSI disponible                              | Validé   |
| Partage réseau accessible aux ordinateurs autorisés | Validé   |
| GPO créée et liée aux deux OU                       | Validé   |
| GPO appliquée au poste ValorElec                    | Validé   |
| GPO appliquée au poste Chasseneuil                  | Validé   |
| Acrobat Reader installé sur ValorElec               | Validé   |
| Acrobat Reader installé sur Chasseneuil             | Validé   |
| Correction du filtrage SMB OPNsense                 | Validé   |

**Conclusion : le déploiement d'Acrobat Reader par GPO fonctionne sur les deux sites.**

---

#### 4. Tâche 2 — Restrictions et politiques de sécurité

##### 4.1 Objectif

Appliquer des restrictions de sécurité aux utilisateurs du domaine Active Directory.

Deux besoins sont identifiés :

1. Empêcher les utilisateurs standards d'accéder au Panneau de configuration Windows.
2. Définir des politiques de mots de passe différentes pour les utilisateurs standards et les membres du service Direction.

---

##### 4.2 Restriction du Panneau de configuration

###### Création de la GPO

Une nouvelle GPO a été créée sur `SRV-DC01`.

**Nom :**

`GPO_Restriction_PanneauConfiguration`

###### Configuration

Dans l'éditeur de gestion des stratégies de groupe :

Configuration utilisateur
→ Stratégies
→ Modèles d'administration
→ Panneau de configuration

Le paramètre suivant a été activé :

**Interdire l'accès au Panneau de configuration et à l'application Paramètres du PC**

Cette restriction empêche les utilisateurs concernés d'ouvrir le Panneau de configuration et les Paramètres Windows.

###### Liaison de la GPO

La GPO a été liée directement au domaine :

`tierslieux86.fr`

Cette liaison permet de cibler les comptes utilisateurs des différentes OU du domaine.

###### Exclusion des administrateurs du domaine

Les administrateurs du domaine doivent conserver l'accès au Panneau de configuration.

Une exception a donc été configurée dans :

GPO
→ Délégation
→ Avancé

Pour le groupe :

`TIERSLIEUX86\Admins du domaine`

L'autorisation suivante a été définie :

| Permission                       | Configuration |
| -------------------------------- | ------------- |
| Appliquer la stratégie de groupe | Refuser       |

Les autres autorisations administratives du groupe ont été conservées.

Cette configuration empêche les membres du groupe `Admins du domaine` de recevoir cette restriction.

###### Tests réalisés

Deux types de comptes ont été utilisés :

| Compte testé                    | Résultat       |
| ------------------------------- | -------------- |
| Utilisateur standard du domaine | Accès bloqué   |
| Administrateur du domaine       | Accès autorisé |

Les tests ont confirmé le fonctionnement de la restriction et de l'exclusion des administrateurs du domaine.

**Résultat : validé.**

---

#### 5. Politique de mots de passe standard

##### 5.1 Objectif

Appliquer les exigences de sécurité générales aux utilisateurs du domaine.

La stratégie est configurée dans la :

`Default Domain Policy`

Cette stratégie définit notamment la politique de mots de passe par défaut des comptes Active Directory.

##### 5.2 Configuration

Sur `SRV-DC01`, la GPO a été modifiée depuis GPMC.

**Chemin :**

Configuration ordinateur
→ Stratégies
→ Paramètres Windows
→ Paramètres de sécurité
→ Stratégies de comptes
→ Stratégie de mot de passe

###### Paramètres appliqués

| Paramètre                         | Valeur       |
| --------------------------------- | ------------ |
| Longueur minimale du mot de passe | 8 caractères |
| Durée maximale du mot de passe    | 30 jours     |
| Durée minimale du mot de passe    | 1 jour       |
| Historique des mots de passe      | 12           |
| Exigences de complexité           | Activées     |
| Chiffrement réversible            | Désactivé    |

###### Verrouillage des comptes

Dans :

Stratégies de comptes
→ Stratégie de verrouillage du compte

Les paramètres suivants ont été configurés :

| Paramètre                    | Valeur                     |
| ---------------------------- | -------------------------- |
| Seuil de verrouillage        | 2 tentatives infructueuses |
| Durée du verrouillage        | 10 minutes                 |
| Réinitialisation du compteur | 10 minutes                 |

Ces paramètres correspondent aux exigences standards indiquées dans l'énoncé.

##### 5.3 Vérification PowerShell

La configuration du domaine peut être vérifiée sur `SRV-DC01` avec :

```powershell
Get-ADDefaultDomainPasswordPolicy |
    Format-List MinPasswordLength,
                MaxPasswordAge,
                PasswordHistoryCount,
                LockoutThreshold,
                LockoutDuration
```

La vérification réalisée a confirmé les paramètres standards attendus.

**Résultat : validé.**

---

#### 6. Politique renforcée pour le service Direction

##### 6.1 Objectif

Le service Direction doit disposer d'une politique de mots de passe spécifique.

Les exigences sont différentes de la stratégie standard.

| Paramètre             | Standard     | Direction     |
| --------------------- | ------------ | ------------- |
| Longueur minimale     | 8 caractères | 12 caractères |
| Durée maximale        | 30 jours     | 60 jours      |
| Historique            | 12           | 24            |
| Seuil de verrouillage | 2            | 1             |
| Durée de verrouillage | 10 minutes   | 5 minutes     |

##### 6.2 Choix technique

Une GPO classique liée à l'OU Direction ne permet pas d'appliquer une politique de mots de passe différente aux utilisateurs du domaine.

Une stratégie de mots de passe affinée, appelée **Fine-Grained Password Policy (FGPP)**, a donc été utilisée.

Cette stratégie est représentée dans Active Directory par un objet Password Settings Object (PSO).

##### 6.3 Création de la PSO

Sur `SRV-DC01`, le Centre d'administration Active Directory a été ouvert avec :

```powershell
dsac.exe
```

La stratégie a été créée dans :

`tierslieux86.fr → System → Password Settings Container`

**Nom de la stratégie :**

`PSO_ValorElec_Direction`

**Priorité :** `10`

Le champ Priorité, ou Précédence, permet de départager plusieurs PSO applicables à un même utilisateur.

La PSO prend le dessus sur la politique de mots de passe standard lorsqu'elle s'applique à un utilisateur.

##### 6.4 Paramètres de la PSO

| Paramètre                    | Valeur                  |
| ---------------------------- | ----------------------- |
| Nom                          | PSO_ValorElec_Direction |
| Priorité                     | 10                      |
| Longueur minimale            | 12 caractères           |
| Historique                   | 24 mots de passe        |
| Durée minimale               | 1 jour                  |
| Durée maximale               | 60 jours                |
| Complexité                   | Activée                 |
| Chiffrement réversible       | Désactivé               |
| Seuil de verrouillage        | 1 tentative             |
| Durée de verrouillage        | 5 minutes               |
| Réinitialisation du compteur | 5 minutes               |

La stratégie a été associée directement au groupe global :

`GG_ValorElec_Direction`

Les membres de ce groupe sont ainsi concernés par la politique renforcée.

##### 6.5 Vérification de l'application

Une première vérification a été réalisée sur le compte :

`ve.dir01`

Commande PowerShell :

```powershell
Get-ADUserResultantPasswordPolicy -Identity "ve.dir01" |
    Format-List Name,
                Precedence,
                MinPasswordLength,
                MaxPasswordAge,
                PasswordHistoryCount,
                LockoutThreshold,
                LockoutDuration
```

###### Résultat initial

La stratégie était correctement appliquée, avec les valeurs suivantes :

| Paramètre            | Résultat                |
| -------------------- | ----------------------- |
| Name                 | PSO_ValorElec_Direction |
| Precedence           | 10                      |
| MinPasswordLength    | 12                      |
| MaxPasswordAge       | 60 jours                |
| PasswordHistoryCount | 24                      |
| LockoutThreshold     | 5                       |
| LockoutDuration      | 5 minutes               |

###### Résultat final

La stratégie de mots de passe renforcée est appliquée à `ve.dir01` et correspond aux exigences du service Direction.

---

#### 7. Tâche 4 — Tests sur les postes clients Windows 11

##### 7.1 Vérification des stratégies appliquées

La commande suivante permet de forcer l'actualisation des stratégies :

```powershell
gpupdate /force
```

Pour afficher les stratégies appliquées à l'ordinateur :

```powershell
gpresult /r /scope computer
```

Pour afficher les stratégies appliquées à l'utilisateur :

```powershell
gpresult /r /scope user
```

Ces commandes permettent de vérifier que les stratégies attendues sont reçues.

##### 7.2 Tableau récapitulatif des tests

| Test                                                                | Résultat |
| ------------------------------------------------------------------- | -------- |
| Application de la GPO Acrobat Reader sur ValorElec                  | Validé   |
| Installation d'Acrobat Reader sur ValorElec                         | Validé   |
| Application de la GPO Acrobat Reader sur Chasseneuil                | Validé   |
| Installation d'Acrobat Reader sur Chasseneuil                       | Validé   |
| Accès SMB depuis Chasseneuil après correction OPNsense              | Validé   |
| Blocage du Panneau de configuration pour un utilisateur standard    | Validé   |
| Accès au Panneau de configuration pour un administrateur du domaine | Validé   |
| Configuration de la politique de mots de passe standard             | Validé   |
| Application de la PSO sur le compte ve.dir01                        | Validé   |
| Vérification des paramètres de la PSO Direction                     | Validé   |

---

#### 8. Bilan de la mission

La Mission 4 a permis de mettre en place plusieurs mécanismes de gestion et de sécurité dans l'infrastructure TiersLieux86.

###### Déploiement logiciel

Une GPO centralisée permet d'installer Adobe Acrobat Reader sur les ordinateurs Windows 11 des sites Chasseneuil et ValorElec.

Le logiciel est distribué depuis un partage SMB hébergé sur `SRV-FICHIERS-01`.

###### Sécurité des utilisateurs

Une GPO interdit aux utilisateurs standards d'accéder au Panneau de configuration et aux Paramètres Windows.

Les administrateurs du domaine sont exclus de cette restriction afin de conserver leurs possibilités d'administration.

###### Gestion des mots de passe

Deux niveaux de sécurité ont été configurés :

- Politique standard via la Default Domain Policy.
- Politique renforcée pour la Direction via une PSO.

###### Sécurité réseau

Le diagnostic du déploiement a également permis d'identifier un blocage SMB entre les réseaux Chasseneuil et ValorElec.

Une règle OPNsense ciblée a été ajoutée afin d'autoriser le trafic TCP 445 vers `SRV-FICHIERS-01`.

Le bon fonctionnement du déploiement sur les deux sites a ensuite été confirmé.

---

#### 9. Conclusion

Les stratégies de groupe ont permis d'automatiser le déploiement d'Acrobat Reader et de renforcer les restrictions appliquées aux utilisateurs.

La politique de mots de passe standard a été configurée au niveau du domaine, tandis qu'une stratégie affinée a été mise en place pour le service Direction.

Les tests effectués ont permis de valider le fonctionnement des configurations et de résoudre le problème de connectivité rencontré entre Chasseneuil et le serveur de fichiers.

Cette réalisation répond aux objectifs techniques retenus pour la mission et constitue une base de gestion centralisée des logiciels et des paramètres de sécurité dans l'infrastructure TiersLieux86.
