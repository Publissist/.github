<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Publissist/.github/main/profile/assets/logo-dark.svg" />
    <img src="https://raw.githubusercontent.com/Publissist/.github/main/profile/assets/logo.svg" alt="Publissist" width="360" />
  </picture>
</p>

<p align="center">
  <strong>Les réseaux sociaux d'une marque, de la rédaction à la réponse aux commentaires</strong><br/>
  Publissist rédige, planifie et publie, mesure les résultats et aide à répondre, sur votre serveur ou sur une instance partagée.
</p>

<p align="center">
  <a href="https://github.com/Publissist/Publissist-Deploy">Installer Publissist</a> &bull;
  <a href="https://codecrafted.fr">CodeCrafted</a>
</p>

---

## Le projet

Publissist s'occupe des réseaux sociaux d'une marque : il rédige ses publications, les planifie et les publie, mesure ce qu'elles donnent, et aide à répondre aux commentaires.

Le même produit s'utilise de deux façons :

- **Installé chez soi** — sur son propre serveur, en un fichier Compose. Les données ne quittent pas la machine, et chaque client utilise ses propres accès aux réseaux.
- **Sur une instance partagée** — chaque organisation y a son espace, cloisonné par la base de données elle-même.

### Fait pour

- **Les marques et ceux qui les animent** — une organisation (une entreprise, une agence, un collectif) réunit ses membres ; chacun de ses projets est une marque, avec sa voix, ses comptes de réseaux, son calendrier et ses mesures.
- **Les réseaux d'aujourd'hui** — Facebook et Instagram, Threads, Bluesky, et Discord en publication.
- **Une rédaction qui connaît la marque** — à partir d'un profil de marque et d'un brief, Claude écrit un texte par réseau, dans le ton et la limite de chacun.
- **Une mise en route accompagnée** — chaque réseau se connecte par un parcours guidé, de la création des accès à la première publication.

### Ce qui fonctionne aujourd'hui

- **Mise en route en une page** — au premier lancement, l'instance crée le compte de son propriétaire, sa première organisation et son premier projet.
- **Organisations, projets, membres** — quatre rôles (propriétaire, administrateur, rédacteur, lecteur), des invitations par lien, et la création d'organisations par chaque membre.
- **Comptes protégés** — mot de passe, connexion par Google ou GitHub, double authentification obligatoire pour qui administre.
- **Une navigation qui range le travail** — chaque espace a sa barre latérale (le projet et son organisation, les Paramètres de l'instance, le compte), et le choix de l'organisation et du projet reste en haut de l'écran.
- **Notifications en temps réel** — une cloche qui reçoit tout sans recharger la page, un historique, et des e-mails au choix de chaque compte.
- **Paramètres de l'instance** — qui l'administre, et l'envoi de ses e-mails : le serveur se règle dans l'interface, un essai dit aussitôt si tout fonctionne.
- **Cloisonnement par la base** — sur une instance partagée, PostgreSQL ne laisse une organisation voir et modifier que ses propres données, quelle que soit la requête.
- **Installation générique** — une instance tient en quatre conteneurs et un domaine, derrière le reverse proxy de son choix ; elle applique elle-même ses mises à jour de base au démarrage.
- **Deux langues** — français et anglais, dans toute l'interface.

---

## Architecture

```
                  navigateur
                      │
             domaine de l'instance
                      │
        ┌─────────────▼──────────────┐
        │   Back-office (Vue)        │
        │   relaie /api/ vers l'API  │
        └─────────────┬──────────────┘
                      │
        ┌─────────────▼──────────────┐
        │   Backend : API + worker   │
        └─────────────┬──────────────┘
                      │
                 PostgreSQL
```

| Service | Rôle |
|---------|------|
| **Publissist-Backoffice** | L'interface de pilotage ; le seul point d'entrée d'une instance |
| **Publissist-Backend** | Une image, deux rôles : l'API, et le worker des tâches de fond |
| **Publissist-Landing** | La vitrine publique, en rendu serveur |
| **Publissist-Shared** | Le code commun : contrats d'API, langues et catalogues, marque |
| [**Publissist-Deploy**](https://github.com/Publissist/Publissist-Deploy) | Ce qu'un client installe : le compose, ses réglages, la marche à suivre |
| **Publissist-Admin** | L'administration de la flotte d'instances, chez l'éditeur |

---

## Installer Publissist

Tout est dans [Publissist-Deploy](https://github.com/Publissist/Publissist-Deploy) : un fichier Compose, un modèle de réglages et la marche à suivre, de l'installation à la restauration d'une sauvegarde. Le serveur tire des images déjà construites, avec les accès au registre remis à chaque client ; aucun code source n'est nécessaire.

---

## Stack technique

| Catégorie | Technologies |
|---|---|
| **Langages et exécution** | [![TypeScript 6.0](https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org) [![Node.js 26](https://img.shields.io/badge/Node.js-26-5FA04E?logo=nodedotjs&logoColor=white)](https://nodejs.org) [![npm 12](https://img.shields.io/badge/npm-12-CB3837?logo=npm&logoColor=white)](https://www.npmjs.com) |
| **Interface** | [![Vue 3.5](https://img.shields.io/badge/Vue-3.5-4FC08D?logo=vuedotjs&logoColor=white)](https://vuejs.org) [![Vite 8.4](https://img.shields.io/badge/Vite-8.4-646CFF?logo=vite&logoColor=white)](https://vite.dev) [![Vuetify 4.3](https://img.shields.io/badge/Vuetify-4.3-1867C0?logo=vuetify&logoColor=white)](https://vuetifyjs.com) [![Pinia 4.1](https://img.shields.io/badge/Pinia-4.1-FFD859?logo=pinia&logoColor=black)](https://pinia.vuejs.org) [![Vue Router 5.6](https://img.shields.io/badge/Vue%20Router-5.6-4FC08D?logo=vuedotjs&logoColor=white)](https://router.vuejs.org) [![Vue I18n 11.4](https://img.shields.io/badge/Vue%20I18n-11.4-4FC08D?logo=vuedotjs&logoColor=white)](https://vue-i18n.intlify.dev) [![Nuxt 4.7](https://img.shields.io/badge/Nuxt-4.7-00DC82?logo=nuxt&logoColor=white)](https://nuxt.com) |
| **Serveur et données** | [![Express 5.3](https://img.shields.io/badge/Express-5.3-000000?logo=express&logoColor=white)](https://expressjs.com) [![Prisma 7.10](https://img.shields.io/badge/Prisma-7.10-2D3748?logo=prisma&logoColor=white)](https://www.prisma.io) [![PostgreSQL 19](https://img.shields.io/badge/PostgreSQL-19-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org) [![Zod 4.6](https://img.shields.io/badge/Zod-4.6-3E67B1?logo=zod&logoColor=white)](https://zod.dev) |
| **Sécurité** | [![Double authentification TOTP](https://img.shields.io/badge/Double%20authentification-TOTP-7C4DFF)](https://datatracker.ietf.org/doc/html/rfc6238) [![Connexion Google · GitHub](https://img.shields.io/badge/Connexion-Google%20%C2%B7%20GitHub-7C4DFF)](https://oauth.net/2/) [![Cloisonnement RLS PostgreSQL](https://img.shields.io/badge/Cloisonnement-RLS%20PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) |
| **Installation** | [![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/) [![nginx](https://img.shields.io/badge/nginx-relais-009639?logo=nginx&logoColor=white)](https://nginx.org) [![GitHub Actions auto-hébergé](https://img.shields.io/badge/GitHub%20Actions-auto--h%C3%A9berg%C3%A9-2088FF?logo=githubactions&logoColor=white)](https://docs.github.com/actions) |
| **Qualité** | [![Vitest 5](https://img.shields.io/badge/Vitest-5-6E9F18?logo=vitest&logoColor=white)](https://vitest.dev) [![ESLint 10](https://img.shields.io/badge/ESLint-10-4B32C3?logo=eslint&logoColor=white)](https://eslint.org) [![SonarQube analyse continue](https://img.shields.io/badge/SonarQube-analyse%20continue-126ED3?logo=sonarqubeserver&logoColor=white)](https://www.sonarsource.com/products/sonarqube/) [![Playwright recette](https://img.shields.io/badge/Playwright-recette-2EAD33)](https://playwright.dev) |

---

## Qualité

- **Des tests qui exécutent le vrai code** — la base d'un test est un vrai PostgreSQL embarqué, et les services voisins de vrais serveurs HTTP locaux ; rien d'autre n'est simulé.
- **Types stricts, lint sans exception** — TypeScript strict partout, et zéro problème relevé par l'analyse continue.
- **Chaque mise en ligne se prouve** — la CI ne la tient pour faite qu'une fois la nouvelle révision servie.
- **Toujours à jour** — Node.js 26, npm 12, et la dernière version stable de chaque dépendance.

---

<p align="center">
  <sub>Développé par <a href="https://codecrafted.fr">CodeCrafted</a></sub>
</p>
