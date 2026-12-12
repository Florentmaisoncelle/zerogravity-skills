---
name: regler-sa-boite
description: >-
  Règle une boîte mail une seule fois, avant tout tri : branche la messagerie (ou travaille sur du texte
  collé), écrit en phrases les règles de tri, la liste « que faire de chaque libellé », la table « qui
  reçoit quoi », la voix de la personne (vouvoiement, formules, règles d'écriture) et les interdits, puis
  les fait valider d'un seul oui. À utiliser pour « règle ma boîte mail », « configure mon tri »,
  « apprends ma façon d'écrire », « premier réglage de ma messagerie », « qui reçoit quoi dans mes
  mails ». C'est l'étape 1 de /automatiser-son-entreprise:tenir-sa-boite-mail.
metadata:
  scope: "le réglage initial et rare de la boîte mail d'une TPE ou PME française"
  owns: "regles.md, libelles.md, transmission.md, voix.md, journal.md de boite-mail/ ; les gabarits vides de references/"
  consumes: "le connecteur Gmail (lecture, libellés) ou du texte collé ; shared/voice-profile.md (embarqué, Anthropic, Apache 2.0) comme modèle de forme"
---

# /automatiser-son-entreprise:regler-sa-boite : poser les règles une fois, pour que tout le reste se déroule seul

## Ce qu'elle fait

Elle fixe, avec la personne, ce que tous les passages suivants appliqueront : comment trier, que faire de chaque libellé, qui reçoit quoi, dans quelle voix écrire, ce qui ne se fait jamais. C'est la seule validation du pack : une fois le oui donné, le tri, les brouillons et les relances se déroulent sans redemander.

Règle commune du pack : brouillon seulement, la personne envoie elle-même ; aucun outil d'envoi du connecteur (`send_message`, `reply`, `forward`) n'est appelé ; aucune désinscription, suppression, archivage d'un mail d'une personne ni création de filtre sans son oui.

## Avant de commencer

- Le dossier `boite-mail/` existe à la racine du projet de l'entreprise, ou on le crée vide. Les gabarits sont dans `references/` (cinq fichiers vides à copier).
- **Messagerie** : Gmail par le connecteur (lecture, libellés, brouillons). Outlook et Microsoft 365 : non testé ; repli, la personne colle quinze à trente mails envoyés et quelques fils, la compétence écrit les mêmes fichiers.
- Vérifier que la boîte branchée est celle de la personne (son adresse), pas une boîte partagée ou voisine.
- Demander la matière de la voix : quinze à trente mails **envoyés** à des clients et des fournisseurs, sinon trois exemples dont elle est contente. Sans matière, la voix s'écrit « non apprise » : les brouillons seront sobres, sans personnalité inventée.

## Étapes

1. **Brancher ou coller.** Lister les libellés existants (`list_labels`). Piège : une recherche par identifiant de libellé renvoie zéro sans erreur. Chercher par nom (`label:Clients`) et recouper avec le compteur du libellé. Un zéro n'est pas une boîte vide.
2. **Écrire `regles.md`, en phrases.** Poser quatre à six questions courtes, pas un formulaire : qui compte toujours (clients, partenaires, comptable, banque), ce qui est urgent, ce qui est du bruit, ce qui ne s'archive jamais, la prospection reçue (passe-t-elle ou est-elle du bruit ? la règle est réglable, rien n'est supposé), la langue. Chaque règle tient en une phrase datée. Les corrections s'ajoutent en bas, avec la date.
3. **Écrire `libelles.md`.** Reprendre les libellés que la personne a déjà, n'en créer aucun de plus sans son oui. Numéroter par famille (`L01`, `L02`…), et pour chacun : que faire (garder, ranger, transmettre) et « hors de la boîte ? ». Un libellé range, il ne cache pas : une personne, un client, un rendez-vous, une échéance restent dans la boîte. Seul l'envoi automatique d'un expéditeur précis peut en sortir.
4. **Écrire `transmission.md`.** Une ligne par type de mail qui a quelque chose à faire : type, qui s'en occupe (un rôle ou un numéro `P01`, jamais un nom), comment. Transférer est un geste de la personne : la table dit seulement à qui, la compétence propose.
5. **Écrire `voix.md`.** À partir des mails envoyés, relever de quoi imiter : salutation et formule de fin exactes, vouvoiement ou tutoiement **par type de destinataire** (client, fournisseur, collègue), longueur moyenne des phrases, moment où arrive la demande, façon d'appeler son offre, les « jamais » (formules qu'elle n'écrit jamais), ses règles d'écriture. On garde des traits, jamais des phrases ni des chiffres de mails de tiers. Défaut sans autre indication : vouvoiement.
6. **Poser les interdits dans `regles.md`** : ce qui ne part jamais sans relecture (devis, prix, engagement, délai), les correspondants à ne jamais traiter par brouillon automatique, les mots qui déclenchent « à la personne » (litige, juriste, urgence médicale).
7. **Données personnelles et hébergement.** Écrire dans `regles.md` trois lignes : les mails restent dans la messagerie, le dossier n'en garde aucun contenu ; la durée de conservation et la base légale des mails gardés se décident avec la personne, pas avec la compétence ; où sont hébergées les données de la messagerie et de l'outil d'IA utilisé (une PME demande souvent « hébergé en UE ») : à demander à l'éditeur, la compétence ne le vérifie pas.
8. **Une seule validation.** Résumer les quatre fichiers en dix lignes, obtenir le oui, écrire `01 · fait` au journal. Un « non, plutôt comme ça » corrige le fichier et s'écrit `corrigée`.

## Exemples pour aller vite

Des phrases de règle, à reformuler avec la personne :

- « Les mails de ma comptable et de ma banque passent toujours en tête. »
- « Une demande de devis est urgente si elle précise une date. »
- « Les notifications d'outils sont du bruit, comptées sans être listées. »
- « Je ne veux jamais qu'un brouillon donne un prix. »

Quand la rouvrir : un nouveau type de mail revient souvent, la personne change de rôle ou de boîte, ou une règle contredit ce qu'elle fait vraiment. Une règle qui change s'écrit en bas de `regles.md`, datée, sans effacer l'ancienne.

## Ce qu'elle ne fait jamais

- Envoyer quoi que ce soit, créer un libellé ou un filtre sans oui, archiver ou supprimer un mail.
- Inventer une voix : sans matière, elle écrit « non apprise ».
- Recopier un contenu de mail de tiers dans `voix.md` ou `regles.md` (RGPD) : des traits, pas des phrases.
- Écrire un nom de personne dans un fichier d'état : des numéros, jamais des noms.
- Supposer qu'Outlook marche : non testé.

## Ce qu'elle écrit

Dans `boite-mail/` : `regles.md`, `libelles.md`, `transmission.md`, `voix.md`, `journal.md` (gabarits dans `references/`). Aucun fichier ne contient d'adresse de personne, de nom, de contenu de mail ni de donnée sensible.

*Voix : forme adaptée de `shared/voice-profile.md` (plugin small-business d'Anthropic, Apache 2.0, embarqué dans le pack avec sa mention).*
