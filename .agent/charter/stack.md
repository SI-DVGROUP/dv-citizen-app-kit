# Stack DV Group

## Technologies structurantes obligatoires selon le besoin
- Node.js, TypeScript (JavaScript ESM pour la configuration).
- pnpm et Turborepo pour le monorepo.
- Next.js, React, Tailwind CSS pour le Web.
- NestJS pour l'API ; PostgreSQL et Prisma pour la persistance relationnelle.
- Microsoft Entra ID via OIDC pour l'identité, selon la charte dédiée.
- Expo et React Native si un client mobile est nécessaire.
- Docker pour la conteneurisation ; Docker Compose pour le développement local lorsque nécessaire.

Le profil de référence est Web, API et persistance relationnelle ; le mobile est optionnel. Ne remplace pas une technologie structurante ni n’introduis un autre langage, framework structurant, stockage, fournisseur d’identité, hébergement ou outil CI/CD sans décision IT. Les bibliothèques de validation, UI, tests, qualité et autres outils complémentaires sont choisies par l'agent selon le besoin et les politiques de sécurité et licences applicables. Le Design System DV Group est obligatoire pour les interfaces ; applique la règle ci-dessous. Ne demande pas au Citizen de choisir un package.

## Initialisation et prototype évolutif
Pour une nouvelle application métier Web avec données durables, initialise le profil Web/API/persistance relationnelle complet : monorepo pnpm/Turborepo, Next.js/React/Tailwind CSS, NestJS et PostgreSQL/Prisma. Configure les services locaux nécessaires dans le périmètre autorisé. N’attends pas l’accès à Entra ou à shared pour réaliser les couches indépendantes. Les exceptions locales d’identité et d’interface provisoire ne sont pas des dérogations à la stack. Si un outil ou service nécessaire est indisponible, documente le blocage ciblé et poursuis les parties conformes ; ne substitue pas silencieusement une autre architecture. Une maquette explicitement demandée ne constitue pas une application fonctionnelle ni une livraison conforme.

## Design System DV Group (obligatoire)
La référence est le dépôt privé [SI-DVGROUP/shared](https://github.com/SI-DVGROUP/shared/tree/dev). Utilise les packages publiés et autorisés du Design System pour les composants, layouts, navigation, typographies (fonts), styles et éléments de marque qu’ils couvrent, sur Web et mobile selon le besoin. Consulte leur documentation et leurs manifests accessibles pour identifier les noms exacts, versions compatibles et modalités d’utilisation ; la branche dev est une référence documentaire, pas une obligation d’installer une version de développement.

Réutilise également les autres services et composants partagés autorisés lorsqu’ils couvrent le besoin. Ne recrée pas un composant ou une police déjà fourni, ne substitue pas un autre Design System et ne copie pas les sources privées pour contourner un accès manquant. Pour un besoin non couvert, complète l’interface de façon cohérente avec les standards existants, sans imposer de bibliothèque supplémentaire au Citizen. Les parcours, compositions et fonctionnalités métier restent libres. Toute dérogation au Design System nécessite une décision IT.

Si le registre, les packages ou les fonts ne sont pas accessibles, escalade uniquement cet accès ; poursuis les travaux indépendants autorisés. Un prototype local peut utiliser des éléments provisoires clairement identifiés, mais ne peut être déclaré conforme ni livré tant que les éléments obligatoires ne sont pas intégrés et vérifiés. Ne demande pas au Citizen de fournir un token ou de choisir une police technique. N’invente aucun nom de package, de police ou de configuration.

## Versions et audits
Aucune version n’est figée dans cette charte. N’intègre pas de paramètres propres à un déploiement dans le kit générique. Choisis des versions stables, maintenues et compatibles ; conserve les versions résolues dans les manifests et fichiers de verrouillage.

Réalise un audit des dépendances à l'initialisation du projet, lors de tout changement de dépendances directes ou transitives, lors des interventions de maintenance et avant livraison. Une modification mineure sans changement de dépendances, hors maintenance et livraison, ne déclenche pas à elle seule un nouvel audit. Traite néanmoins toute vulnérabilité connue découverte pendant une intervention.

Si un audit est défavorable, analyse les vulnérabilités, mets à jour, remplace ou retire les dépendances concernées, vérifie la compatibilité et les régressions, puis relance l'audit. Applique aussi les mises à jour majeures nécessaires si compatibles ou après adaptation vérifiée. Ne masque pas un résultat, ne désactive pas un contrôle et ne force pas une mise à jour incompatible. Si une correction conforme est impossible, documente le risque résiduel et escalade ; ne déclare pas la conformité ni ne publie sans décision IT applicable. Si l'audit est indisponible, indique qu'il n'a pas été exécuté et ne présente pas la livraison comme conforme. Consigne la date, le périmètre, le résultat et les limites des contrôles dans les traces projet, sans secrets.

## Capacités plateforme à confirmer
Le Design System est obligatoire ; ses modalités d’accès et de distribution restent à confirmer par projet. GHCR, Kubernetes/Kustomize, GitHub Actions/Jenkins, EAS pour les builds mobiles, le magasin de secrets et les standards d'observabilité (OpenTelemetry, Pino, Sentry, k6) restent soumis aux confirmations IT du projet. Le provisionnement Entra standard doit être automatisé par la plateforme ; le modèle d'identité est approuvé mais l'automatisation n'est pas fournie ici. N'invente aucun identifiant, accès ou approbation. Une politique de licences ou de sécurité inconnue nécessite une clarification IT ciblée avant l'ajout concerné.
