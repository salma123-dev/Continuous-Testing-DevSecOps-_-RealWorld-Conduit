# Continuous Testing & DevSecOps – RealWorld Conduit
-Projet démarré en septembre 2026
J'ai construit ce projet pour pratiquer le test continu et le DevSecOps sur une vraie application : [RealWorld Conduit](https://github.com/realworld-apps/realworld), un clone de Medium avec une API Nitro/Prisma (SQLite) et un frontend Angular.

L'idée est simple : aucune version ne doit être livrée sans avoir été testée, scannée et vérifiée sous charge. Si un contrôle échoue, le pipeline s'arrête.

## Ce que fait le projet

- Des tests API avec Postman/Newman (226 assertions) et des tests E2E avec Playwright sur les 4 parcours critiques : inscription, connexion, publication d'articles, commentaires.
- Un scan des images Docker avec Trivy. Après durcissement des images, il ne reste plus aucune vulnérabilité critique.
- Un test de charge avec k6 (p95 autour de 22 ms, 0 % d'erreurs).
- Un pipeline GitHub Actions avec 5 Quality Gates bloquantes : Newman, Playwright, Trivy, et k6 pour la latence et le taux d'erreur.

## Lancer le projet en local

Il faut Docker Desktop et Node.js 20.

```bash
npm install
npx playwright install chromium
docker compose up -d --build
```

Pour lancer les tests :

```bash
npm run test:api        # Newman
npm run test:e2e        # Playwright
npm run test:security   # Trivy
npm run test:perf       # k6
```

Les rapports sont générés dans le dossier `reports/`.

## Quelques choix

- **SQLite plutôt qu'une base séparée.** C'est le choix de l'application d'origine. La base est intégrée à l'image de l'API, donc chaque nouveau conteneur repart d'une base vide. Pour une vraie production, je passerais à PostgreSQL.

- **Les tests ont trouvé un vrai défaut sur l'API publique RealWorld** Elle accepte une inscription avec un e-mail déjà utilisé. J'ai laissé les tests tels quels au lieu de les assouplir


## Organisation du dépôt

```
.github/workflows/ci.yml   le pipeline
api-tests/                 collection Postman
e2e/                       tests Playwright
perf/                      test de charge k6
app/                       l'application (backend et frontend)
```

## Crédits

L'application vient du projet open source [RealWorld](https://github.com/realworld-apps/realworld) (licence MIT). Les tests, la conteneurisation et le pipeline sont mon travail
