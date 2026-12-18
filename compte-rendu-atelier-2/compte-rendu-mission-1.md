# Compte rendu d’activité — Projet TiersLieux86

_Document en cours de rédaction : l’intégration de ValorElec et son stockage sont présentés ci-dessous. Les autres travaux du projet restent à compléter._

## Sommaire

1. [Contexte](#contexte)
2. [Missions à effectuer](#missions-à-effectuer)
3. [Travail réalisé](#travail-réalisé)
   - [Adaptation de la maquette réseau](#adaptation-de-la-maquette-réseau)
   - [Mise en place dans Hyper-V](#mise-en-place-dans-hyper-v)
   - [Organisation des comptes Active Directory](#organisation-des-comptes-active-directory)
   - [Stockage de ValorElec avec TrueNAS](#stockage-de-valorelec-avec-truenas)
4. [Bilan des objectifs](#bilan-des-objectifs)
5. [Compétences officielles mobilisées](#compétences-officielles-mobilisées)

## Contexte

TiersLieux86 accueille des entreprises sur plusieurs sites et leur fournit notamment un accès à des services informatiques mutualisés. Le projet comprend d’abord l’étude et la mise en place d’une infrastructure sur le site de Chasseneuil, puis son évolution pour accueillir une nouvelle entreprise, ValorElec.

Les travaux couvrent la maquette réseau, l’infrastructure virtualisée et les services Windows, puis l’intégration de ValorElec, son stockage, la sécurisation de ses partages et les stratégies de groupe. Les parties rédigées ci-dessous présentent l’intégration et le stockage de ValorElec.

## Missions à effectuer

- Étudier l’infrastructure du site de Chasseneuil et réaliser une maquette réseau.
- Mettre en place une infrastructure virtuelle et les services Windows nécessaires.
- Adapter la maquette réseau pour accueillir ValorElec dans un réseau dédié.
- Configurer l’adressage, le routage, le DHCP et le filtrage nécessaires à ce réseau.
- Faire évoluer l’infrastructure virtuelle et permettre au poste ValorElec d’utiliser les services mutualisés.
- Organiser les comptes et les groupes de l’entreprise dans Active Directory et automatiser leur création avec PowerShell.
- Mettre en place le stockage et les partages de fichiers de ValorElec, puis étudier DFS.
- Sécuriser les accès aux partages et mettre en place des stratégies de groupe.
- Vérifier le fonctionnement des configurations mises en place.

## Travail réalisé

Les travaux ci-dessous concernent l’intégration de ValorElec et la mise en place de son stockage. Les autres missions seront ajoutées au compte rendu.

### Adaptation de la maquette réseau

J’ai ajouté à la maquette un commutateur dédié et un poste de test pour ValorElec. J’ai créé le VLAN 101, associé au réseau `172.17.101.0/24`, dont la passerelle est `172.17.101.254`. Le commutateur central assure le routage et relaie les demandes DHCP vers le serveur mutualisé `10.2.0.1`.

![Maquette réseau après l’ajout de ValorElec](images/architecture_reseau.png)

_Figure 1 — Maquette Packet Tracer intégrant le réseau ValorElec._

Pour séparer les réseaux, j’ai configuré une liste de contrôle d’accès qui autorise l’accès au serveur mutualisé, mais bloque les communications depuis ValorElec vers les réseaux Bureaux, DMZ et Wi-Fi visiteurs. J’ai aussi modifié le filtrage du Wi-Fi visiteurs pour empêcher l’accès au réseau ValorElec.

Le poste de test a reçu automatiquement l’adresse `172.17.101.100`. J’ai pu joindre la passerelle et le serveur mutualisé depuis ce poste. Les tests vers les réseaux qui devaient être isolés ont été bloqués.

### Mise en place dans Hyper-V

J’ai créé le commutateur virtuel privé `SW-VALORELEC`, puis ajouté une interface à la machine virtuelle OPNsense pour servir de passerelle au réseau `172.17.101.0/24`. J’ai configuré le relais DHCP vers le serveur Windows `10.2.0.1` et créé sur celui-ci une étendue distribuant les adresses de `172.17.101.100` à `172.17.101.199`.

Le schéma suivant présente l’infrastructure Hyper-V de départ, avec les réseaux Bureaux et Serveurs. Le réseau ValorElec a ensuite été ajouté à cette infrastructure ; il n’apparaît donc pas sur ce schéma.

![Schéma de l’infrastructure Hyper-V avant l’ajout de ValorElec](../assets/images/projet1/projet-e6-hyper-v.png)

_Figure 2 — Infrastructure virtuelle de départ._

J’ai ensuite créé une machine virtuelle Windows 11, reliée au nouveau commutateur. Elle a obtenu l’adresse `172.17.101.101` par DHCP et a été intégrée au domaine `tierslieux86.fr`. Des règles OPNsense ont été ajoutées pour autoriser les services nécessaires, notamment DNS, Kerberos, LDAP et SMB.

![Règles OPNsense pour le réseau ValorElec](../assets/images/projet1/OPNsense2.png)

_Figure 3 — Règles de filtrage visibles sur OPNsense pour ValorElec. La capture montre aussi des règles SMB ajoutées pour le serveur de fichiers lors de la suite du projet._

J’ai vérifié l’attribution de l’adresse par DHCP, la résolution DNS, la jonction au domaine et la connexion au port SMB du serveur. Le ping vers la passerelle du réseau Bureaux n’a pas reçu de réponse, ce qui correspondait au résultat attendu pour ce test.

### Organisation des comptes Active Directory

J’ai organisé les comptes de ValorElec dans une unité d’organisation principale `OU_ValorElec`, avec des sous-unités pour la recherche et développement, le service commercial, la direction et les groupes.

![Unités d’organisation ValorElec dans Active Directory](images/AD.png)

_Figure 4 — Organisation des unités ValorElec dans Active Directory._

Un script PowerShell a permis de créer les sous-unités, trois groupes de sécurité et 19 comptes fictifs : 10 pour la recherche et développement, un pour le service commercial et huit pour la direction. Les comptes ont été affectés aux groupes correspondants. Le script vérifie l’existence des objets avant leur création et génère un document distinct contenant les identifiants.

Pour terminer, j’ai testé une connexion au domaine depuis le poste ValorElec avec le compte `ve.rd01`. J’ai pu ouvrir une session et changer le mot de passe lors de la première connexion.

### Stockage de ValorElec avec TrueNAS

Pour les fichiers de ValorElec, j’ai installé TrueNAS sur une machine virtuelle. J’ai ajouté un disque virtuel de 20 Go, puis créé un espace de stockage nommé `POOL_VALORELEC` et un volume `ZVOL_VALORELEC` de 10 Gio.

![Pool et volume de stockage ValorElec dans TrueNAS](../assets/images/projet1/TrueNas.png)

_Figure 5 — Espace de stockage et volume ValorElec dans TrueNAS._

J’ai ensuite présenté ce volume en iSCSI au serveur Windows `SRV-FICHIERS-01`. Celui-ci utilise le stockage pour héberger le partage de fichiers de ValorElec.

## Bilan des objectifs

Ce bilan concerne l’intégration de ValorElec et son stockage ; il sera complété pour couvrir l’ensemble du projet.

| Objectif                                           | Résultat                                                                                               |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Créer un réseau dédié à ValorElec                  | Réalisé dans Packet Tracer et dans l’environnement Hyper-V.                                            |
| Distribuer automatiquement les paramètres réseau   | Validé sur les postes de test des deux environnements.                                                 |
| Limiter les communications avec les autres réseaux | Filtrage configuré ; les essais de connectivité documentés ont donné les résultats attendus.           |
| Donner accès aux services mutualisés nécessaires   | DNS, jonction au domaine et connexion au port SMB vérifiés dans l’environnement virtuel.               |
| Organiser et créer les comptes                     | Trois groupes et 19 comptes fictifs créés par script ; une authentification utilisateur a été validée. |
| Mettre en place le stockage de ValorElec           | Pool et volume créés sur TrueNAS, puis utilisés par le serveur de fichiers Windows.                    |

Cette première partie m’a permis de préparer l’arrivée de ValorElec dans la maquette et dans l’environnement virtuel. Les principaux tests ont fonctionné : le poste reçoit une adresse, rejoint le domaine et un utilisateur peut s’y connecter. Pour le filtrage, j’ai vérifié les communications indiquées dans ce compte rendu.

## Compétences officielles mobilisées

Les compétences ci-dessous sont mises en relation avec les travaux documentés sur l’ensemble du projet 1.

- Étudier l’impact d’une évolution d’un élément d’infrastructure sur le système informatique
- Maquetter et prototyper une solution d’infrastructure permettant d’atteindre la qualité de service attendue
- Déterminer et préparer les tests nécessaires à la validation de la solution d’infrastructure retenue
- Installer et configurer des éléments d’infrastructure
- Rédiger ou mettre à jour la documentation technique et utilisateur d’une solution d’infrastructure
- Tester l’intégration et l’acceptation d’une solution d’infrastructure
- Déployer une solution d’infrastructure
- Administrer sur site et à distance des éléments d’une infrastructure
- Automatiser des tâches d’administration
- Identifier, qualifier, évaluer et réagir face à un incident ou à un problème
