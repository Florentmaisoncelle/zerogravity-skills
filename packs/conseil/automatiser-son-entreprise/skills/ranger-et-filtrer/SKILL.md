---
name: ranger-et-filtrer
description: >-
  Propose des libellés et des filtres pour ranger les expéditeurs automatiques qui reviennent (notifications,
  reçus, newsletters), avec la discipline qui évite de cacher un vrai mail : export avant, critère étroit,
  un témoin positif et un témoin négatif, relecture après. Ne crée jamais un filtre, un libellé ni une
  désinscription sans le oui de la personne. À utiliser pour « range ma boîte mail », « fais-moi des
  filtres », « je reçois trop de notifications », « désinscris-moi de ces newsletters », « crée des
  libellés ». Étape 6 de /automatiser-son-entreprise:tenir-sa-boite-mail.
metadata:
  scope: "le rangement par libellés et filtres de la boîte d'une TPE ou PME française, Gmail (testé)"
  owns: "le fichier 06-filtres.md d'un passage ; la discipline d'un filtre (export, critère étroit, témoins, relecture)"
  consumes: "libelles.md, regles.md, transmission.md et 02-tri.md de boite-mail/ ; le connecteur Gmail en lecture (list_labels, search_threads)"
---

# /automatiser-son-entreprise:ranger-et-filtrer : ranger ce qui est automatique, sans jamais cacher une personne

## Ce qu'elle fait

Elle repère les expéditeurs automatiques qui reviennent d'un passage à l'autre et prépare, pour chacun, une fiche de filtre que la personne valide. Un libellé range, il ne cache pas : seul l'envoi automatique d'un expéditeur précis peut sortir de la boîte de réception, et seulement si `libelles.md` le dit.

Règle commune du pack : brouillon seulement, la personne envoie ; aucun outil d'envoi du connecteur (`send_message`, `reply`, `forward`) ; aucune désinscription, suppression, archivage d'un mail d'une personne ni filtre créé sans son oui.

## Avant de commencer

- `libelles.md` existe ; `02-tri.md` donne les messages marqués bruit ou info du passage (ou de plusieurs passages).
- Gmail : testé. À notre connaissance le connecteur ne crée pas de filtre : la compétence écrit la fiche et la personne la crée dans les réglages de sa messagerie (Réglages, Filtres et adresses bloquées). Si le connecteur offre cette action, elle ne se déclenche qu'après le oui. Outlook et Microsoft 365 : non testé ; repli, un texte pas à pas pour les règles de la messagerie.
- Piège de recherche : par identifiant de libellé, une requête rend zéro sans erreur. Chercher par nom (`label:Notifications`) et recouper avec le compteur de `list_labels`.

## Étapes

1. **Repérer.** Les expéditeurs automatiques (notifications, reçus, newsletters, alertes) revenus plusieurs fois, d'après `02-tri.md`. Un humain n'est jamais candidat : ni un client, ni un fournisseur, ni un partenaire, ni quelqu'un listé dans `transmission.md`, ni un mail avec une échéance ou un rendez-vous.
2. **Exporter avant.** Demander à la personne d'exporter ses filtres actuels (réglages de la messagerie, bouton d'export) et de garder le fichier. Sans export, aucune fiche n'est marquée « prête ».
3. **Écrire un critère étroit.** Un expéditeur précis, jamais un domaine entier, jamais un mot d'objet seul, jamais « tout ce qui contient ». Une fiche porte l'adresse technique d'un expéditeur automatique (organisation, pas personne) ; si l'expéditeur est une personne, pas de fiche.
4. **Choisir l'action la plus douce** : ajouter un libellé de `libelles.md`. Sortir de la boîte de réception (archiver) uniquement si le libellé est marqué « hors de la boîte : oui ». Jamais supprimer, jamais marquer comme spam à la place de la personne.
5. **Un témoin positif, un témoin négatif.** Avant la fiche, une recherche qui montre un mail que le filtre doit attraper, et un mail voisin (même organisation, autre sujet) qu'il ne doit pas attraper. Compter les résultats. Un des deux manque : fiche refusée.
6. **Désinscription : une proposition.** Pour une newsletter dont la personne ne veut plus, indiquer où se trouve le lien de désinscription dans le message et laisser la personne le suivre elle-même. Ne jamais cliquer un lien de désinscription dans un mail douteux : le signaler à la personne.
7. **Demander le oui.** Présenter les fiches (`F01`…) en un seul échange. Le oui vaut pour les fiches nommées. Créer un libellé qui n'existe pas demande aussi un oui.
8. **Relecture après.** Une semaine plus tard, ou au passage suivant, recompter : le filtre a-t-il attrapé ce qu'il devait, rien d'autre ? Un écart se note dans la fiche et passe par `/automatiser-son-entreprise:apprendre-de-ses-corrections`.
9. **Écrire** `06-filtres.md` et la ligne du journal. Rien à proposer : `sans objet`.

## Fiche de filtre type

```text
F01  Critère      expéditeur automatique : <adresse technique d'une organisation>
     Libellé      L03 (Notifications), hors de la boîte : non
     Action       ajouter le libellé, rien d'autre
     Témoin +     un mail qui doit être attrapé : trouvé, compte n
     Témoin -     un mail voisin qui ne doit pas l'être : non attrapé
     Export       fait le JJ/MM
     État         proposé | validé | créé par la personne | relu le JJ/MM | refusé
```

## Ce qu'elle ne fait jamais

- Créer un filtre, un libellé ou une désinscription sans oui ; archiver, supprimer ou marquer comme indésirable un mail d'une personne.
- Décider d'un archivage sur le seul libellé : un libellé range, il ne cache pas.
- Proposer un filtre qui touche un domaine entier, un client, un fournisseur ou une adresse de transmission.
- Écrire un nom ou une adresse de personne dans le dossier d'état (seules les adresses techniques d'expéditeurs automatiques figurent dans les fiches).

## Ce qu'elle écrit

`boite-mail/<AAAA-MM-JJ>/06-filtres.md` : une fiche par filtre (`F01`…) avec le critère (adresse technique d'un expéditeur automatique), le libellé cible (`L03`), l'action, les deux témoins avec leurs comptes, l'état (proposé, validé, créé par la personne, relu, refusé) et la date de relecture.

*Méthode maison (discipline des filtres : export avant, critère étroit, témoins positif et négatif, relecture). Aucune pièce d'Anthropic recopiée ; piège de recherche tiré de `shared/gmail-inbox-traps.md` du plugin small-business d'Anthropic (Apache 2.0), lu et non recopié.*
