# My-E commerce

Projet e-commerce MERN en TypeScript. Faire évoluer les parcours existants par petites étapes vers une application sécurisée et maintenable.

## Architecture et conventions

- `Frontend/` est l’application React et Vite. `src/main.tsx` monte `App.tsx`, qui configure React Router et les providers Auth et Cart. Les écrans sont dans `pages/` et les composants réutilisables dans `components/`. L’interface utilise Material UI. Les appels HTTP utilisent `fetch` et la constante `BASE_URL` de `src/Constants/baseURL.ts`.
- `Backend/` est l’API Express. `src/index.ts` initialise MongoDB via Mongoose et monte les routes `/user`, `/product` et `/cart`. Les handlers de `Routes/` appellent les services de `services/`. Les schémas et modèles Mongoose sont dans `models/`. `middlewares/validationJWT.ts` vérifie le JWT des routes protégées. Les types partagés au sein de chaque application sont dans `Types/`.
- Respecter la casse des chemins existants, le PascalCase des composants et pages React et les suffixes backend `Route`, `Service` et `Model`. Garder TypeScript en mode strict et suivre les conventions des fichiers voisins.
- Le frontend et le backend ont chacun leur `package.json` et leur `package-lock.json`. La CI GitHub Actions utilise Node.js 22 et vérifie les push et pull requests ciblant `master`.

## Git

| Branche | Rôle |
| --- | --- |
| `master` | Stable |
| `develop` | Intégration et tests |
| `feature/*` | Nouvelles fonctionnalités |
| `fix/*` | Corrections de bugs |
| `chore/*` | Configuration et maintenance |
| `backup-before-cleaning` | Sauvegarde à préserver |

- Vérifier la branche active et l’état du répertoire de travail avant toute modification. Préserver les changements déjà présents.
- Ne jamais modifier directement `master` ou `develop`.
- Ne jamais effectuer de commit, push, merge, reset ou changement de branche sans autorisation explicite.

## Développement

- Lire le code et suivre le parcours concerné avant de le modifier.
- Respecter l’architecture existante et préserver les fonctionnalités opérationnelles.
- Privilégier un code simple, maintenable et correctement typé. Éviter les dépendances inutiles.
- Présenter un plan avant toute modification importante. Demander une autorisation avant toute refonte globale.

## Sécurité

- Ne jamais afficher ni transmettre de secrets, notamment dans les logs, les réponses et les fichiers de suivi. Ne jamais commiter un fichier `.env` contenant des secrets.
- Vérifier l’authentification et l’autorisation côté API pour les routes affectées, notamment l’accès aux ressources de l’utilisateur. Une route protégée dans React sert à contrôler la navigation.
- Valider les données reçues par le backend, notamment le corps, les paramètres de route et la chaîne de requête.
- Ne jamais utiliser une base de production pour les tests. Le démarrage du backend appelle le peuplement initial du catalogue. Vérifier la base ciblée avant tout démarrage de validation.

## Commandes et validation

| Répertoire | Commande | Usage |
| --- | --- | --- |
| `Frontend/` | `npm run dev` | Serveur Vite |
| `Frontend/` | `npm run build` | Vérification TypeScript avec `tsc -b` et build Vite |
| `Frontend/` | `npm run lint` | ESLint |
| `Frontend/` | `npm run preview` | Prévisualisation du build |
| `Backend/` | `npm run dev` | Nodemon lance `ts-node ./src/index.ts` |
| `Backend/` | `npx tsc --noEmit` | Vérification TypeScript utilisée en CI |

- Le backend lit `DATABASE_URL` et `JWT_SECRET`. Il écoute sur le port 3001, également utilisé par `BASE_URL` dans le frontend. Consulter `Backend/.env.example` pour les noms des variables.
- Aucun script de test n’est déclaré dans les deux manifestes. Le backend ne déclare aucun script de build ni de lint.
- Vérifier la compilation TypeScript, exécuter les tests et le lint disponibles et vérifier les fonctionnalités affectées dans un environnement adapté.
- Signaler les contrôles échoués ou non exécutés et leur raison. Présenter les fichiers modifiés et les risques éventuels.

## Communication

- Communiquer en français et conserver les conventions de nommage du code existant.
- Expliquer les décisions techniques et distinguer les faits vérifiés des hypothèses.
- Attendre la validation de l’utilisateur avant de passer à une nouvelle fonctionnalité.
