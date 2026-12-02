# Utilisation multi-agents

Les fichiers de liaison sont des points d'entrée proposés, pas une garantie de chargement automatique. Les versions et modes des outils peuvent différer ; l'IT doit vérifier leur prise en compte dans les environnements autorisés.

| Agent | Point d'entrée proposé |
|---|---|
| Agent prenant en charge AGENTS.md (dont Codex) | `AGENTS.md` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| Claude Code | `CLAUDE.md` |
| Cursor | `.cursor/rules/dv-citizen.mdc` |
| Gemini CLI | `GEMINI.md` |
| Antigravity | `.agent/rules/dv-citizen.md` |

Pour tout autre agent ou mode ne chargeant pas ces fichiers, ouvrir le dépôt et demander explicitement : « Lis AGENTS.md et les chartes applicables, puis accompagne-moi dans la création de mon application. » Si l'agent ne peut pas accéder aux règles, ne pas l'utiliser pour des actions dépendant de celles-ci.

Avant diffusion, vérifier le chargement effectif des instructions et exécuter les scénarios de [revue comportementale](review-scenarios.md). Ne pas copier les chartes dans les fichiers de liaison. La liste ne vaut pas autorisation de transmettre des données à ces outils.
