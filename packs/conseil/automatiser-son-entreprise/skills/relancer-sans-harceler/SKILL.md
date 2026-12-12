---
name: relancer-sans-harceler
description: >-
  Repère les fils restés sans réponse, les devis envoyés et les promesses échues, prépare un brouillon de
  relance, espace les relances et s'arrête dès qu'il y a une réponse ou une opposition. Ne relance jamais
  quelqu'un qui a dit « stop », ne touche pas aux factures impayées (renvoi vers /automatiser-son-entreprise:tenir-ses-finances)
  et n'envoie rien. À utiliser pour « qui dois-je relancer ? », « relance mes devis sans réponse »,
  « j'ai promis de revenir vers quelqu'un », « prépare mes relances de la semaine ». Étape 5 de
  /automatiser-son-entreprise:tenir-sa-boite-mail.
metadata:
  scope: "les relances par mail d'une TPE ou PME française, vers des personnes avec qui un échange existe déjà"
  owns: "le fichier 05-relances.md d'un passage ; le calendrier d'espacement des relances et la règle d'arrêt"
  consumes: "regles.md, voix.md, 02-tri.md de boite-mail/ ; /automatiser-son-entreprise:rediger-dans-sa-voix ; le connecteur Gmail en lecture et pour create_draft"
---

# /automatiser-son-entreprise:relancer-sans-harceler : relancer au bon moment, assez pour être entendu, jamais plus

## Ce qu'elle fait

Elle trouve ce qui est en attente de l'autre côté (un devis, une question, une promesse que la personne a faite) et prépare la relance. Elle espace les relances, s'arrête sur une réponse ou sur une opposition, et laisse toujours la personne envoyer.

Règle commune du pack : brouillon seulement, la personne envoie ; aucun outil d'envoi du connecteur (`send_message`, `reply`, `forward`) ; aucune désinscription, suppression, archivage d'un mail d'une personne ni filtre créé sans son oui.

## Avant de commencer

- Réglages faits ; `voix.md` lu. Le calendrier d'espacement est écrit dans `regles.md` (rubrique « Relances »). Valeurs par défaut proposées, modifiables par la personne : un premier rappel après sept jours sans réponse, un second sept jours plus tard, puis arrêt. Ce sont des choix de pratique, pas des règles légales.
- Les impayés ne passent pas ici : une facture que le client n'a pas payée relève de `/automatiser-son-entreprise:tenir-ses-finances`. Si un fil de relance est en réalité un impayé, l'écrire « renvoyé » et s'arrêter.
- Cette compétence relance des personnes avec qui un échange existe (clients, devis demandés, fils ouverts). Elle n'est pas un outil de prospection à froid.
- Gmail : testé, lecture des messages envoyés et des fils. Outlook et Microsoft 365 : non testé. Repli : la personne colle ses envois récents et leurs réponses.

## Étapes

1. **Lister les candidats.** Trois sources : les mails envoyés par la personne sans réponse depuis le délai de `regles.md` ; les devis ou propositions envoyés (repérés par le libellé de `libelles.md` ou par la mention dans `02-tri.md`) ; les promesses échues relevées au tri (« je reviens vers vous mardi »). Au plus trente fils par passage, les plus anciens en premier.
2. **Retirer ce qui ne se relance pas.**
   - une personne dans la liste d'exclusion ou qui a écrit « stop » : jamais relancée, jamais de brouillon ;
   - un fil où l'autre a répondu depuis, ou a écrit qu'il reviendrait vers la personne : on attend ;
   - un impayé : renvoi vers `/automatiser-son-entreprise:tenir-ses-finances` ;
   - un fil qui a déjà reçu le nombre de relances prévu : arrêt, `terminé sans réponse`.
3. **Calculer la prochaine relance.** Numéro de la relance (première, seconde), date prévue d'après le calendrier de `regles.md`. Une relance trop rapprochée n'est pas préparée : elle apparaît avec sa date.
4. **Préparer le brouillon** en appelant `/automatiser-son-entreprise:rediger-dans-sa-voix` avec le fil. La relance apporte quelque chose (une question claire, un rappel de la date, une aide pour décider) et ne répète pas le premier message. Aucun prix, aucune date, aucun engagement absent du fil. Pas de formule de pression.
5. **Arrêt automatique.** Dès qu'une réponse arrive, la relance se clôt. Si la réponse est une opposition, ajouter à la liste d'exclusion (voir `/automatiser-son-entreprise:trier-sa-boite`) et ne plus rien préparer pour cette personne.
6. **Écrire** `05-relances.md` et la ligne du journal. Si rien n'est dû : `sans objet`.

## Exemple de lecture du calendrier

| Fil | Source | Relance | Date prévue | État |
|---|---|---|---|---|
| R01 | devis envoyé | 1 | JJ/MM | brouillon prêt |
| R02 | question sans réponse | 2 | JJ/MM | en attente de la date |
| R03 | promesse échue | 1 | JJ/MM | brouillon prêt |
| R04 | devis envoyé | 2 faite | | terminé sans réponse |

Un fil terminé sans réponse n'est pas relancé une fois de plus. Si la personne veut insister, elle l'écrit elle-même et la règle de `regles.md` reste inchangée.

## Ce qu'elle ne fait jamais

- Envoyer une relance, programmer un envoi, ou répondre à la place de la personne.
- Relancer quelqu'un qui a dit « stop », se désinscrire pour lui, ou lui écrire un message de vente.
- Dépasser le nombre de relances écrit dans `regles.md`.
- Traiter un impayé ou citer une règle de recouvrement : c'est `/automatiser-son-entreprise:tenir-ses-finances`.
- Inventer un prix, une date, un engagement, ou faire croire qu'une réponse était attendue pour une date que le fil ne donne pas.
- Écrire un nom ou un contenu de mail dans le dossier d'état : des numéros, jamais des noms.

## Ce qu'elle écrit

`boite-mail/<AAAA-MM-JJ>/05-relances.md` : une ligne par fil (`R01`…) avec le numéro du mail d'origine, la source (sans réponse, devis, promesse), le numéro de relance, la date prévue, l'état (brouillon prêt, en attente, terminé sans réponse, arrêté, renvoyé aux finances). Aucun nom, aucune adresse, aucun texte de mail.

*Méthode maison, aucune pièce recopiée ; la relance graduée est une idée courante, ici réglée par la personne dans `regles.md`.*
