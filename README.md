# Portfolio — Dukoua Nguessan Samuel Junior

🌐 **Portfolio en ligne : [https://portfolio.refontiq.com](https://portfolio.refontiq.com)**

Portfolio professionnel bilingue (français par défaut / anglais), construit avec Next.js, React et TypeScript.

## Positionnement

Développeur Full Stack, SaaS Builder, Product Engineer et fondateur de REFONTIQ, basé en Côte d’Ivoire et ouvert aux opportunités internationales.

Je construis des produits numériques à partir des besoins métier : cadrage, architecture logicielle, interfaces, API, données, intégrations, tests et maintenance.

Je prends en charge l'analyse des besoins, les choix techniques, l'implémentation, les tests et l'amélioration continue. Les outils de recherche et d'assistance peuvent soutenir certaines étapes, mais les décisions, la réalisation et la vérification du travail restent sous ma responsabilité.

Le portfolio distingue :
- les compétences mises en pratique dans les projets ;
- les technologies complémentaires abordées ou explorées ;
- les fonctionnalités implémentées dans les dépôts ;
- les intégrations et déploiements qui ne sont pas encore activés en production.

## Projets présentés

- **Transora** — API SaaS de transport interurbain en développement. Les paiements carte et Mobile Money sont confirmés manuellement; aucun prestataire de paiement n’est connecté.
- **Séjoura** — gestion des établissements, chambres, réservations, équipes, ménage, comptabilité et factures. Le checkout Wave automatisé est optionnel et nécessite des clés et webhooks configurés.
- **Trouvetou** — catalogue d’hôtels, résidences, écoles, cliniques et restaurants avec recherche, réservation hôtelière et demande de place scolaire.
- **Schooly** — le noyau de gestion scolaire documenté comme en service couvre la structure, les admissions, les réinscriptions, les places et un socle financier. Les bulletins et plusieurs modules pédagogiques restent en développement.
- **Refontiq Control Center** — outil interne utilisé notamment pour valider les demandes d’abonnement Séjoura; son code source n’est pas public.
- **StockPilot** — application web déployée de gestion des stocks et des achats, construite avec Vue 3, TypeScript, Python, FastAPI et MongoDB. Elle couvre les produits, les mouvements de stock, les fournisseurs, les achats, les réceptions, les frais, les paiements et le calcul des coûts d’acquisition. [Démo](https://stock-pilot-gamma-nine.vercel.app/) · [Code source](https://github.com/refontiq-dotcom/StockPilot).

Les cartes proposent le site et, lorsque le dépôt est public, le code source. Les visuels marqués « Illustration » sont conceptuels et ne sont pas présentés comme des captures des applications.

## Démarrer en local

```bash
npm install
npm run dev
```

Ouvrir http://localhost:3000.

## Vérifications

```bash
npm run lint
npx tsc --noEmit
npm run build
```

La CI GitHub Actions exécute ces contrôles sur les pull requests et les changements ciblant `main`.

## Éléments de publication à valider

- Vérifier les métadonnées SEO/Open Graph.
- Remplacer progressivement les visuels abstraits par des captures réelles autorisées et vérifiées.
- Vérifier les CV français et anglais à chaque mise à jour du profil.
- Confirmer les liens de contact et les profils publics avant diffusion.
- Ne jamais présenter une fonctionnalité en développement, une migration non appliquée ou une intégration fournisseur non activée comme disponible en production.

## Exactitude du parcours

Le début d'apprentissage en 2015 ne constitue pas une affirmation d'emploi ou d'expérience professionnelle depuis 2015. Les expériences professionnelles et la formation sont présentées séparément du parcours de développement.
