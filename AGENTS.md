# AGENTS.md

Guide destiné aux agents de codage travaillant dans ce dépôt. Tout le code, les commentaires, les textes d'interface et les messages d'erreur d'API sont en **français** — conservez cette langue.

## Aperçu

Application de gestion de clientèle pour une régie (eau/électricité) : abonnés (`abonne`), contrats (`contrat`), compteurs (`compteur`), relevés (`releve`) et tarifs (`tarif`). Deux projets npm indépendants, sans outillage monorepo :

- `backend/` — Express 5 + `pg` (CommonJS), port 5000
- `frontend/` — React 18 + Vite 5 + react-router-dom 6 (ESM), port 5173

## Commandes

```bash
npm run install:all     # racine + backend + frontend (npm install partout)
npm run dev             # backend (nodemon :5000) + frontend (vite :5173, strictPort) via concurrently
npm run stop            # libère les ports 5000 et 5173 (anciens serveurs restés actifs)
npm run build           # build du frontend → frontend/dist

# Backend seul (nécessite un PostgreSQL local)
cp backend/.env.example backend/.env   # identifiants DB (git-ignored, obligatoire)
cd backend && npm run dev              # nodemon server.js → http://localhost:5000
cd backend && npm run create-user -- <username> <motdepasse> [nom] [admin|agent]
cd backend && npm run seed             # sauvegarde puis REMPLACE les données démo (utilisateurs conservés)

# Frontend seul
cd frontend && npm run dev             # http://localhost:5173
cd frontend && npm run preview         # sert frontend/dist
```

### Tests / lint / format

Il **n'y a aucune suite de tests, aucun linter et aucun formateur** configuré. Il n'existe donc pas de commande pour lancer un test unique, ni `npm test`, ni `npm run lint`. Si vous ajoutez des vérifications automatiques, introduisez-les explicitement (nouvelle commande + dépendances de dev) plutôt que de supposer leur existence. La seule vérification de build disponible est `npm run build` (frontend) — exécutez-la après toute modification du frontend.

## Architecture

- **Base de données** : la connexion vient de `backend/.env` (`DB_HOST/DB_PORT/DB_NAME/DB_USER/DB_PASSWORD`), chargée par `config/env.js` via `process.loadEnvFile` (pas de dotenv). `requis()` échoue vite avec un message clair si une variable manque — ne remettez jamais de credentials dans le code. La base `formation_db` héberge aussi d'autres projets (`etudiante`, `professeur`, `users`) : **ne jamais les toucher**. Pas de migrations ni de fichiers de schéma : le schéma n'est déduit que du SQL des contrôleurs, sauf `config/init-db.js` (attendu par `server.js` avant l'écoute ; migrations transactionnelles et idempotentes). L'unicité est gérée par la base : les contrôleurs mappent l'erreur PG `23505` en 400 au lieu de faire SELECT-puis-INSERT.
- **Backend** : pattern route/contrôleur strict par entité. `server.js` monte `route/<entity>.route.js` sous `/api/<entity>` (singulier : `/api/abonne`, `/api/releve`, …). Chaque contrôleur de `controller/<entity>.controller.js` écrit du SQL paramétré brut via `db.query(...)` (pas d'ORM) et renvoie du JSON ; les erreurs sortent en `{ message, error? }` avec statut 500. Dans les fichiers de route, les chemins spécifiques (ex. `/facture/:id`) doivent précéder les handlers génériques `/:id`.
- **Relevés** (`releve.controller.js`) : les relevés d'un compteur sont ordonnés par `(date_releve, id)`. `ancien_index` est toujours repris du `nouvel_index` du relevé précédent du même `compteur_id` ; la valeur du client n'est utilisée que pour le premier relevé. Création/modification/suppression en transaction (verrou `FOR UPDATE` sur la ligne compteur), re-chaînage du seul relevé suivant. `compteur_id` et `date_releve` obligatoires, `nouvel_index` borné entre relevés précédent/suivant. `Releves.jsx` reflète cet ordre (index hérité en lecture seule). Un **nouveau** relevé est refusé (400) tant que la date du relevé est antérieure à `contrat.date_debut + 1 mois` (un abonné tout juste souscrit ne peut pas encore être relevé) ; la règle ne s'applique pas à la correction d'un relevé existant.
- **Facturation automatique** (`service/facture.service.js`) : une facture par contrat et par mois — `facture` (UNIQUE `contrat_id, periode` 'AAAA-MM', numéro `FCT<contrat 6 chiffres>-AAAAMM`) + `facture_ligne` (une par relevé, `type` electricite/eau, `prix_unitaire` et montants figés). `genererFacture(client, releveId)`, `recalculerFacture`, `retirerReleve` avant suppression d'un relevé. Les taux de taxes vivent dans ce service. Statut `impayee`/`payee` ; toute modification touchant une facture payée est refusée avec 409 (`FactureVerrouillee`).
- **Règles d'intégrité** (`utils/integrite.js`) : suppression d'un abonné/contrat/compteur avec dépendances refusée en 409 avec un compte lisible (jamais de cascade). Statuts en listes fixes (`STATUTS_CONTRAT`, `STATUTS_COMPTEUR`), reflétés dans les `<select>` des pages. Relevé refusé sur contrat/compteur non actif. Tarif applicable seulement dans son `date_debut`/`date_fin`. Un contrat avec relevés ne peut pas changer d'abonné.
- **Sites** (`site`, page `Sites.jsx`) : quartiers identifiés par une référence numérique `code`. `abonne.site_id` obligatoire (FK). Les endpoints renvoient `site_code`/`site_quartier` ; les pages filtrent côté client avec `components/FiltreSite.jsx` (`correspondSite` : correspondance par préfixe). Import Excel : parse navigateur (`utils/importSites.js`, `read-excel-file`/`write-excel-file` épinglés, chargés en `import()` dynamique), aperçu, puis `POST /api/site/import` ré-valide tout et upsert par `code` en une transaction. Ne pas utiliser le paquet npm `xlsx` (vulnérabilités).
- **Stats** (`controller/stats.controller.js`) : `GET /api/stats?annee=&mois=&service=` calcule tout en SQL. Ne jamais calculer les chiffres du tableau de bord côté client depuis des listes complètes. Dans `Dashboard.jsx`, eau = `#1d71b8` et électricité = `#d9730d` ; m³ et kWh dans des graphiques séparés.
- **Réclamations** (`controller/reclamation.controller.js`, `Reclamations.jsx`) : tables `reclamation` (statut `Ouverte` → `En cours` → `Résolue`, CHECK) et `reclamation_suivi`. Le numéro affiché `R-0001` est dérivé de l'id. Chaque action s'exécute en transaction et ajoute une ligne de journal ; transitions interdites → 409. Types/canaux en listes fixes (`GET /api/reclamation`).
- **Auth** : `POST /api/auth/login` (public) → JWT (`config/auth.js`, secret depuis `JWT_SECRET` ou généré dans `backend/.jwt-secret`). Toutes les autres routes `/api/*` sont montées derrière `middleware/auth.middleware.js` dans `server.js` — **montez tout nouveau routeur d'entité de la même façon**. Pas d'inscription publique ; comptes créés par `scripts/create-user.js`. Limitation des tentatives en mémoire (5 échecs / 15 min / IP+username → 429).
- **Rôles** : `admin` ou `agent`. Actions admin gardées côté serveur par `middleware/role.middleware.js` (`exigerAdmin`, relit le rôle en base) : toute route DELETE, CRUD des tarifs, annulation de paiement. Le frontend ne fait que masquer les boutons (`authService.estAdmin()`). **Les nouvelles routes destructives doivent utiliser `exigerAdmin`.**
- **Dates** : `pg` renvoie des timestamps UTC. Utilisez `toInputDate` de `utils/format.js` (jamais `slice(0, 10)`) pour remplir un `<input type="date">`.

## Style de code

### Général

- **Langue** : commentaires, textes d'UI et messages d'erreur en français. Noms d'identifiants et variables en français quand c'est lisible (`validerAbonne`, `refusSuppression`), les acronymes/termes techniques en anglais sont acceptés.
- **Pas de commentaires superflus** : commentez le *pourquoi*, pas le *quoi*. Les commentaires existants sont en français.
- Pas d'emojis dans le code ni dans l'UI. Les icônes sont des SVG inline dans `components/Icons.jsx` (pas de bibliothèque d'icônes).
- Ne jamais commettre de secrets (`.env`, `.jwt-secret`) — déjà git-ignorés.
- Le `package.json` racine est de l'outillage uniquement (`concurrently`). N'y ajoutez **jamais** de dépendances applicatives : `chart.js` / `react-chartjs-2` appartiennent à `frontend/package.json`.

### Backend (CommonJS)

- `const x = require('...')` ; exports via `module.exports`. Pas de `import`/`export`.
- Indentation 4 espaces, points-virgules en fin d'instruction.
- Chaque entité suit le même squelette : `controller/<entity>.controller.js` + `route/<entity>.route.js`. Nommage des handlers : `getAll<Entite>`, `create<Entite>`, `update<Entite>`, `delete<Entite>` (ex. `getAllAbonne`).
- Tout le SQL est paramétré avec des placeholders `$1, $2, …` (jamais de concaténation de valeurs utilisateur).
- Gestion d'erreurs : `try/catch` dans chaque handler ; `console.error(err)` puis `res.status(500).json({ message: err.message })`. Mappez les codes PG courants en 400 (`23505` doublon, `23503` FK manquante) ; refusez les règles métier avec 409 et un message lisible. Validations d'entrée dans le contrôleur (retour `{ erreur }` → 400).
- Middleware d'ordre : `verifyToken` (dans `server.js`) puis, si besoin, `exigerAdmin` (dans la route).

### Frontend (ESM, JSX)

- `import ... from '...'` ; pas de points-virgules. Indentation 2 espaces.
- Fichiers : composants/pages en `.jsx` (PascalCase), services et utilitaires en `.js` (camelCase).
- Services : un fichier par entité dans `src/services/`, exposant un objet `export const <entity>Service = { getAll, create, update, remove, ... }` construit sur l'enveloppe `api` (`api.get/post/put/del`) de `src/services/api.js`. **Passez toujours par `api.js`** (gère le jeton, le JSON, la redirection 401 et les messages d'erreur).
- Pages CRUD : un composant par page dans `src/pages/`, pattern commun — état `loading`/`error`, `Modal` de formulaire, `Alert` pour le retour, rechargement (`load()`) après chaque mutation. Chaque liste est paginée côté client avec `components/Pagination.jsx` (`usePagination(liste, resetKey)` + `<Pagination pagination={pagination} />` sous le `</table>`).
- Formatage partagé dans `src/utils/format.js` (dates `formatDate`/`toInputDate`, montants `formatMoney`, badges `statutBadge`). Les règles de validation téléphone/email existent en miroir dans `backend/utils/validation.js` et `frontend/src/utils/validation.js` — **gardez-les synchrones**.
- Routage centralisé dans `src/App.jsx`. Toutes les pages passent par `components/RequireAuth.jsx` et `components/Layout.jsx`, sauf `/releves/:id/facture` (facture imprimable, pleine largeur).
- Hooks React nommés `use*` dans `src/hooks/` (ex. `useImpressionFacture.jsx`).

### CSS

- Tout le style est global dans `src/index.css` (pas de framework CSS). Utilisez toujours les variables `:root` (palette JIRAMA) — n'ajoutez pas de couleurs en dur ni d'accents par page. Rouge/vert réservés aux statuts. Exception : la page de connexion utilise ses propres variables `--login-orange*`.
- Impression de facture : `components/FactureDocument.jsx` (préfixe CSS `fj-`), portail vers `<body>` via `hooks/useImpressionFacture.jsx`.
