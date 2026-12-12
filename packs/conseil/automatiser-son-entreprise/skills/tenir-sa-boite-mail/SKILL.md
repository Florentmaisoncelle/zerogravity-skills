---
name: tenir-sa-boite-mail
description: >-
  Tient la boîte mail d'une petite entreprise de bout en bout, en une commande : affiche où on en est
  (état calculé depuis le dossier `boite-mail/`), puis déroule les sept étapes dans l'ordre (régler sa
  boîte, trier, répondre vite aux demandes, rédiger dans sa voix, relancer, ranger et filtrer, apprendre
  de ses corrections), une compétence par étape. Elle ne fait que des brouillons : la personne envoie
  elle-même. À utiliser quand quelqu'un dit « trie ma boîte mail », « j'ai trop d'e-mails »,
  « prépare mes réponses », « qui dois-je relancer ? », « où en est ma boîte mail ? ». Pas pour les
  demandes d'un client à traiter une par une (/automatiser-son-entreprise:traiter-les-demandes-clients), pas pour les
  factures impayées (/automatiser-son-entreprise:tenir-ses-finances), pas pour un envoi en volume.
metadata:
  scope: "la boîte mail professionnelle d'une TPE ou PME française, Gmail (testé) ou texte collé ; Outlook et Microsoft 365 non testés"
  owns: "l'ordre des sept étapes, l'état dérivé du dossier boite-mail/, le journal des décisions, la règle « des numéros, jamais des noms » dans le dossier d'état"
  consumes: "les sept compétences du pack ; inbox-manager et speed-to-lead, compétences d'Anthropic (Apache 2.0) embarquées dans ce pack ; le plugin customer-support d'Anthropic (conseillé)"
---

# /automatiser-son-entreprise:tenir-sa-boite-mail : d'une boîte qui déborde à une boîte tenue, en une commande

## Ce qu'elle fait

Une boîte mail se perd de trois façons : on ne sait plus ce qui attend, on répond trop tard, on oublie de relancer. Ce workflow calcule où on en est, dit l'étape suivante, lance la compétence qui la tient, puis passe à la suivante sans redemander. Résultat : une liste courte de ce qui demande la personne, des brouillons prêts, des relances préparées, et un dossier `boite-mail/` qui dit à tout moment où on en est, sans un seul nom de personne dedans.

**Règle commune du pack.** Brouillon seulement : la personne envoie elle-même. Aucun outil d'envoi du connecteur n'est jamais appelé (`send_message`, `reply`, `forward`). Aucune désinscription, suppression, archivage d'un mail d'une personne ni création de filtre sans son oui. Un mail « stop », « désinscrivez-moi », « ne me contactez plus » ne reçoit jamais de brouillon commercial : il sort en tête.

## Avant de commencer

**Tout est dans le pack** : le tri et la réponse rapide s'appuient sur `/automatiser-son-entreprise:inbox-manager` et `/automatiser-son-entreprise:speed-to-lead`, deux compétences d'Anthropic (Apache 2.0) embarquées telles quelles, avec leur mention d'origine (`shared/NOTICE.md`). Rien d'autre à installer.

Conseillé pour les cas délicats (retard à annoncer, refus, client mécontent) : `claude plugin install customer-support --marketplace anthropics/knowledge-work-plugins`.

- **Messagerie** : Gmail par le connecteur, testé. Outlook et Microsoft 365 : non testé. Repli : la personne colle ou transfère le texte des mails, le pack travaille dessus et rend des brouillons à copier.
- **Le dossier** : `boite-mail/` à la racine du projet de l'entreprise, un sous-dossier par passage (`boite-mail/AAAA-MM-JJ/`). Si le dossier courant appartient à un autre produit, le dire en une ligne et demander où vit l'entreprise : rien ne s'écrit avant.
- **Aucune donnée personnelle dans le dossier** : les mails et les fils s'y écrivent par numéro (`M01`, `F01`, `R01`), jamais par nom. Les mails eux-mêmes restent dans la messagerie.

<!-- prerequis:debut -->
## Prérequis

Tout ce dont ce workflow a besoin est dans le pack. Un compagnon conseillé s'installe à part ; il n'est pas indispensable : si l'une manque, le workflow le dit et fait l'étape à la main. Faire l'étape à la main veut dire suivre sa règle de choix, écrire ce qu'elle doit rendre (dans le fichier de l'étape, ou dans la réponse quand le workflow n'a pas de dossier) et dire ce qui reste à la charge de la personne.

```text
/plugin marketplace add anthropics/knowledge-work-plugins
/plugin install customer-support@knowledge-work-plugins
```

Les workflows cités ici, traiter-les-demandes-clients et tenir-ses-finances, sont dans le plugin automatiser-son-entreprise.
<!-- prerequis:fin -->

## Étapes

### 0. L'état (lecture seule)

Calculé depuis `boite-mail/` :

```text
Messagerie       Gmail | texte collé | Outlook (non testé)
Réglage          regles ✓  libelles ✓  transmission ✓  voix ✓  (validé le <date>)
Passage          <AAAA-MM-JJ>
Étapes           01 ✓  02 ✓  03 ○  04 ○  05 s.o.  06 ○  07 ○
En tête          2 oppositions à traiter · 1 droit des personnes avec échéance
Dernière décision  <date> · <étape> · <décision>
Étape suivante   03 Répondre vite aux demandes → /automatiser-son-entreprise:repondre-vite-aux-demandes
```

- `✓` : le fichier de l'étape existe **et** `boite-mail/journal.md` porte sa ligne `fait`. `○` : à faire. `s.o.` : sans objet (aucune demande entrante, aucune relance due).
- L'étape 1 se fait une fois pour toutes. Les étapes 2 à 7 se refont à chaque passage, dans `boite-mail/<AAAA-MM-JJ>/`.
- Journal, une ligne par décision : `AAAA-MM-JJ · NN · fait | en attente | sans objet | sautée | corrigée · <une phrase>`.
- `en attente` : l'étape est préparée, mais elle dépend d'un geste de la personne (envoyer les brouillons, valider un filtre). La ligne du journal dit ce qu'on attend. L'état l'affiche `att.` : préparé n'est pas fait, l'étape n'est pas `✓` tant que le geste n'est pas constaté.
- Étape suivante : la première qui n'est ni `✓` ni `s.o.`, dans l'ordre.
- **Une question n'est pas un ordre.** « Où en est ma boîte mail ? » : l'état et la prochaine action, puis on s'arrête. La commande, « continue » ou « déroule » : on enchaîne.

### 1. Lancer l'étape suivante

| # | Étape | Compétence | Ce qu'elle laisse |
|---|---|---|---|
| 1 | Régler sa boîte | `/automatiser-son-entreprise:regler-sa-boite` | `regles.md`, `libelles.md`, `transmission.md`, `voix.md`, `journal.md` |
| 2 | Trier et dire ce qui attend | `/automatiser-son-entreprise:trier-sa-boite` (appelle `/automatiser-son-entreprise:inbox-manager`) | `02-tri.md` |
| 3 | Répondre vite aux demandes entrantes | `/automatiser-son-entreprise:repondre-vite-aux-demandes` (appelle `/automatiser-son-entreprise:speed-to-lead`) | `03-demandes.md` |
| 4 | Écrire dans sa voix | `/automatiser-son-entreprise:rediger-dans-sa-voix` | `04-brouillons.md` |
| 5 | Relancer sans harceler | `/automatiser-son-entreprise:relancer-sans-harceler` | `05-relances.md` |
| 6 | Ranger et filtrer | `/automatiser-son-entreprise:ranger-et-filtrer` | `06-filtres.md` |
| 7 | Apprendre de ses corrections | `/automatiser-son-entreprise:apprendre-de-ses-corrections` | `07-corrections.md` |

Pour chaque étape : invoquer sa compétence, vérifier que son fichier existe, inscrire `fait` au journal, passer à la suivante. Si une compétence manque (plugin non installé), le dire en une ligne avec la commande qui la comble, et continuer à la main sur ce qui peut l'être.

**Ordre de passage, ce qui passe avant tout.** Quel que soit l'état : un mail d'opposition (« stop ») ou une demande de droits sur des données personnelles remonte en tête dès l'étape 2. La demande de droits appelle une réponse dans un délai : un mois (article 12.3 du RGPD), à compter de la réception. La personne décide du fond de la réponse.

**Où renvoyer ailleurs.**

- Factures que des clients ne paient pas : le workflow `tenir-ses-finances` (`/automatiser-son-entreprise:tenir-ses-finances`). Les relances de ce pack ne touchent pas aux impayés.
- Cas délicats (retard, refus, escalade) et demandes de clients à traiter une par une : le workflow `traiter-les-demandes-clients` (`/automatiser-son-entreprise:traiter-les-demandes-clients`). Le pack y renvoie, il ne les réécrit pas.

### 2. Clore un passage

À la fin : l'état (fait, reste, prochaine action) au journal, puis l'étape 7 si la personne a corrigé quelque chose. Une seule validation est demandée dans tout le pack, au réglage (étape 1) : ensuite tout se déroule. Restent à la personne : envoyer chaque message, valider un filtre, une désinscription, un archivage.

## Le workflow, étape par étape

La table ci-dessous vient de `references/workflow.json`.

<!-- etapes:debut -->
| # | Étape | Compétences | Règle de choix |
|---|---|---|---|
| 1 | Régler sa boîte | Régler sa boîte une fois : `automatiser-son-entreprise:regler-sa-boite` | C'est l'unique validation du workflow : elle tombe ici, au premier passage. Sans boîte connectée, on travaille sur des mails collés. Le dossier d'état ne porte aucun nom ni aucune adresse : des numéros (M01, M02, etc.). |
| 2 | Trier et dire ce qui attend | Trier la boîte mail : `automatiser-son-entreprise:trier-sa-boite` | Un passage sur les nouveaux mails seulement, jamais tout l'historique. Un libellé range, il ne cache pas : un mail d'une personne, d'un client, un rendez-vous ou une échéance reste dans la boîte. Un doute reste visible. Les mails de clients partent vers /automatiser-son-entreprise:traiter-les-demandes-clients. |
| 3 | Répondre vite aux demandes entrantes | Répondre vite à une demande entrante : `automatiser-son-entreprise:repondre-vite-aux-demandes` | La vitesse est dans le brouillon, pas dans l'envoi : la personne envoie. Aucun délai n'est promis tant qu'il n'a pas été mesuré chez le client. |
| 4 | Écrire dans sa voix | Écrire un brouillon dans sa voix : `automatiser-son-entreprise:rediger-dans-sa-voix` | Brouillon seulement, jamais un outil d'envoi du connecteur. Les cas délicats (retard, refus, escalade) passent par /automatiser-son-entreprise:traiter-les-demandes-clients. |
| 5 | Relancer sans harceler | Relancer un fil resté sans réponse : `automatiser-son-entreprise:relancer-sans-harceler` | Les factures impayées ne sont pas ici : /automatiser-son-entreprise:tenir-ses-finances porte la relance et ses mentions légales. |
| 6 | Ranger et filtrer | Proposer des filtres et des libellés : `automatiser-son-entreprise:ranger-et-filtrer` | Export des filtres avant tout changement, un critère étroit, relecture après. Jamais un archivage décidé sur le seul libellé. |
| 7 | Apprendre de ses corrections | Transformer une correction en règle : `automatiser-son-entreprise:apprendre-de-ses-corrections` | Une correction s'écrit le jour même dans les règles du réglage (étape 1) : la personne ne corrige jamais deux fois la même chose. |
<!-- etapes:fin -->

## Ce qu'elle ne fait jamais

- Envoyer un message, répondre ou transférer par le connecteur.
- Désinscrire, supprimer, archiver un mail d'une personne ou créer un filtre sans le oui de la personne.
- Écrire un nom, une adresse de personne, un contenu de mail ou un identifiant sensible dans le dossier d'état. Seule exception : la liste d'exclusion, voir `/automatiser-son-entreprise:trier-sa-boite`.
- Promettre un délai de réponse : aucun n'a été mesuré chez un client.
- Passer une étape parce que « ça a l'air bon » : une étape sautée s'écrit `sautée` au journal, avec sa raison.

## Ce qu'elle écrit

`boite-mail/journal.md` (une ligne par décision) et l'état affiché. Chaque étape écrit son propre fichier, listé dans le tableau ci-dessus. Aucune compétence ne réécrit le fichier d'une autre : `regles.md` et `voix.md` ne changent que par l'étape 1 et l'étape 7, avec le oui de la personne.

*Origine : inbox-manager, speed-to-lead et le dossier `shared/` viennent du plugin small-business d'Anthropic (Apache 2.0), copiés sans modification avec leur mention (`shared/NOTICE.md`) ; customer-support reste un compagnon installé à part.*
