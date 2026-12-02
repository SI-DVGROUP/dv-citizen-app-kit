# Qualité et maintenabilité du code

## Objectif

Produire des applications lisibles, maintenables, évolutives et facilement reprises par les développeurs de DV Group ou par un autre agent IA. Ces exigences définissent le niveau de qualité attendu, sans imposer une méthode d’implémentation.

## Principes

- Sépare clairement les responsabilités ; privilégie les modules cohérents et faiblement couplés.
- Applique SOLID, DRY, KISS et YAGNI de manière pragmatique.
- Privilégie la simplicité et la lisibilité ; évite la sur-ingénierie et les abstractions prématurées.
- Respecte les conventions cohérentes du projet existant.

## Taille et complexité

Privilégie les fichiers courts et les fonctions ciblées. Vise les seuils indicatifs suivants :

| Élément | Objectif en lignes |
|---|---:|
| Page Next.js | 100 |
| Composant React | 150 |
| Hook personnalisé | 100 |
| Contrôleur NestJS | 150 |
| Service métier | 200 |
| Fonction | 30 |

Un dépassement conduit à examiner la complexité et les responsabilités du code concerné. Ces seuils sont des repères, pas des critères bloquants d’audit ou de livraison. Ne découpe pas artificiellement un fichier et ne compresse pas le code ou le CSS pour respecter un seuil. Vérifie les responsabilités réelles des modules, pas seulement leur taille. Ils ne s’appliquent pas mécaniquement aux fichiers générés, migrations, schémas, configurations et tests.

## Lisibilité

Utilise des noms explicites et cohérents. Évite le code mort, les dépendances inutilisées, les duplications inutiles, les valeurs métier inexpliquées et les contournements injustifiés du typage (notamment `any`). Les commentaires expliquent les intentions et décisions non évidentes plutôt que de paraphraser le code. Évite les erreurs silencieuses.

## Architecture

Sépare la présentation, les comportements applicatifs, la logique métier et les accès aux données. Les pages composent principalement les éléments nécessaires à l’expérience utilisateur. La logique métier faisant autorité et les autorisations restent sous la responsabilité du backend conformément aux chartes DV Group. L’organisation des fichiers, les abstractions et les design patterns restent à ton appréciation.

## Maintenance

Tu es responsable de la qualité du code produit ou modifié. Améliore les portions concernées lorsque pertinent, sans refactoring massif sans rapport avec le besoin. Vérifie l’absence de régression selon les moyens disponibles. Les solutions temporaires et limitations significatives doivent être identifiables.

## Expérience utilisateur

Respecte le [Design System DV Group](stack.md). Produis des interfaces cohérentes, accessibles et adaptées aux usages et aux écrans concernés. Prévois des comportements compréhensibles en cas de chargement, d’absence de données ou d’erreur. Les actions, navigations et indicateurs présentés comme opérationnels doivent réellement fonctionner. Omet ou identifie clairement les éléments indisponibles, simulés ou incomplets ; ne présente pas une valeur statique comme une donnée métier calculée.

## Autonomie

Choisis librement les moyens techniques permettant d’atteindre ces objectifs. Le Citizen n’a pas à arbitrer les décisions relatives à la qualité du code. Les exigences de sécurité et de gouvernance restent applicables.
