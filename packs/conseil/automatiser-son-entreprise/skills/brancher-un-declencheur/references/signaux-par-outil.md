# Le signal de chaque outil

D'abord, chercher ce que l'outil émet vraiment : un webhook natif, ou un module « nouveau… » dans Make ou n8n. Quand il n'émet rien, on écoute sa trace. Une ligne qui n'est pas vérifiée dit « à vérifier » : on la vérifie dans la doc de l'outil avant de monter, puis on corrige cette table.

| Événement | Outil | Ce qu'on écoute | Comment |
|---|---|---|---|
| Fin d'une réunion | Google Meet | Le mail des notes Gemini (envoyé à l'organisateur), ou le document des notes dans Drive | Meet n'émet rien à la fin. On surveille Gmail par l'objet des notes, ou on surveille le dossier Drive. |
| Fin d'une réunion | Fireflies, Fathom, tl;dv | Leur webhook « transcription prête » | Il pointe vers le pont, qui ajoute le jeton et appelle la tâche. |
| Fin d'une réunion | Zoom | L'événement « enregistrement terminé » (webhook de l'application Zoom) | À vérifier selon le compte Zoom. |
| Mail reçu | Gmail | La boîte, avec un filtre (expéditeur, objet, libellé) | Le pont vérifie la boîte toutes les quelques minutes. C'est gratuit pour Claude. |
| Formulaire envoyé | Tally, Typeform, Google Forms | Le webhook du formulaire, ou « nouvelle réponse » dans le pont | Google Forms : par la feuille de réponses ou par Apps Script (`onFormSubmit`). |
| Rendez-vous réservé | Cal.com, Calendly | Le webhook « réservation créée » | |
| Fiche ou affaire qui change | HubSpot, Pipedrive | Les webhooks du CRM, ou leurs modules dans le pont | |
| Nouveau ticket | Zendesk, Intercom, Crisp | Le webhook « ticket créé » | |
| Demande de fusion ou version | GitHub | L'événement GitHub, réglé dans la tâche elle-même | Aucun pont. |
| Un état qui dure (devis sans réponse depuis 7 jours) | N'importe lequel | Aucun signal | Un horaire qui interroge l'état. C'est le seul cas où l'horaire est la bonne réponse même pour un délai court. |
