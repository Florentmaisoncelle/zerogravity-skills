---
name: trier-sa-boite
description: >-
  Fait un passage de tri sur les nouveaux mails d'une boîte professionnelle : trois seaux (à vous, brouillon
  prêt, traité), classement par conséquence et non par heure, promesses enfouies dans les fils, bruit
  compté sans être listé, brief court. Un mail « stop » ou une demande de droits sort toujours en tête.
  À utiliser pour « trie ma boîte mail », « qu'est-ce qui m'attend dans mes mails ? », « j'ai trois cents
  non lus », « est-ce que j'ai oublié de répondre à quelqu'un ? », « fais-moi le brief du matin ». Étape 2
  de /automatiser-son-entreprise:tenir-sa-boite-mail ; appelle /automatiser-son-entreprise:inbox-manager.
metadata:
  scope: "un passage de tri sur la boîte de réception d'une TPE ou PME française, Gmail (testé) ou texte collé ; Outlook non testé"
  owns: "le fichier 02-tri.md d'un passage, la liste d'exclusion des oppositions, la règle « une opposition sort en tête »"
  consumes: "regles.md, libelles.md, transmission.md de boite-mail/ ; /automatiser-son-entreprise:inbox-manager ; le connecteur Gmail en lecture"
---

# /automatiser-son-entreprise:trier-sa-boite : un passage, une liste courte de ce qui attend la personne

## Ce qu'elle fait

Elle lit les nouveaux messages une seule fois et en tire : le tri, le brief, ce qui se range, ce qui se transmet. Elle ne balaie jamais tout l'historique. La passe elle-même est faite par `/automatiser-son-entreprise:inbox-manager` (trois seaux, classement par conséquence, extraction de ce que le fil demande, promesses enfouies) ; cette compétence dit seulement ce que notre surcouche change.

Règle commune du pack : brouillon seulement, la personne envoie ; aucun outil d'envoi du connecteur (`send_message`, `reply`, `forward`) ; aucune désinscription, suppression, archivage d'un mail d'une personne ni filtre créé sans son oui.

## Avant de commencer

- Les réglages existent (`regles.md`, `libelles.md`, `transmission.md`, `voix.md`). Sinon, lancer `/automatiser-son-entreprise:regler-sa-boite` d'abord.
- `inbox-manager` est dans le pack (compétence d'Anthropic, Apache 2.0) : rien à installer.
- Périmètre : la boîte de réception, depuis le dernier passage (lu dans `journal.md`), plus les fils restés sans réponse depuis deux semaines. Métadonnées d'abord (expéditeur, objet, date), le corps seulement quand il faut décider.
- **Passages de main d'inbox-manager et speed-to-lead** : ces compétences d'Anthropic renvoient parfois vers des voisines restées hors du pack (`ap-processor`, `invoice-chase`, `crm-autopilot`, `outreach-composer`…). Une facture fournisseur ou une relance d'impayé va au workflow tenir-ses-finances, un suivi de prospect au pack de prospection ; si ce pack n'est pas installé, la ligne reste dans « ce qui attend » avec le geste à faire à la main. Le bloc `## Business context` qu'elles cherchent est remplacé par `regles.md` et `voix.md`.
- Outlook et Microsoft 365 : non testé. Repli : la personne colle ou transfère le texte des mails ; même tri, mêmes brouillons à copier.
- Piège Gmail : une recherche par identifiant de libellé rend zéro sans erreur. Chercher par nom (`label:Clients`) et recouper avec le compteur de `list_labels`. Un zéro n'est pas « rien à faire ».

## Étapes

1. **Opposition d'abord.** Avant tout classement, repérer les mails qui disent « stop », « désinscrivez-moi », « ne me contactez plus », « retirez-moi de votre liste », « arrêtez de m'écrire ». Ils sortent en tête du brief, ne reçoivent **jamais** de brouillon commercial, et l'opposition s'ajoute à la liste d'exclusion. Si la personne a déjà une liste dans son CRM ou son outil d'envoi, on l'y propose ; sinon `boite-mail/exclusions.md` (voir plus bas). La désinscription d'un expéditeur est une proposition à valider, jamais un geste fait seul.
2. **Droits des personnes.** Un mail qui demande l'accès à ses données, leur correction ou leur effacement sort aussi en tête, avec la date de réception et l'échéance : un mois (article 12.3 du RGPD). Le fond de la réponse revient à la personne ; on peut préparer un accusé de réception sans engagement, en brouillon.
3. **Lire les règles.** `regles.md` (qui compte, urgent, bruit, prospection reçue : passe ou bruit selon la règle écrite, jamais supposée), `libelles.md`, `transmission.md`.
4. **Lancer la passe d'Anthropic.** Appeler `/automatiser-son-entreprise:inbox-manager` sur le périmètre ci-dessus, en lui imposant ceci : pas d'envoi après un « oui » (nos brouillons restent des brouillons, étapes 6 et 7 de la pièce d'origine ignorées), pas d'archivage « après envoi », pas de rendu HTML par défaut (brief en texte court, écrit dans `02-tri.md`), vouvoiement, ton français.
5. **Une décision par message.** Chaque mail reçoit un numéro (`M01`…), une nature, une décision (agir, répondre, router, attendre, info, bruit, doute), une urgence, un responsable (rôle ou `P01`). Un doute n'est jamais archivé : il reste visible dans le brief.
6. **Le bruit se compte, il ne se liste pas** : « 38 messages traités : 20 notifications, 11 newsletters, 7 reçus », avec la définition de « traité ». Un libellé range, il ne cache pas : un mail d'une personne, d'un client, un rendez-vous ou une échéance restent dans la boîte.
7. **Passer le relais, sans l'exécuter.** Une facture fournisseur, une demande entrante, un impayé, un cas délicat : le brief nomme la suite (`/automatiser-son-entreprise:repondre-vite-aux-demandes`, `/automatiser-son-entreprise:tenir-ses-finances`, `/automatiser-son-entreprise:traiter-les-demandes-clients`) et laisse la personne décider du transfert.
8. **Données sensibles.** Une demande de changement de coordonnées bancaires, un paiement urgent, un mot de passe ou un code : « à la personne », aucun brouillon, domaine de l'expéditeur vérifié lettre à lettre. Jamais de numéro de sécurité sociale, d'IBAN, de pièce d'identité ni de carte dans un fichier ou un brouillon.
9. **Écrire** `02-tri.md` et la ligne du journal.

## Forme du brief

```text
En tête      O01 opposition (à traiter) · D01 demande de droits, échéance JJ/MM
À vous       M03 devis à valider, M07 question du comptable (échéance vendredi)
Brouillon    M02, M05, M09 : réponses prêtes, à relire
Traité       38 messages (20 notifications, 11 newsletters, 7 reçus)
Doute        M12 : nature incertaine, laissé dans la boîte
```

Dix lignes au plus, classées par conséquence : une échéance vendredi passe avant une question reçue ce matin.

## Ce qu'elle ne fait jamais

- Répondre à une opposition par un message de vente, ou la traiter comme du bruit.
- Archiver, supprimer, désinscrire, déplacer un mail d'une personne ou créer un filtre sans oui.
- Écrire un nom, une adresse de personne ou un contenu de mail dans le dossier d'état : des numéros, jamais des noms.
- Inventer un prix, une date ou un engagement ; lister trois cents objets de mails (c'est le problème, pas la solution).

## Ce qu'elle écrit

`boite-mail/<AAAA-MM-JJ>/02-tri.md` : brief de dix lignes au plus (en tête : oppositions et droits avec échéance), tableau des mails par numéro (nature, décision, urgence, responsable), promesses échues par numéro, compte du bruit, doutes. Et `boite-mail/exclusions.md`, seulement quand la personne n'a pas de liste ailleurs : le seul fichier du dossier qui porte une adresse (celle de l'expéditeur qui s'oppose, sans nom ni contenu), parce qu'une opposition ne se respecte pas sans elle.

*Adapté de `automatiser-son-entreprise:inbox-manager` (avec `reference/triage_rules.md`, `reference/gotchas.md` et `shared/gmail-inbox-traps.md`), Anthropic, Apache 2.0, appelé et non recopié.*
