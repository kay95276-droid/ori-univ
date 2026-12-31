# ORI-UNIV

ORI-UNIV est une application web d’exploration et d’orientation vers l’enseignement supérieur en Côte d’Ivoire. Le projet présent ici a été créé dans le dossier de cette conversation : aucun dépôt source ORI-UNIV existant n’était fourni à l’audit.

## Démarrage rapide

Prérequis : Node.js **22.5 ou plus récent**. L’application utilise `node:sqlite`; aucun téléchargement de paquet ni compilation n’est requis.

1. Copie `.env.example` vers `.env`.
2. Renseigne `ADMIN_EMAIL`, un `ADMIN_PASSWORD` d’au moins 10 caractères et `SESSION_SECRET` avec une valeur aléatoire de 32 caractères ou plus.
3. Démarre l’application avec `node --env-file-if-exists=.env server.mjs`.
4. Ouvre `http://127.0.0.1:4173`, puis connecte-toi avec le compte admin défini au premier démarrage.

Le serveur écoute sur `127.0.0.1` par défaut. Pour un hébergement, configure `HOST`, `PORT`, `DATABASE_PATH`, HTTPS, `NODE_ENV=production` et les secrets. En production, le démarrage refuse le secret de développement. La base SQLite est créée dans `data/ori-univ.sqlite`.

## Déploiement gratuit de démonstration sur Render

Le fichier `render.yaml` décrit un service Node gratuit dans la région de Francfort, avec HTTPS géré par Render et vérification de santé sur `/api/health`. Le déploiement automatique se déclenche après les mises à jour de la branche `main`.

Dans le tableau de bord Render, crée un Blueprint depuis ce dépôt GitHub privé, puis saisis `ADMIN_EMAIL` et `ADMIN_PASSWORD` dans les champs secrets. Choisis un mot de passe unique d’au moins 10 caractères. Render génère automatiquement `SESSION_SECRET` et fournit l’URL publique après le premier déploiement.

Le service de démonstration utilise le plan gratuit. Render le met en veille après 15 minutes sans trafic; le réveil peut prendre environ une minute. Sa base SQLite est temporaire : le catalogue initial est recréé au redémarrage, mais comptes, sessions, favoris, questionnaires sauvegardés et changements admin peuvent disparaître lors d’une mise en veille, d’un redémarrage ou d’un nouveau déploiement. Ce mode convient à une démo, pas à des données importantes. Un déploiement durable exige un stockage persistant payant ou une migration vers une base de données hébergée.

## Architecture

- `server.mjs` : serveur HTTP, API REST, validation, authentification, sessions et logique de recommandation.
- `public/` : interface responsive sans outil de compilation; `public/images/` accueille les images du projet.
- `migrations/001_init.sql` : schéma initial SQLite. Le serveur applique les créations de tables et index de façon idempotente au démarrage.
- `data/public-institutions.json` : données initiales et métadonnées de source/date.
- `scripts/import-catalog.mjs` : import contrôlé en lot depuis un fichier JSON.
- `test/api.test.mjs` : tests d’intégration HTTP avec une base SQLite isolée.

SQLite a été retenu parce que le dossier fourni ne contenait aucune architecture préexistante ni dépendances, et que le runtime Node disponible inclut SQLite. Le schéma et les requêtes sont isolés derrière une API; une migration vers PostgreSQL et Prisma reste possible lors d’un déploiement avec plusieurs instances ou une infrastructure PostgreSQL.

## Parcours disponibles

- Accueil, catalogue des établissements, détail d’un établissement.
- Catalogue des formations, filtres, détail de formation et comparateur (jusqu’à quatre fiches).
- Création de compte, connexion, déconnexion, favoris et espace personnel.
- Questionnaire progressif : intérêts, matières appréciées, aptitudes déclarées, préférences de travail, parcours scolaire et objectifs.
- Indice de compatibilité explicable par domaine; les réponses de parcours ne sont pas une preuve d’admissibilité.
- Tableau de bord admin : statistiques, CRUD des établissements et formations, attribution des rôles, édition de contenus.
- Import JSON avec URL HTTPS et date de vérification requises; les fiches peuvent être importées comme brouillons.

## API REST

| Méthode | Route | Accès | Usage |
|---|---|---|---|
| GET | `/api/health` | Public | Santé du service |
| POST | `/api/auth/register`, `/api/auth/login`, `/api/auth/logout` | Public | Compte et session |
| GET | `/api/auth/me`, `/api/profile`, `/api/favorites` | Connecté | Espace personnel |
| GET | `/api/institutions`, `/api/institutions/:id` | Public | Recherche et fiche |
| GET | `/api/programs`, `/api/programs/:id`, `/api/compare?ids=1,2` | Public | Recherche, fiche, comparaison |
| POST | `/api/assessments` | Public | Calcul de pistes; sauvegarde liée au compte si connecté |
| GET/POST/DELETE | `/api/favorites/:programId` | Connecté | Gestion des favoris |
| GET/POST/PUT/DELETE | `/api/admin/institutions`, `/api/admin/programs` | Admin | CRUD catalogue |
| GET/PATCH | `/api/admin/users` | Admin | Rôles et comptes |
| GET/PUT | `/api/admin/content` | Admin | Contenus éditoriaux |

Les sessions sont des jetons opaques transmis par cookie `HttpOnly`, `SameSite=Lax`; seule leur empreinte est stockée. Les mots de passe utilisent `scrypt` avec sel aléatoire. Les requêtes SQL sont paramétrées; le contenu injecté dans l’interface est échappé et une CSP limite les sources de scripts. Les sources et URLs de site acceptent uniquement HTTPS; les chemins d’image doivent rester sous `/images/`.

## Importer un catalogue

Copie `data/catalog-import.example.json`, remplace les exemples par des informations que tu as effectivement vérifiées et indique la source HTTPS ainsi que la date pour chaque établissement et formation. Les noms de domaine disponibles sont dans l’API `/api/domains`. Les formations doivent référencer un établissement présent dans la base ou dans le même fichier d’import.

Exécute :

```powershell
node --env-file-if-exists=.env scripts/import-catalog.mjs .\data\mon-catalogue.json
```

L’import s’exécute dans une transaction : une ligne invalide annule tout le lot. Les formations du fichier d’exemple sont des consignes de structure, pas des données réelles.

## Données du catalogue

Le jeu initial contient les neuf universités publiques nommées dans le répertoire « Universités publiques » du MESRS, avec une date de vérification et un lien de source enregistrés par fiche. La liste est consultable ici : [répertoire du MESRS](https://enseignement.gouv.ci/index.php/publications/sous-categorie/universites-publiques-28).

Le catalogue de départ ne contient pas encore de formations individuelles ni d’établissements privés. Ce choix évite de présenter des conditions, accréditations ou intitulés non contrôlés comme officiels. Le portail MESRS propose des répertoires distincts et évolutifs d’établissements et d’offres; ils doivent être importés puis vérifiés au niveau de chaque fiche avant publication : [offres privées du portail d’orientation](https://bac.mesrs-ci.net/offres/ets-prives) et [portail officiel MESRS](https://inscription.mesrs-ci.net/).

## Tests et validation

Sans installer de dépendances :

```powershell
node --check server.mjs
node --check public/app.js
node --test
```

Les tests démarrent un serveur local et une base de test jetable pour vérifier l’API, les filtres, les rôles, les comptes, les favoris, les recommandations, les validations et les opérations CRUD. Les règles responsive sont dans `public/styles.css` avec des points de rupture mobile/tablette.

## Limites actuelles

- Le corpus initial est volontairement partiel : seules les neuf universités publiques citées ci-dessus sont préchargées; aucun chiffre de complétude n’est revendiqué.
- Les offres de formation et établissements privés nécessitent une collecte/import vérifiée. Le test d’affinité n’affiche donc aucune formation de démonstration présentée comme réelle.
- Le test utilise une correspondance par domaines et réponses déclarées. Son indice n’est ni un diagnostic psychologique, ni une prédiction de réussite, ni une décision d’admission.
- L’application fournit des briques de sécurité de base pour un serveur unique. Avant un déploiement public à grande échelle, prévoir notamment limitation persistante des tentatives, supervision, sauvegardes, rotation des secrets et politique de confidentialité adaptée.
- La base livrée est SQLite, pas PostgreSQL/Prisma. Node/Pnpm de l’environnement de travail a refusé la création d’un lien symbolique dans son store; les vérifications ci-dessus s’exécutent directement avec Node et aucune dépendance tierce n’est nécessaire.
