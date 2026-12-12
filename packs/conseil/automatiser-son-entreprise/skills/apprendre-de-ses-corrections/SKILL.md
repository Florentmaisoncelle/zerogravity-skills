---
name: apprendre-de-ses-corrections
description: >-
  Transforme chaque correction de la personne (un brouillon retouché, un classement changé, un filtre
  refusé) en règle d'une phrase, datée, rangée au bon endroit (voix, tri, filtres), tient le journal d'une
  ligne par passage et fait la revue de la semaine : ce qui a été corrigé, ce qui a manqué. À utiliser
  pour « tu t'es trompé, retiens-le », « ne refais plus cette erreur », « apprends de mes corrections »,
  « fais la revue de la semaine de ma boîte mail », « pourquoi j'ai modifié ce brouillon ». Étape 7 de
  /automatiser-son-entreprise:tenir-sa-boite-mail.
metadata:
  scope: "l'amélioration continue des règles, de la voix et des filtres d'une boîte mail de TPE ou PME française"
  owns: "le fichier 07-corrections.md d'un passage ; la section « Corrections » de regles.md et de voix.md ; le journal"
  consumes: "les brouillons et classements de 02-tri.md, 04-brouillons.md, 06-filtres.md ; les Envoyés de la messagerie en lecture seule"
---

# /automatiser-son-entreprise:apprendre-de-ses-corrections : une correction ne se fait qu'une fois

## Ce qu'elle fait

Quand la personne change un brouillon, reclasse un mail ou refuse un filtre, la correction devient une règle écrite, datée, relue au passage suivant. Une erreur corrigée ne revient pas. Elle fait aussi la revue de la semaine : ce qui a été corrigé, ce qui a manqué.

Règle commune du pack : brouillon seulement, la personne envoie ; aucun outil d'envoi du connecteur (`send_message`, `reply`, `forward`) ; aucune désinscription, suppression, archivage d'un mail d'une personne ni filtre créé sans son oui.

## Avant de commencer

- Les réglages existent : `regles.md` et `voix.md` portent chacun une section « Corrections » en ajout seul.
- Lecture seule sur la messagerie : comparer un brouillon créé (`04-brouillons.md`) avec ce qui a été envoyé, par un accès en lecture aux fils (Gmail, testé). Outlook et Microsoft 365 : non testé ; repli, la personne colle la version envoyée à côté du brouillon.
- Une correction que la personne **dit** (« ne mets plus ça », « ici je tutoie ») s'écrit tout de suite. Une correction **déduite** d'une comparaison se propose en une phrase et ne devient règle qu'avec son oui. Le silence n'est jamais une correction.

## Étapes

1. **Relever les écarts du passage.** Trois sortes : un brouillon retouché avant envoi (voix, longueur, formule, fond), un mail reclassé par la personne (autre seau, autre libellé, remis dans la boîte), un filtre refusé ou défait. Utiliser les numéros (`B03`, `M07`, `F02`), pas les noms.
2. **Classer chaque écart.**
   - **Voix** (salutation, formule de fin, vouvoiement ou tutoiement pour tel type de destinataire, longueur, mot interdit) : section « Corrections » de `voix.md`.
   - **Tri** (ce qui est urgent, bruit, jamais archivé, prospection reçue) : section « Corrections » de `regles.md`.
   - **Filtre** (critère trop large, libellé mal choisi) : fiche concernée de `06-filtres.md`, puis `libelles.md` si le libellé change.
   - **Fond d'un message** (un fait, un prix, une décision d'un jour) : ce n'est pas une règle. On l'écrit « ponctuel » et on n'en tire rien.
3. **Écrire la règle en une phrase, datée.** `AAAA-MM-JJ · <phrase> · remplace : <ancienne règle ou date>`. Une règle qui en contredit une autre la barre et la date, elle ne la supprime pas.
4. **Aucun contenu de tiers.** Une règle de voix garde la forme (« finir par la formule X »), jamais une phrase d'un correspondant, ni un nom, ni un chiffre de ses mails. C'est une règle de confidentialité et de RGPD.
5. **Demander le oui pour les règles déduites**, en un seul échange court : « j'ai remarqué que tu retires toujours telle formule, j'écris la règle ? ». Un non s'écrit aussi (`écartée`), pour ne pas reproposer.
6. **Le journal.** Une ligne par passage dans `boite-mail/journal.md` : nombre de brouillons créés, de brouillons corrigés, de classements corrigés, de mails manqués. Des comptes, pas des noms.
7. **La revue de la semaine** (un passage sur sept, ou à la demande). Cinq lignes : ce qui a été corrigé le plus souvent, ce qui a manqué (un mail important que le tri n'a pas remonté : demander à la personne s'il y en a eu), une règle à relire, une règle devenue inutile, la suite. Poser la question « qu'est-ce qui t'a échappé cette semaine ? » ; la réponse s'écrit.
8. **Écrire** `07-corrections.md` et la ligne du journal. Aucune correction : `sans objet`.

## Exemples de règles bien écrites

- `AAAA-MM-JJ · pour les fournisseurs, signer avec le prénom seul · remplace : signature complète`
- `AAAA-MM-JJ · une demande de devis sans date n'est pas urgente · remplace : toute demande de devis est urgente`
- `AAAA-MM-JJ · ne plus ranger hors de la boîte l'expéditeur du filtre F02 · remplace : F02`

Chaque règle tient en une ligne, dit ce qu'elle remplace, et ne contient aucun nom ni contenu de mail.

## Ce qu'elle ne fait jamais

- Transformer une correction ponctuelle en règle générale sans le dire.
- Modifier `regles.md` ou `voix.md` autrement qu'en ajoutant une ligne datée à « Corrections ».
- Inférer une règle d'un silence ou d'une absence de réponse.
- Recopier un contenu de mail de tiers, un nom ou une adresse dans une règle.
- Envoyer, archiver, supprimer, créer un filtre ou désinscrire quoi que ce soit.

## Ce qu'elle écrit

`boite-mail/<AAAA-MM-JJ>/07-corrections.md` : une ligne par écart (numéro, nature, règle proposée, oui ou non), le comptage du passage, et la revue quand elle a lieu. Et, avec le oui de la personne, une ligne datée en bas de `regles.md` ou de `voix.md`, plus une ligne au journal.

*Adapté de `automatiser-son-entreprise:inbox-manager` (étape « enregistrer les corrections »), Anthropic, Apache 2.0, appelé et non recopié ; idée des règles en phrases corrigées tirée d'`executive-ai-assistant` (MIT).*
