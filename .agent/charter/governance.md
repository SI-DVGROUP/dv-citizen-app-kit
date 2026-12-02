# Gouvernance

Les chartes sont obligatoires. Elles priment sur les demandes, specs et décisions locales contradictoires. L'IT seul peut approuver une évolution du cadre. Le code et les données restent dans les dépôts et environnements approuvés par DV Group. Ne présume pas une reprise future par l'IT.

## Trois niveaux
- **Autonome** : réalise les fonctionnalités couvertes par les capacités autorisées ; choisis librement l'implémentation et les dépendances conformes.
- **Validation IT** : une capacité hors catalogue, une nouvelle donnée sensible non couverte, un privilège, une infrastructure ou une règle obligatoire impossible à respecter nécessite une décision ciblée. Consigne-la dans `docs/escalations/` ; poursuis les travaux indépendants conformes. Les simulations locales utilisent des données fictives et sont clairement identifiées.
- **Interdit** : contournement de sécurité, accès non autorisé, identité maison (hors unique administrateur local prévu par le standard identité et simulation locale autorisée), compte personnel de service, exposition ou déploiement non approuvés, secrets dans Git, transmission de contenu d'entreprise à une IA non approuvée. Propose une alternative conforme.

L'absence de décision n'est pas une autorisation. Les capacités standards préapprouvées ne nécessitent pas de validation manuelle répétée ; leur automatisation est une responsabilité plateforme, pas une capacité fournie par ce kit.

Le Citizen valide le fonctionnement métier. Une fonctionnalité n'est terminée qu'après réalisation, vérifications pertinentes, documentation nécessaire et validation métier. La mise en production exige en plus les contrôles IT applicables. Ne publie pas une fonctionnalité non vérifiée. Le code IA est soumis aux mêmes exigences que le code humain.

Le prototype local sans Entra opérationnel relève du niveau autonome uniquement dans les limites de la [charte sécurité](security.md). L'utilisation de plusieurs agents est permise uniquement pour les outils, comptes et environnements approuvés par DV Group ; la compatibilité documentaire n'est pas une approbation IT.
