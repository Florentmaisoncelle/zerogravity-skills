# Monter la chaîne : les recettes

L'ordre ne change pas : l'agent marche à la main, sa sortie se relit, puis on branche le déclencheur, le pont, et on prouve de bout en bout. Les en-têtes et les limites : `faits-verifies.md`.

## A. Une tâche cloud de Claude Code (l'agent)
1. Copier la compétence dans `.claude/skills/<nom>/` du dépôt et pousser. Une compétence qui vit dans un plugin doit y être copiée, sinon le cloud ne la voit pas.
2. Sur https://claude.ai/code/scheduled, créer la tâche : la consigne (elle nomme la compétence et dit quoi faire du texte reçu), le dépôt, les connecteurs utiles (Gmail, Drive…) et ceux à retirer.
3. Écrire la sortie dans la consigne : un brouillon, une branche `claude/…`, ou une ligne « à valider ». Rien ne part chez un tiers.
4. « Exécuter maintenant » sur un cas réel, puis relire la session et la sortie.
5. Ajouter le déclencheur : un horaire, ou un appel (générer le jeton et le coller tout de suite dans le pont), ou un événement GitHub.

## B. n8n (auto-hébergé ; par son MCP si l'instance l'expose)
1. Un nœud qui écoute : « Gmail Trigger » (filtre sur l'objet ou le libellé, vérification chaque minute), ou « Webhook » si l'outil envoie lui-même un webhook.
2. Un nœud « HTTP Request » : méthode POST, l'adresse de la tâche, les quatre en-têtes, et pour corps `{"text": "<lien ou identifiant du mail>"}`. Le jeton va dans un identifiant n8n (« Header Auth »), jamais en clair dans le nœud.
3. Tester avec un vrai mail, puis activer le workflow.
4. Le MCP de l'instance (Settings > MCP Access) cherche et lance les workflows marqués « disponibles dans MCP » ; il n'en construit pas (trois outils : chercher, décrire, lancer ; prouvé le 02/12). Construire ou modifier : l'API publique de n8n (clé d'API) ou la compétence officielle de n8n, `n8n-skills:n8n-workflow-lifecycle-official`. Sans aucun accès, on rend le workflow en JSON à importer.

## C. Make
1. Module « Gmail : surveiller les mails » (filtre sur l'objet), ou « Webhooks : webhook personnalisé » si l'outil en envoie un.
2. Module « HTTP : faire une requête » : POST, l'adresse de la tâche, les quatre en-têtes, le corps JSON.
3. Régler l'intervalle du scénario (il dépend du forfait), tester, puis activer.

## D. Google Apps Script (gratuit, dans le compte Google)
1. Sur https://script.google.com, créer un projet. Le jeton se range dans les propriétés du script (`PropertiesService`), pas dans le code.
2. Une fonction cherche les mails non traités (`GmailApp.search('subject:"Notes" is:unread newer_than:1d')`), appelle la tâche avec `UrlFetchApp.fetch(url, {method: 'post', headers: {...}, contentType: 'application/json', payload: JSON.stringify({text: lien})})`, puis marque le mail comme traité (libellé ou lu), pour ne jamais l'envoyer deux fois.
3. Un déclencheur horaire de script, toutes les minutes ou toutes les 5 minutes.
4. Au premier lancement, la personne autorise l'accès à Gmail : c'est son geste.

## E. Sur la plateforme Claude (un produit pour d'autres)
Le programme de la personne (une fonction Supabase, un serveur) reçoit l'événement, ouvre une session d'agent par l'API avec la clé et le dépôt ou les compétences, puis range le résultat. Il n'y a pas de pont : c'est le programme qui décide.

## La preuve
Provoquer l'événement réel (envoyer le mail), voir la session s'ouvrir sur claude.ai/code et la sortie apparaître. Noter la date dans la fiche rendue. Si un maillon n'a pas été joué, l'état est « posé, à confirmer », avec le critère qui le confirmera.
