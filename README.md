# Authentification 802.1X avec FreeRADIUS et EAP-TLS

Projet réalisé pendant ma formation de Technicienne Supérieure Systèmes et Réseaux (TSSR), en 2026.

## Objectif

Mettre en place une authentification Wi-Fi 802.1X par certificats (EAP-TLS) : seuls les postes qui possèdent un certificat signé par l'autorité de l'entreprise peuvent se connecter au réseau.

## Environnement

- Serveur Debian avec FreeRADIUS 3
- PKI créée avec XCA
- Point d'accès Wi-Fi TP-Link Archer C50, déclaré comme client RADIUS
- Poste client Windows

## Réalisation

### 1. Création de la PKI avec XCA

- Autorité racine auto-signée (RSA, SHA-256, valable 10 ans)
- Autorité intermédiaire « TSSR LAB » signée par la racine (valable 5 ans)
- Certificat serveur pour radius.lab.local (RSA 4096, valable 2 ans)
- Certificat client exporté au format PKCS#12 (.pfx), protégé par mot de passe
- Vérification de la chaîne de confiance avec openssl verify

### 2. Configuration de FreeRADIUS

- Dépôt des certificats avec des droits restreints : la clé privée n'est lisible que par root et le groupe freerad
- Configuration du module eap (section tls-common) pour EAP-TLS
- Désactivation de MSCHAP, pour n'accepter que les certificats
- Déclaration du point d'accès comme client RADIUS

### 3. Test

Négociation EAP-TLS complète depuis un poste Windows : TLS 1.2, suite ECDHE-RSA-AES256-GCM-SHA384, certificat serveur radius.lab.local présenté au client.

## Vérification avec Wireshark

Filtre à appliquer : `eap || radius` (ou `tls` pour suivre la négociation).

On voit les échanges EAP entre le poste et le point d'accès, puis les paquets RADIUS Access-Request, Access-Challenge et Access-Accept entre le point d'accès et le serveur.

## Extension : daloRADIUS

TP complémentaire : installation de daloRADIUS 2.3, l'interface web de gestion de FreeRADIUS, avec une base MariaDB. Création d'un utilisateur depuis l'interface, test réussi avec radtest (Access-Accept), puis connexion Wi-Fi validée.

## Problèmes rencontrés et résolus

- Installation bloquée par un verrou apt tenu par packagekitd : attente de sa libération avant de relancer.
- Téléchargement de daloRADIUS impossible faute de résolution DNS vers GitHub : correction de la configuration DNS.
- Premier test radtest refusé : mauvais attribut enregistré dans la table radcheck, corrigé.
- Wi-Fi connecté mais sans Internet : le point d'accès s'annonçait comme serveur DNS sans relayer les requêtes, corrigé côté client.

## Compétences mises en œuvre

PKI et certificats X.509, 802.1X, EAP-TLS, FreeRADIUS, MariaDB, sécurisation des accès Wi-Fi, diagnostic réseau.

Auteure : Sabrina de Boisvilliers
