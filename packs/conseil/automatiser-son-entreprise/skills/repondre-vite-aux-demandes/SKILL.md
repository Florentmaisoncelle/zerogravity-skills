---
name: repondre-vite-aux-demandes
description: >-
  Prépare, pour chaque demande entrante (formulaire de contact, mail de prise de contact, notification
  d'une plateforme), un brouillon de réponse déjà qualifié, avec de vrais créneaux lus dans l'agenda, et
  prévient la personne par son propre canal quand la demande est chaude. Ne promet aucun délai et
  n'envoie jamais : la vitesse est dans le brouillon prêt. À utiliser pour « aucune demande ne doit
  rester sans réponse », « j'ai raté un formulaire », « réponds à cette demande de devis », « ça
  refroidit parce que je réponds trop tard ». Étape 3 de /automatiser-son-entreprise:tenir-sa-boite-mail ; appelle
  /automatiser-son-entreprise:speed-to-lead.
metadata:
  scope: "les demandes entrantes d'une TPE ou PME française (formulaire, mail, plateforme), traitées en brouillon"
  owns: "le fichier 03-demandes.md d'un passage ; le choix du canal d'alerte « demande chaude » ; la règle « des numéros, jamais des noms »"
  consumes: "regles.md et voix.md de boite-mail/ ; /automatiser-son-entreprise:speed-to-lead ; les connecteurs Gmail et agenda ; /automatiser-son-entreprise:brancher-un-declencheur pour le déclenchement"
---

# /automatiser-son-entreprise:repondre-vite-aux-demandes : chaque demande a son brouillon avant que la personne s'en occupe

## Ce qu'elle fait

Une demande entrante qui attend refroidit. Cette compétence prend chaque demande, la range dans un de quatre seaux (chaude, qualifiée, floue, hors sujet), prépare un brouillon avec de vrais créneaux, et dit à la personne ce qui est chaud. La qualification et le brouillon sont faits par `/automatiser-son-entreprise:speed-to-lead`, qui refuse déjà l'envoi automatique ; cette compétence dit ce que notre surcouche change.

Règle commune du pack : brouillon seulement, la personne envoie ; aucun outil d'envoi du connecteur (`send_message`, `reply`, `forward`) ; aucune désinscription, suppression, archivage d'un mail d'une personne ni filtre créé sans son oui.

## Avant de commencer

- Réglages faits (`/automatiser-son-entreprise:regler-sa-boite`) ; `voix.md` lu.
- `speed-to-lead` est dans le pack (compétence d'Anthropic, Apache 2.0) : rien à installer.
- **Passages de main d'inbox-manager et speed-to-lead** : ces compétences d'Anthropic renvoient parfois vers des voisines restées hors du pack (`ap-processor`, `invoice-chase`, `crm-autopilot`, `outreach-composer`…). Une facture fournisseur ou une relance d'impayé va au workflow tenir-ses-finances, un suivi de prospect au pack de prospection ; si ce pack n'est pas installé, la ligne reste dans « ce qui attend » avec le geste à faire à la main. Le bloc `## Business context` qu'elles cherchent est remplacé par `regles.md` et `voix.md`.
- **Où arrivent les demandes** : une boîte (Gmail testé ; Outlook non testé, repli sur du texte collé), un formulaire qui notifie par mail, une plateforme qui notifie par mail. Le pack ne lit pas les plateformes elles-mêmes.
- **Critères de qualification** : s'ils manquent, les proposer à partir des affaires déjà gagnées et les faire confirmer en un seul échange, pas un questionnaire.
- **Déclenchement.** Sans déclencheur, c'est un passage à la demande ou planifié. Pour réveiller le brouillon dès qu'une demande arrive (filtre de transfert vers un automate Make ou n8n, ou prise de rendez-vous), voir `/automatiser-son-entreprise:brancher-un-declencheur`. On n'affiche aucun délai de réponse tant qu'il n'a pas été mesuré chez la personne.

## Étapes

1. **Trouver les demandes.** Dans le périmètre de `/automatiser-son-entreprise:trier-sa-boite` (ses lignes marquées « répondre » ou « demande ») ou, à défaut, une recherche sur les mails de contact. Une demande déjà traitée par un humain n'est jamais reprise.
2. **Opposition d'abord.** Un message qui dit « stop », « ne me contactez plus », « désinscrivez-moi » n'est pas une demande : aucun brouillon commercial, il remonte en tête et s'ajoute à la liste d'exclusion (voir `/automatiser-son-entreprise:trier-sa-boite`). Une demande qui réclame de l'argent, un mot de passe, un code ou un accès : pas de brouillon, elle va à la personne avec la phrase citée.
3. **Appeler `/automatiser-son-entreprise:speed-to-lead`** sur chaque demande restante, avec les contraintes suivantes : brouillon et rien d'autre ; créneaux lus dans l'agenda de la personne, jamais inventés (agenda non connecté : demander à la personne ses disponibilités) ; réponse courte, vouvoiement sauf indication contraire de `voix.md`, ton de `voix.md` ; la demande hors sujet reçoit aussi un brouillon honnête, qui renvoie vers un autre professionnel si la personne en connaît un.
4. **Aucun engagement inventé.** Le brouillon ne contient ni prix, ni date de livraison, ni promesse absents du fil ou des règles. Un prix demandé : on propose une phrase qui annonce un devis, sans chiffre.
5. **Alerte « chaude » par le canal de la personne.** La pièce d'origine prévient par une messagerie d'équipe américaine ; ici on utilise ce que `regles.md` indique (mail à soi, SMS, autre outil de la personne). Si rien n'est indiqué, la demande chaude est simplement la première ligne du fichier et on le dit. Jamais les coordonnées du demandeur dans un canal partagé plus large que les personnes qui en ont besoin.
6. **Journal du CRM.** Si la personne a un CRM et a accepté au réglage qu'on y propose les fiches, préparer la ligne par demande ; l'écriture dans le CRM reste un geste validé. Sinon, rien n'y est écrit.
7. **Écrire** `03-demandes.md` et la ligne du journal.

## Les quatre seaux, en clair

- **Chaude** : la demande correspond à l'offre et porte une urgence (une date, un budget, « dès que possible »). Elle ouvre le fichier et prévient la personne.
- **Qualifiée** : elle correspond à l'offre, sans urgence. Brouillon avec deux ou trois créneaux réels.
- **Floue** : il manque une information. Brouillon avec la seule question qui permet de trancher.
- **Hors sujet** : mauvaise prestation, mauvaise zone, mauvaise taille. Brouillon honnête, qui renvoie ailleurs si la personne connaît une adresse.

Les critères de chaque seau viennent de la personne ; ils s'écrivent dans `regles.md` à la première demande.

## Ce qu'elle ne fait jamais

- Envoyer, programmer un envoi, ou répondre à la place de la personne.
- Écrire « ceci est une réponse automatique » ou prétendre qu'un humain a lu, quand ce n'est pas vrai ; le brouillon est rédigé comme la personne l'écrirait, et c'est elle qui l'envoie.
- Promettre un délai ou citer un chiffre de rapidité : non mesuré.
- Inventer un créneau, un prix ou un engagement.
- Répondre commercialement à un mail d'opposition.
- Écrire un nom de personne ou le contenu de la demande dans le dossier d'état.

## Ce qu'elle écrit

`boite-mail/<AAAA-MM-JJ>/03-demandes.md` : une ligne par demande (`D01`…), son seau (chaude, qualifiée, floue, hors sujet), l'état du brouillon (prêt, à compléter, refusé avec la raison), les créneaux proposés (jour et heure seulement) et la suite. Aucun nom, aucune adresse, aucun contenu de message. Les brouillons eux-mêmes restent dans la messagerie.

*Adapté de `automatiser-son-entreprise:speed-to-lead` (et de `reference/approval.md`), Anthropic, Apache 2.0, appelé et non recopié.*
