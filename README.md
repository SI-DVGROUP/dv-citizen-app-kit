# DV Citizen Spec Kit — V2.7

Cadre documentaire pour créer des applications métier avec une IA dans le périmètre DV Group. Aucun starter, service ou pipeline opérationnel n'est fourni. Le kit permet à l’agent d’initialiser une application fonctionnelle dans un dépôt autorisé, même vide. Un prototype métier local reste évolutif et respecte la stack applicable.

## Pour le Citizen
Ouvre le dépôt approuvé dans ton agent IA autorisé, demande-lui de suivre `AGENTS.md` et décris simplement ton besoin. Réponds aux questions métier et valide les résultats. L’agent gère les choix techniques, les specs, le démarrage local, les corrections et les vérifications dans les limites de ses permissions. Il ne te délègue pas les opérations techniques qu’il peut réaliser. La mise en production reste sous gouvernance IT. Il peut proposer une alternative métier utile ; tu restes libre de choisir dans le cadre autorisé.

Les interfaces utilisent obligatoirement le Design System DV Group, y compris les polices fournies ; les parcours métier restent libres.

## Pour l'IT
Les règles obligatoires sont dans `.agent/charter/`. La [charte de qualité](.agent/charter/code-quality.md) fixe les attentes de maintenabilité et des seuils indicatifs, sans imposer une architecture interne. Les specs vivantes sont dans `specs/` et les escalades dans `docs/escalations/`. Les versions sont gérées dans les projets applicatifs, pas dans le kit. Les capacités non confirmées restent soumises à validation IT.

Les instructions ne remplacent pas les permissions réelles, les contrôles de dépôt, les audits ou les contrôles de déploiement.

## Agents IA
Utilise uniquement un agent approuvé par DV Group. Consulte [la mise en route multi-agents](docs/agents.md). Les règles communes restent dans `AGENTS.md` et `.agent/charter/`.
