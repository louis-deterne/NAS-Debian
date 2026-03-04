# Serveur NAS Debian - Déploiement et Sécurisation

## Description du Projet
Ce projet consiste en la création, la configuration et la sécurisation d'un serveur NAS (Network Attached Storage) fonctionnant sous un environnement GNU/Linux Debian (version Server/Headless). 

L'objectif est de fournir une solution de stockage redondante, de permettre le partage de fichiers sur un réseau local et distant, et de déployer un véritable cloud privé, le tout en appliquant des règles strictes de gestion des droits et de sécurité réseau.

## Fonctionnalités Principales

* **Architecture de Stockage Haute Disponibilité :** Mise en place d'un RAID 5 logiciel (via `mdadm`) garantissant la tolérance aux pannes matérielles.
* **Partage Réseau Local (SMB) :** Configuration d'un serveur Samba pour une intégration native et performante avec les postes clients Windows.
* **Accès Distant Sécurisé (SFTP) :** Mise en œuvre de transferts de fichiers chiffrés avec confinement des utilisateurs (ChrootDirectory) pour protéger l'arborescence du système.
* **Cloud Privé (Nextcloud) :** Déploiement d'une plateforme d'hébergement de fichiers accessible via un navigateur web, propulsée par Apache, PHP et MariaDB.
* **Sécurisation des Flux Web (HTTPS) :** Chiffrement des communications de l'interface web via la génération et l'intégration d'un certificat SSL auto-signé.
* **Supervision et Maintenance :** Déploiement de l'interface de gestion Cockpit pour le monitoring en temps réel des ressources et de l'état des disques.
* **Sauvegardes Automatisées :** Création d'un script de réplication de données avec `rsync`, planifié quotidiennement via `cron`.

## Prérequis et Environnement

* **Système d'exploitation :** Debian Linux (CLI)
* **Virtualisation :** Machine Virtuelle avec adresse IP statique
* **Réseau :** Configuration des accès web (ports 80/443), SSH/SFTP (port 22) et SMB (port 445).

## Documentation
Une documentation technique détaillée, incluant les procédures d'installation pas-à-pas, la gestion des permissions utilisateurs et les tests de validation (simulation de panne RAID), a été rédigée sur Obsidian et est disponible dans le cadre de ce projet.
