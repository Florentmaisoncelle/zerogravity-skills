---
name: rediger-dans-sa-voix
description: >-
  Rédige chaque brouillon de réponse dans la voix de la personne (vouvoiement ou tutoiement selon le
  destinataire, formules, longueur), directement dans le fil, sans inventer un prix, une date ni un
  engagement absents du fil, et sans recopier de donnée sensible. Les cas délicats (retard, refus,
  escalade) sont renvoyés au pack demandes clients. À utiliser pour « écris la réponse à ce mail »,
  « prépare mes réponses », « réponds comme moi », « fais un brouillon pour ce client ». Étape 4 de
  /automatiser-son-entreprise:tenir-sa-boite-mail ; s'appuie sur voix.md.
metadata:
  scope: "la rédaction des brouillons de réponse d'une TPE ou PME française, en français, brouillon seulement"
  owns: "le fichier 04-brouillons.md d'un passage ; la règle « jamais un prix, une date ou un engagement qui n'est pas dans le fil »"
  consumes: "voix.md, regles.md, 02-tri.md et 03-demandes.md de boite-mail/ ; /automatiser-son-entreprise:inbox-manager ; le connecteur Gmail (create_draft)"
---

# /automatiser-son-entreprise:rediger-dans-sa-voix : une réponse qui ressemble à la personne, jamais envoyée à sa place

## Ce qu'elle fait

Pour chaque message qui demande une réponse, elle écrit un brouillon dans la messagerie (dans le fil quand le connecteur le permet), avec la voix de `voix.md`. Les patterns de réponse par type de mail viennent de `/automatiser-son-entreprise:inbox-manager` ; cette compétence dit ce que notre surcouche impose en France.

Règle commune du pack : brouillon seulement, la personne envoie ; aucun outil d'envoi du connecteur (`send_message`, `reply`, `forward`), seulement la création de brouillon (`create_draft`) ; aucune désinscription, suppression, archivage d'un mail d'une personne ni filtre créé sans son oui.

## Avant de commencer

- `voix.md` existe. Si elle porte « non apprise », écrire sobre et neutre, le dire en tête de `04-brouillons.md`, et proposer de nourrir la voix avec trois mails dont la personne est contente. Jamais de personnalité inventée.
- `02-tri.md` et `03-demandes.md` du passage donnent la liste des mails à traiter (décision « répondre »).
- customer-support est conseillé pour les cas délicats : `claude plugin install customer-support --marketplace anthropics/knowledge-work-plugins`.
- Gmail : testé. Outlook et Microsoft 365 : non testé. Sur du texte collé, le brouillon s'affiche dans le chat, prêt à copier.

## Étapes

1. **Écarter ce qui ne reçoit pas de brouillon.**
   - un mail d'opposition (« stop », « désinscrivez-moi », « ne me contactez plus ») : aucun brouillon commercial, jamais ;
   - une demande de changement de coordonnées bancaires, de paiement urgent, de mot de passe ou de code : à la personne, sans brouillon ;
   - une décision qui revient à la personne seule (accepter une remise, un litige, un licenciement) : à la personne, avec les faits en trois lignes.
2. **Cas délicats.** Un retard à annoncer, un refus, une escalade, un client mécontent : renvoyer vers `/automatiser-son-entreprise:traiter-les-demandes-clients` (qui s'appuie sur la compétence de réponse délicate du plugin customer-support). Le brouillon n'est pas écrit ici.
3. **Écrire dans le fil.** D'abord la réponse à la question posée. Longueur proportionnée au fil : une question d'une ligne, une réponse d'une ligne. Vouvoiement par défaut ; `voix.md` dit s'il faut tutoyer tel type de destinataire. Salutation et formule de fin exactes de `voix.md`.
4. **Rien d'inventé.** Aucun prix, aucune date, aucun délai, aucun engagement qui ne figure pas déjà dans le fil, dans `regles.md` ou dans une réponse de la personne. Quand il en faut un : un repère visible dans le brouillon (`[à compléter par vous : prix]`) et la ligne « à compléter » dans `04-brouillons.md`. Une phrase sans date reste permise (« je reviens vers vous avec un devis ») ; avec une date, seulement si la personne l'a donnée.
5. **Données sensibles.** Ne pas recopier dans un brouillon un numéro de sécurité sociale, un IBAN, une pièce d'identité, une carte, ni les coordonnées d'un tiers qui n'est pas dans la conversation. Citer le strict nécessaire.
6. **Relire avant de rendre.** Contrôles : une demande répondue en premier ; pas de formule que `voix.md` interdit ; aucune mention « message automatique » ; rien d'absent du fil. Un brouillon qui échoue un contrôle est corrigé ou marqué « à compléter », jamais rendu comme prêt.
7. **Créer le brouillon** par `create_draft` (jamais `send_message`, `reply`, `forward`), puis écrire la ligne dans `04-brouillons.md` et au journal. Les corrections de la personne sur le brouillon alimentent `/automatiser-son-entreprise:apprendre-de-ses-corrections`.

## Repères dans un brouillon

- Un champ manquant s'écrit entre crochets, avec le nom de la chose attendue : `[à compléter par vous : prix]`, `[à compléter par vous : date]`.
- Un brouillon avec un champ ouvert reçoit l'état « à compléter » : la personne le voit avant d'envoyer.
- Trois mails dans un même fil : le brouillon répond au dernier, il ne reprend pas le début de la conversation.
- Une pièce jointe n'est jamais annoncée sans exister : le brouillon dit « [pièce jointe à ajouter par vous] ».

## Ce qu'elle ne fait jamais

- Envoyer, répondre ou transférer par le connecteur.
- Écrire un brouillon commercial à quelqu'un qui a dit « stop ».
- Inventer un prix, une date, un délai ou un engagement.
- Copier la voix d'une autre personne que celle du réglage, ou mettre dans `voix.md` des phrases de mails de tiers.
- Écrire dans le dossier d'état un nom, une adresse, un contenu de brouillon : des numéros, jamais des noms.

## Ce qu'elle écrit

`boite-mail/<AAAA-MM-JJ>/04-brouillons.md` : un index, une ligne par brouillon (`B01`…) avec le numéro du mail (`M01`), le type de réponse, l'état (prêt, à compléter, refusé avec la raison) et le champ à compléter s'il y en a. Jamais le texte du brouillon : il vit dans la messagerie.

*Adapté de `automatiser-son-entreprise:inbox-manager` (`reference/reply_drafting.md`) et de `shared/voice-profile.md`, Anthropic, Apache 2.0, appelés et non recopiés.*
