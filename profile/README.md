# Chatvardage

Chatvardage est une plateforme de clavardage. On y crée des serveurs et des salons, on échange des messages privés chiffrés de bout en bout, des vocaux et des fichiers, et on se parle en appel vocal ou vidéo. Elle fonctionne sur le bureau, dans le navigateur et sur mobile.

🌐 **https://chatvardage.xyz** : client web et téléchargement des applications.

| Client de bureau | Navigateur sur téléphone | Application Android |
| --- | --- | --- |
| <img src="captures/bureau-salon.png" alt="Salon « général » sur le client de bureau" width="420"> | <img src="captures/web-telephone.png" alt="Même salon dans le navigateur d’un téléphone" width="180"> | <img src="captures/mobile-salon.png" alt="Même salon sur l’application Android" width="180"> |

## Fonctionnalités

- Serveurs, salons, invitations, rôles personnalisés et permissions par serveur
- Messages privés et de groupe chiffrés de bout en bout, avec vérification des appareils
- Réponses, réactions, recherche, accusés de lecture et indicateurs de présence
- Messages vocaux avec transcription, pièces jointes et images
- Appels vocaux et vidéo, partage d’écran
- Thèmes, palettes contrastées et interface en 15 langues
- Dashboard d’administration et serveur MCP pour gérer les rôles avec un assistant IA

## Dépôts

| Dépôt | Rôle | Pile |
| --- | --- | --- |
| [Infra](https://github.com/Chatvardage/A26_5A6_01-Infra) | Point de départ : Docker Compose de toute la pile, CI/CD, documentation | Docker, GitHub Actions |
| [Frontend](https://github.com/Chatvardage/A26_5A6_01-Frontend) | Client de bureau | Electron, React |
| [Web](https://github.com/Chatvardage/A26_5A6_01-Web) | Client web et site de téléchargement | React, Vite |
| [Mobile](https://github.com/Chatvardage/A26_5A6_01-Mobile) | Application Android et iOS | React Native, Expo |
| [Serveur-API](https://github.com/Chatvardage/A26_5A6_01-Serveur-API) | API Gateway HTTP et Socket.IO | NestJS |
| [Authentification](https://github.com/Chatvardage/A26_5A6_01-Authentification) | Comptes, connexion et sessions | Rust, Axum |
| [Message-Service](https://github.com/Chatvardage/A26_5A6_01-Message-Service) | Messages, temps réel, vocaux et pièces jointes | NestJS, Prisma, Redis |
| [Room-Service](https://github.com/Chatvardage/A26_5A6_01-Room-Service) | Serveurs, salons, rôles et permissions | NestJS, Prisma |
| [User-Config-Service](https://github.com/Chatvardage/A26_5A6_01-User-Config-Service) | Profil, thème, langue, présence et notifications | NestJS, Prisma |
| [Dashboard](https://github.com/Chatvardage/A26_5A6_01-Dashboard) | Administration | AdminJS |
| [MCP](https://github.com/Chatvardage/A26_5A6_01-MCP) | Gestion des rôles par un assistant IA | Model Context Protocol |

Les services partagent PostgreSQL et Redis. Pour lancer la pile complète, commencer par le README du dépôt Infra.
