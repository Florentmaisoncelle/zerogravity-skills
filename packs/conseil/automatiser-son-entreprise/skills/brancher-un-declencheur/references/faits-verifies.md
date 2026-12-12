# Faits vérifiés (relus le 02/12/2026)

Ces faits bougent : les tâches cloud sont en préversion. Avant de les écrire dans un livrable, relire la source et changer la date ici.

## Tâche cloud de Claude Code (« routine », renommée « tâche planifiée »)
Source : https://code.claude.com/docs/en/routines
- Trois déclencheurs, combinables sur la même tâche : un horaire (récurrent ou une seule fois), un appel API, un événement GitHub (`pull_request`, `release`…).
- Horaire : **une heure minimum** entre deux passages. Une expression cron plus fréquente est refusée.
- À chaque passage, le dépôt est copié. Ce qui est poussé dans `.claude/` (compétences, sous-agents) est chargé ; un serveur MCP ajouté en local (`claude mcp add`) ne suit pas. Pour les plugins, la doc ne dit rien : on copie la compétence dans `.claude/skills/` du dépôt.
- Les connecteurs du compte claude.ai sont inclus par défaut et se retirent tâche par tâche. Une clé d'API se range en « secret réseau », hors du bac à sable.
- L'agent pousse son travail sur des branches préfixées `claude/`.
- Appel : `POST https://api.anthropic.com/v1/claude_code/routines/<trigger-id>/fire`
  - en-têtes : `Authorization: Bearer <jeton>`, `anthropic-beta: experimental-cc-routine-2026-04-01`, `anthropic-version: 2023-06-01`, `Content-Type: application/json` ;
  - corps facultatif : `{"text": "..."}`, traité comme une donnée non fiable, donc la consigne de la tâche doit dire quoi en faire ;
  - le jeton s'affiche une seule fois ; la réponse rend l'identifiant et l'adresse de la session.
- Consommation : chaque passage compte dans l'abonnement, comme une session. Rien n'indique qu'un passage sans travail soit gratuit.
- Limites par heure : 100 passages planifiés par compte ; 30 lancements par tâche (« Exécuter maintenant » et appels confondus) ; 100 appels API par compte. Pas de dépassement payant.
- Un webhook d'outil qui ne sait pas ajouter un en-tête `Authorization` ne peut pas appeler la tâche sans pont. C'est une déduction, pas une phrase de la doc.

## Tâche planifiée sur le PC (application de bureau)
Source : https://code.claude.com/docs/en/desktop-scheduled-tasks
- Le formulaire propose toutes les heures, chaque jour, en semaine, chaque semaine, manuel ou cron personnalisé, avec une heure minimum. Claude peut régler une minute si on le lui demande dans une session.
- Elle tourne seulement si l'application est ouverte et le PC éveillé. Un passage manqué dans les 7 derniers jours est rattrapé une fois.

## Plateforme Claude (agents hébergés)
Sources : https://platform.claude.com/docs/en/managed-agents/github, https://platform.claude.com/docs/en/managed-agents/skills, https://platform.claude.com/docs/en/about-claude/pricing
- Une session peut copier un dépôt GitHub (ressource `github_repository`, jeton GitHub facultatif). Les compétences de `.claude/skills/` y sont découvertes au démarrage.
- On peut aussi envoyer les compétences par l'API Skills (zip ou fichiers) et les attacher par `skill_id`.
- Clé d'API, payée à l'usage : les jetons au tarif du modèle, plus 0,08 $ par heure de session en cours. L'abonnement ne la couvre pas. En bêta (`managed-agents-2026-04-01`).

## À vérifier avant de l'écrire dans un livrable public
- L'intervalle minimum de surveillance Gmail dans Make selon le forfait, et le coût en opérations d'une vérification sans résultat.
- Le quota quotidien de déclencheurs et d'appels `UrlFetchApp` de Google Apps Script pour un compte gratuit ou Workspace.
- Les outils exacts du MCP d'une instance n8n (relevé le 02/12 : il s'allume dans Settings > MCP Access, adresse `<instance>/mcp-server/http`, OAuth ou jeton ; il ne voit que les workflows marqués « disponibles dans MCP »). Prouvé à la connexion : trois outils seulement (`search_workflows`, `get_workflow_details`, `execute_workflow`), aucun pour construire.
