# Cycle de travail

Applique [AGENTS.md](../AGENTS.md) et les chartes concernées. Ce cycle est un repère, pas une succession de phases à faire approuver.

- Comprendre le besoin et le projet existant ; réaliser les changements autorisés jusqu’à couvrir le besoin, sauf blocage réel. Ne t’arrête pas au premier résultat visuellement satisfaisant.
- Vérifier la [qualité du code](charter/code-quality.md) concerné et le résultat selon le risque : comportement, droits, entrées invalides, réexécutions et indisponibilités si concernés. Pour une création ou évolution fonctionnelle, exécute des vérifications des parcours et règles métier concernés, avec tests automatisés pertinents et contrôle de la persistance après rechargement ou redémarrage si nécessaire. Vérifie les droits côté serveur et les cas d’échec concernés. Un build ou un contrôle TypeScript ne démontre pas le fonctionnement métier ; nomme chaque contrôle selon ce qu’il exécute réellement. Si un contrôle est impossible, précise pourquoi et ce qui reste non vérifié. Ne supprime ni n’affaiblis un test pour masquer un échec ; respecte les migrations déjà appliquées et la procédure du projet. Applique les audits définis dans [la stack](charter/stack.md).
- Actualiser les specs vivantes si le comportement change significativement. Consigner les contrôles réellement exécutés, résultats et limites dans les traces projet, pas dans la spec fonctionnelle. Distinguer prévu, implémenté, vérifié et validé par le métier. Vérifier la concordance entre les critères fonctionnels et le comportement réel avant restitution.
- En cas de capacité non autorisée ou indisponible, utiliser le [modèle d’escalade](templates/escalation.md) et poursuivre les travaux indépendants conformes. Ne pas répéter indéfiniment une opération en échec.

Avant livraison, appliquer les exigences des chartes, notamment la sortie du prototype local et les contrôles IT applicables. Présenter le résultat en langage métier.
