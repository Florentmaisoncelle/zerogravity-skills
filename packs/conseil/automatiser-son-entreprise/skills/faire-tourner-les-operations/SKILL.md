---
name: faire-tourner-les-operations
description: >-
  Quand on veut que les opérations d'une petite entreprise tournent avec une IA qui rédige et vérifie pendant qu'une personne valide (la boîte mail partagée triée, le rapport du lundi, les commandes saisies sans erreur, les devis chiffrés d'après l'historique) → affiche l'état de la mise en service calculé depuis le dossier `ops-brain/etat/`, puis déroule six étapes dans l'ordre : poser un cerveau commun, ouvrir et fermer la journée, l'accueil de la boîte partagée, le rapport du lundi, la saisie des commandes, les devis. Mise en service progressive en trois semaines, pas tout d'un coup ; rien ne part vers un client sans validation. Se lance par `/automatiser-son-entreprise:faire-tourner-les-operations`. Déclencheurs : « les opérations », « la boîte mail partagée », « qui possède quoi », « rapport du lundi », « saisie des commandes », « devis depuis nos anciens devis », « chef des opérations », « cerveau commun », « où en est ma mise en service ». Pas pour contrôler les factures fournisseurs ni relancer les impayés : `/automatiser-son-entreprise:tenir-ses-finances`. Pas pour répondre au support client : `/automatiser-son-entreprise:traiter-les-demandes-clients`.
---

# Faire tourner les opérations : un cerveau commun, puis trois semaines de mise en service

## Ce que ce workflow résout

Dans une petite entreprise, les mêmes jobs mangent l'équipe des opérations : quelqu'un lit la boîte partagée et décide qui s'occupe de quoi, quelqu'un saisit les commandes à partir de PDF, quelqu'un fait le devis d'après un tableur de l'an dernier, quelqu'un prépare les chiffres du lundi. Une IA sait rédiger le premier jet de chacun, mais si chaque conversation repart de zéro, elle ne connaît ni la grille de prix, ni les meilleurs clients, ni qui possède quoi. Ici : un dossier commun que chaque étape lit d'abord, une mise en service progressive, et des limites dites franchement.

**Résultat attendu** : un dossier `ops-brain/` à jour, une journée qui s'ouvre sur une page de validations et se ferme sur un handoff, une boîte partagée où chaque e-mail a un responsable dans l'heure, un rapport du lundi daté, des commandes qu'une personne saisit sans deviner, des devis chiffrés d'après l'historique. Un dossier d'état `ops-brain/etat/` qui dit à tout moment où on en est.

**Pays.** Les repères de droit de ce workflow valent pour la France. Dans un autre pays, ils sont à vérifier avec un spécialiste local.

## Stratégie

1. **L'état d'abord**, toujours calculé depuis le journal et les fichiers de `ops-brain/etat/`, jamais recopié.
2. **Le cerveau d'abord.** Cinq fichiers que chaque étape lit avant de faire quoi que ce soit : `company.md`, `people.md`, `customers.md`, `prices.md`, `rules.md`. Dix lignes au plus par rubrique. Si un fichier nécessaire manque ou paraît périmé, on dit lequel et on s'arrête : on ne comble pas un blanc par du plausible.
3. **Une mise en service progressive, en trois semaines** : la semaine 1 ne fait que lire et signaler (le chef des opérations, l'accueil, le rapport du lundi), pour savoir si les fichiers du cerveau sont justes avant que quoi que ce soit en dépende ; la semaine 2 prépare des lignes que la personne saisit (les commandes) ; la semaine 3 écrit à des clients (les devis). Chaque étape ne s'ouvre que lorsque la semaine d'avant est `fait` ou `sautée` au journal, et elle entre le jour même dans la liste « en service » de `rules.md`. La première semaine d'un agent n'est que corrections : trois agents de plus la même semaine, et c'est là qu'on abandonne.
4. **Une seule validation, à l'étape 1** : les règles, par la personne qui s'occupe de l'informatique, avant de brancher la boîte mail. Elle s'écrit en tête de `01-cerveau.md` (« Validé le AAAA-MM-JJ par <fonction> ») et au journal : sans elle, l'étape 1 reste `en attente` et rien n'est branché. Ensuite tout se déroule. Restent à la personne ses gestes : approuver chaque brouillon, envoyer chaque message, saisir chaque commande, envoyer chaque devis, corriger les aiguillages de la première semaine.
5. **Rien ne part vers un client ou un fournisseur sans validation d'une personne** (règle 4 de `rules.md`, sans exception). Les agents rédigent, vérifient, trient et signalent ; ils n'envoient, ne saisissent, ne paient et ne changent rien dans un logiciel.
6. **Aucune donnée personnelle dans le dossier d'état.** Les fichiers d'état et le journal ne portent ni nom de personne, ni nom de client : les clients du top 20 s'y écrivent par leur code (`CL01` à `CL20`, défini dans `customers.md`), les autres ne s'y nomment pas, les personnes de l'équipe s'y écrivent par leur fonction. Le cerveau lui-même contient des noms d'entreprises clientes et de collègues, parce que c'est son rôle ; on n'y met ni e-mail ni téléphone d'une personne, ni numéro de compte, et un client qui porte le nom d'une personne n'y figure que par son code. Le contenu des e-mails, des commandes et des devis ne s'écrit jamais dans le dossier d'état : seulement des compteurs.
7. **Le droit, en France, en un repère** (à faire valider par l'informatique et un juriste avant de brancher la boîte) : le RGPD s'applique aux traitements effectués dans le cadre des activités d'un établissement situé dans l'Union européenne (CNIL, https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre1#Article3, ouvert le 08/11/2026). Les e-mails de clients contiennent des données personnelles : l'information des personnes, le contrat avec le fournisseur de l'outil d'IA et la durée de conservation des e-mails et des fichiers sont à vérifier.
8. **Chaque passage se clôt au journal** : ce qui est fait, ce qui reste, la prochaine action.
9. **Sans accès au web**, le workflow ne peut pas relire la page citée : il le dit, laisse le repère marqué « à vérifier » et n'en complète aucun de mémoire.
10. **Une compétence, une seule maison** : le contrôle des factures fournisseurs et les relances d'impayés vivent dans `/automatiser-son-entreprise:tenir-ses-finances`. Ici, on y renvoie, on ne les recopie pas : la semaine 2 y ajoute l'étape 3 de ce workflow frère, la semaine 3 son étape 4.

<!-- prerequis:debut -->
## Prérequis

Ce workflow s'appuie sur des compétences publiques, installées à part. Aucune n'est indispensable : si l'une manque, le workflow le dit et fait l'étape à la main. Faire l'étape à la main veut dire suivre sa règle de choix, écrire ce qu'elle doit rendre (dans le fichier de l'étape, ou dans la réponse quand le workflow n'a pas de dossier) et dire ce qui reste à la charge de la personne.

```text
/plugin marketplace add anthropics/knowledge-work-plugins
/plugin install operations@knowledge-work-plugins
/plugin install small-business@knowledge-work-plugins
```

Recruter, tenir ses finances, traiter les demandes clients et faire tourner les opérations sont dans ce même plugin, rien à installer. Les autres workflows cités ici sont dans le même dépôt (le dépôt s'ajoute une fois : `/plugin marketplace add Florentmaisoncelle/zerogravity-skills`) :

```text
/plugin install accueillir-un-nouveau-client@zerogravity
/plugin install conclure-une-vente@zerogravity
```
<!-- prerequis:fin -->

## Étapes

### 0. Le dossier, puis l'état (lecture seule)

**Le dossier.** Le cerveau vit dans `ops-brain/`, à la racine d'un dossier partagé de l'entreprise (Google Drive ou OneDrive, synchronisé avec l'ordinateur de travail). L'état du workflow vit dans son sous-dossier `ops-brain/etat/`.

```text
ops-brain/
  company.md  people.md  customers.md  prices.md  rules.md     écrits avec la personne (étape 1)
  open-items.md  handoff.md                                    écrits par le seul chef des opérations (étape 2)
  exports/      les trois exports du vendredi, datés dans leur nom (étape 4)
  quotes/       les devis passés, marqués gagné ou perdu (étape 6)
  reports/      chaque rapport du lundi, gardé (étape 4)
  etat/         journal.md, 01-cerveau.md à 06-devis.md
```

Dossier absent ou vide : il n'y a encore rien de fait, l'état est « étape 1 » et le dossier se crée au premier passage. Si le dossier courant n'est pas celui de l'entreprise, le dire en une ligne et demander où vit le dossier partagé : rien ne s'écrit avant. Il y a un seul cerveau et une seule mise en service par entreprise : pas de sous-dossier par mois ni par poste.

**Le chef des opérations.** C'est le seul rôle qui écrit `open-items.md` et `handoff.md`. Ici, c'est la session qui lance ce workflow. Il ne fait pas le travail des autres étapes : il décide ce qui tourne, tient la liste des brouillons à valider, et garde le cerveau à jour.

**L'état**, calculé depuis le journal et les fichiers de `ops-brain/etat/` (exemple inventé) :

```text
Cerveau            5 fichiers sur 5 · règles validées le 2026-11-03 par l'informatique
En service         chef des opérations, accueil
Étapes             01 ✓  02 ✓  03 att.  04 -  05 -  06 -
Accueil            4 jours · 38 e-mails vus · 6 en retard · 3 « pas sûr » · 31 corrections
Dernière décision  2026-11-07 · 03 · en attente · il reste un jour de corrections
Étape suivante     03 L'accueil de la boîte partagée (en attente : un jour de corrections à noter)
```

- Les compteurs viennent des tableaux écrits en tête des fichiers. `01-cerveau.md` : une ligne par fichier du cerveau (fichier, présent, au plus dix lignes par rubrique, relu le). `03-accueil.md` : une ligne par jour (date, e-mails vus, en retard, bientôt en retard, « pas sûr », corrections de la personne). `04-rapport.md` : une ligne par rapport (date du lundi, date de chacun des trois exports, rubriques laissées de côté). `05-commandes.md` et `06-devis.md` : une ligne par jour (date, commandes ou demandes lues, lignes ou brouillons, lignes signalées ou questions posées, vérifiés ligne à ligne). Le journal ne contredit pas ces tableaux. La liste « en service » se lit dans `rules.md`.
- Le journal `ops-brain/etat/journal.md` a une ligne par décision : `AAAA-MM-JJ · NN · fait | en attente | sans objet | sautée | corrigée · <une phrase>`.
- Pour chaque étape, la dernière ligne du journal qui la nomme fait foi. `✓` : cette ligne dit `fait` ou `corrigée` et le fichier de l'étape existe. `s.o.` : elle dit `sans objet` ou `sautée` (l'étape n'est plus proposée). `-` : aucune ligne, ou le fichier manque.
- `corrigée` : l'étape est refaite après une correction ; elle reste `✓` et la ligne dit ce qui a changé. `sautée` : la personne a choisi de passer ; la ligne dit pourquoi, et la semaine suivante peut alors s'ouvrir.
- `en attente` : l'étape est préparée, mais elle dépend d'un geste ou d'une réponse qui arrive hors de la conversation. La ligne du journal dit ce qu'on attend et de qui. L'état l'affiche `att.` avec ce texte : l'étape n'est pas `✓`, parce que préparé n'est pas fait. Le workflow s'arrête là et le dit ; il n'invente jamais la suite (ni validation, ni chiffre, ni e-mail de client, ni correction qu'on ne lui a pas donnés). Quand la personne apporte ce qui est arrivé, la ligne `fait` suit. Ici : la validation de l'informatique (étape 1) ; le premier soir (étape 2) ; les cinq jours ouvrés de corrections de l'accueil (étape 3) ; les trois exports du vendredi (étape 4) ; la vérification et la saisie des commandes par la personne (étape 5) ; la vérification et l'envoi des devis (étape 6).
- L'étape suivante est la première étape `-` ou `att.`, dans l'ordre (devant une étape `att.`, on demande d'abord où en est l'attente). Une étape en attente n'arrête que celles qui en dépendent : les étapes 3 et 4 sont de la même semaine et se préparent en même temps (l'accueil attend ses jours de corrections, le rapport attend le vendredi), l'étape 5 attend que 3 et 4 soient `fait` ou `sautée`, l'étape 6 attend la 5. Si aucune étape n'est à faire, la mise en service est terminée : le workflow tourne alors comme une routine (ouverture et clôture de la journée, rapport du lundi), et chaque nouvel agent d'un domaine voisin entre par la même porte, en commençant par ses corrections.

**Une question n'est pas un ordre.** « Où en est ma mise en service ? » : on affiche l'état et la prochaine action, puis on s'arrête. « Mets en place les opérations », « continue » ou « déroule » : on enchaîne jusqu'à la première étape en attente, puis on s'arrête et on le dit.

**Une demande au milieu du chemin** (« fais-moi un devis pour ce client »). L'étape 6 exige un cerveau validé, un `prices.md` à jour et au moins la semaine 2 faite ou sautée. Sans cela, on dit ce qui manque et on propose de commencer par l'étape 1. Jamais un devis chiffré sans grille de prix écrite.

### 1. Lancer l'étape suivante

Lire l'étape dans la table, appliquer sa règle de choix, invoquer la compétence retenue si elle existe, sinon suivre la méthode écrite plus bas. Écrire la sortie dans le fichier de l'étape (compteurs et décisions, sans nom, sans contenu de message), inscrire « fait » au journal (ou `en attente` quand l'étape dépend d'un geste ou d'une réponse qui arrive plus tard), puis passer à la suivante si elle n'est pas en attente et si la semaine d'avant est faite. Une étape qui porte un « Manque » le dit à la personne, avec le geste humain qui le comble. Une étape faite à la main ou arrêtée sur un geste humain écrit quand même son fichier : ce qui est prêt, ce qui attend la personne, qui s'en charge.

**Un minuteur est possible, jamais obligatoire.** L'accueil peut tourner toutes les heures et le rapport le lundi matin, avec l'outil de tâches planifiées dont la personne dispose. Un minuteur ne s'arme qu'après la validation de l'informatique, il ne fait que lire et rédiger, et il écrit au journal ce qu'il a fait.

<!-- etapes:debut -->
| # | Étape | Compétences | Règle de choix |
|---|---|---|---|
| 1 | Poser le cerveau commun | Écrire qui possède quoi et qui approuve quoi (people.md) : `operations:process-doc` · Écrire company.md, customers.md, prices.md et rules.md : à la main | Une seule validation, ici : les règles. Avant de brancher la boîte mail partagée, la personne qui s'occupe de l'informatique (ou le prestataire) lit les règles et les réglages de données ; sa validation s'écrit en tête de `01-cerveau.md` (« Validé le AAAA-MM-JJ par <fonction> ») et au journal ; sans elle, l'étape reste en attente et rien n'est branché. Selon Anthony Whitaker, les offres Team ou Enterprise de Claude sont conseillées parce que l'administrateur de l'entreprise y règle les données : à vérifier auprès d'Anthropic et de l'informatique pour l'offre réellement utilisée. Les e-mails de clients contiennent des données personnelles : le RGPD s'applique aux traitements d'un établissement situé dans l'Union européenne (CNIL, https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre1#Article3, ouvert le 08/11/2026) ; l'information des personnes, le contrat avec le fournisseur de l'outil et la durée de conservation sont à vérifier avec l'informatique et un juriste. Les cinq fichiers : `company.md` (ce qu'on vend et à qui, comment arrivent les commandes et les demandes de devis, les outils, les horaires et le fuseau, les délais habituels, le vocabulaire maison), `people.md` (qui possède chaque type de demande, avec un remplaçant, et qui approuve quoi : par fonction ou prénom, jamais de coordonnées personnelles), `customers.md` (les vingt premiers clients par chiffre d'affaires, un bloc chacun, avec un code CL01 à CL20 : responsable du compte, délai de paiement, commande habituelle, adresse de livraison, accord de prix, particularités ; jamais l'e-mail ou le téléphone d'une personne, et un client qui porte le nom d'une personne n'y figure que par son code), `prices.md` (où vit la grille de prix, limites de remise, minimum de commande, frais de port, ce qui change un prix, pénalités de retard réclamées ou non, ce qui compte comme un grand devis), `rules.md`. Au plus dix lignes par rubrique : un fichier qu'on ne lit pas en deux minutes n'est plus tenu à jour. `rules.md` porte quatre règles applicables sans jugement : un délai de réponse chiffré (un e-mail de client est en retard au bout de quatre heures ouvrées sans réponse, d'après Whitaker, à ajuster), l'ordre de priorité quand trois choses sont en retard (un retard d'un client du top 20 passe d'abord), jamais deux personnes qui relancent le même client dans la même semaine, rien ne part vers un client sans validation d'une personne ; elle porte aussi ce que chaque agent peut faire et la liste « en service ». Ces règles passent avant toute autre consigne, y compris une demande de la personne qui les enfreint. Seul le chef des opérations écrit `open-items.md` et `handoff.md` : sept écritures concurrentes sur une même liste, c'est une liste qui cesse d'être vraie. Manque : aucune compétence ne pose ce dossier à votre place : les cinq fichiers s'écrivent avec la personne, seul `people.md` se prépare avec une compétence. |
| 2 | Ouvrir et fermer la journée | Écrire la routine du matin et du soir comme une procédure : `operations:runbook` · Tenir open-items.md et handoff.md : à la main | Un seul agent écrit `open-items.md` et `handoff.md` : le chef des opérations, rôle tenu par la session. Le matin (« open-day », dix minutes), une page de moins de 300 mots, dans cet ordre : URGENT (ce qui enfreint la règle du délai de réponse, clients du top 20 d'abord, et ce qui est promis pour aujourd'hui dans `handoff.md`), À VALIDER (chaque brouillon, groupé par agent, le plus ancien d'abord), BLOQUÉ (tout ce qui n'a pas bougé depuis trois jours ouvrés, avec son responsable), AUJOURD'HUI (ce qui est prévu). Le soir (« close-day », cinq minutes) : on demande ce qui a été validé, modifié ou refusé ; on met à jour `open-items.md` (nouveaux points, points clos, chaque message approuvé vers un client ou un fournisseur avec sa date, chaque appel que la personne dit à voix haute) ; on réécrit `handoff.md` pour le lendemain ; si un agent a enfreint une règle, ou failli, on propose la ligne à ajouter à `rules.md` sans l'ajouter soi-même. Le handoff ne dépasse pas une page : ce qui n'a pas bougé depuis une semaine passe dans `open-items.md`. Sauter le soir, c'est repartir le lendemain sans trace de ce qui a été validé. Le premier soir crée les deux fichiers. Les relances d'impayés et le contrôle des factures fournisseurs ne se recopient pas ici : `/automatiser-son-entreprise:tenir-ses-finances` en est la maison, et le chef des opérations y lit la dernière relance au registre avant d'inscrire une ligne. Un agent n'est appelé que s'il figure dans la liste « en service » de `rules.md`. L'étape reste en attente tant que le premier soir n'a pas eu lieu avec les réponses de la personne. Manque : aucune compétence ne tient le handoff : c'est la session qui tient les deux fichiers, d'après la méthode du SKILL.md. Elle ne sait que ce qui lui est dit : un appel dont personne ne parle le soir n'existe pas. |
| 3 | Semaine 1, l'accueil de la boîte partagée | Trier la boîte et préparer les brouillons : `small-business:inbox-manager` · Aiguiller chaque e-mail et contrôler le délai de réponse : à la main | On juge sur le dernier message du fil, jamais sur son objet : un client qui répond dans un fil de mars pour une question d'aujourd'hui est aiguillé sur la question d'aujourd'hui. Chaque e-mail est classé (demande de devis, nouvelle commande, changement ou annulation, question de livraison, question de facture ou de paiement, facture fournisseur, réclamation, autre), reçoit son responsable depuis `people.md` (le responsable du compte si l'expéditeur est dans `customers.md` et que rien ne correspond), et la règle du délai de réponse se contrôle en heures ouvrées d'après `company.md`. Liste rendue : EN RETARD (clients du top 20 d'abord), BIENTÔT EN RETARD (plus de trois heures ouvrées sans réponse), AIGUILLÉS (une ligne : l'expéditeur, ce qu'il veut en huit mots, le responsable), POUR LES DEVIS, POUR LES COMMANDES. Hors des heures ouvrées, seuls les clients de `customers.md` sont signalés. Ce qu'on ne sait pas aiguiller va dans « pas sûr », avec la raison. On ne répond jamais. La première semaine, la personne corrige une dizaine d'aiguillages par jour ; le fichier de l'étape en garde le nombre et le type d'erreur, jamais le contenu des e-mails. `people.md` se met à jour le jour même d'un changement de rôle, pas dans le mois. Une facture fournisseur repérée se remet à `/automatiser-son-entreprise:tenir-ses-finances` (étape 3), une demande de support à `/automatiser-son-entreprise:traiter-les-demandes-clients`. Cette étape ne s'ouvre qu'une fois la boîte validée par l'informatique (étape 1) ; elle reste en attente tant que les cinq jours ouvrés de corrections ne sont pas écoulés et notés. Manque : le délai de réponse par heure ouvrée et le responsable par type de demande : la compétence citée trie la boîte d'une personne, elle ne désigne pas de responsable et ne mesure aucun délai. L'aiguillage par `people.md` et la règle du délai se font à la main. |
| 4 | Semaine 1, le rapport du lundi | `small-business:report-builder` · `operations:status-report` · `small-business:monday-brief` | Trois exports déposés le vendredi dans `exports/`, la date dans le nom de fichier (par exemple balance-agee-2026-10-02.csv) : les commandes ouvertes avec leur date promise (logiciel de commandes), la balance âgée des clients (comptabilité), les devis ouverts avec leur valeur et leur date d'envoi (CRM ou là où vivent les devis). C'est dix minutes pour la personne qui tient la finance, et chaque chiffre du lundi en dépend. Une page, l'argent d'abord : trésorerie (total dû, part de plus de 45 jours, variation sur la semaine, cinq plus gros retards), commandes en retard sur la date promise (nombre, trois plus grosses), devis (valeur envoyée, valeur gagnée, grands devis ouverts de plus de 14 jours, « grand » étant défini dans `prices.md`), accueil (combien de fois la règle du délai a été enfreinte, pour quels clients), et tout point signalé par un agent encore ouvert après cinq jours ouvrés. Elle se termine par la décision que la direction doit prendre cette semaine et pourquoi elle ne peut pas attendre. Les dates des exports sont en tête ; un export manquant ou vieux de plus de 7 jours est dit et sa rubrique laissée de côté, on ne l'estime pas. Chaque chiffre a son calcul dans une courte annexe, et on n'explique pas une variation que les fichiers n'expliquent pas. Les tranches de retard et les relances ne se recalculent pas ici : elles relèvent de `/automatiser-son-entreprise:tenir-ses-finances`. Le rapport n'est à jour que si le dernier export l'est. L'étape reste en attente tant que les trois exports ne sont pas déposés. Manque : aucune compétence ne lit seule les trois exports : la définition du rapport (les chiffres demandés, la règle des 7 jours, la décision finale) s'écrit une fois avec la compétence et se rejoue chaque lundi. |
| 5 | Semaine 2, la saisie des commandes | à la main | Ne s'ouvre que lorsque la semaine 1 (accueil et rapport) est faite ou sautée au journal. Lire l'e-mail et chaque pièce jointe, scans compris, et relever le client, son numéro de commande, l'adresse de livraison, la date demandée et chaque ligne (référence, désignation, quantité, unité, prix donné). Signaler : une référence inconnue, un prix différent de la grille ou de l'accord du client, une quantité de plus du double ou de moins de la moitié de l'habituelle, une date demandée plus courte que le délai habituel, une adresse de livraison différente. Rendre un tableau qu'une personne saisit ligne par ligne, avec une colonne « signalements » ; une ligne sans écart dit « clair ». Les références et les quantités se recopient comme le client les a écrites, même quand elles paraissent fausses : la correction va dans la colonne « signalements », jamais dans la ligne. Ce qu'on ne peut pas lire sur un scan s'écrit « illisible », jamais un chiffre deviné. Les quantités ne se vérifient que pour les clients de `customers.md` : pour tous les autres, une personne lit les quantités. On ne saisit rien dans aucun logiciel : une personne saisit. Le fichier de l'étape garde des compteurs (commandes lues, lignes claires, lignes signalées, lignes illisibles), jamais le contenu des commandes. L'étape reste en attente tant que la personne n'a pas vérifié les signalements et saisi les commandes. Manque : aucune compétence publique ne saisit une commande, et ce workflow ne touche jamais au logiciel de commandes. Les télécopies, les écritures à la main et les tampons reviennent avec des « illisible » : c'est la règle qui fonctionne. |
| 6 | Semaine 3, les devis | `small-business:proposal-builder` | Ne s'ouvre que lorsque la semaine 2 est faite ou sautée au journal. Environ 50 devis passés rangés dans `quotes/`, le nom de fichier terminé par gagné ou perdu quand on le sait : c'est de là que viennent « les trois derniers chantiers semblables », et l'historique contient aussi les devis perdus parce que trop chers, d'où ce marquage. Pour chaque demande : lister ce que le client demande, puis ce qu'il n'a pas dit et dont le prix dépend (finition, emballage, livraison) ; trouver les trois devis passés les plus proches par produit et par quantité, les nommer et dire gagné ou perdu ; chiffrer chaque ligne depuis la grille de `prices.md`, appliquer l'accord du client puis les règles de minimum et de port ; comparer le prix unitaire aux trois devis et dire pourquoi s'il s'écarte de plus de 10 % des trois ; contrôler la remise contre la limite de `prices.md` (au-dessus, l'approbateur de `people.md`). Brouillon dans la forme du dernier devis envoyé, message d'accompagnement de quatre lignes au plus. S'il manque une information dont le prix dépend, on ne la devine pas : on rédige d'abord la question au client, puis le devis avec l'hypothèse écrite en tête. Jamais un taux, une quantité ou un délai inventé : une ligne sans comparable reste un blanc nommé pour la personne. La personne vérifie le prix et la date puis envoie elle-même ; on vérifie chaque ligne des vingt premiers devis, pas seulement le total. La facture d'acompte et la signature ne font pas partie de cette étape : elles relèvent de `/conclure-une-vente:conclure-une-vente`. Le fichier de l'étape garde des compteurs (demandes, brouillons, questions au client, devis vérifiés ligne à ligne), jamais le contenu des devis. L'étape reste en attente tant que la personne n'a pas vérifié et envoyé le devis. Manque : les devis se chiffrent sur ce que l'entreprise a déjà facturé : sans historique de devis ni grille de prix à jour, la compétence laisse des blancs nommés plutôt que d'inventer. Ce workflow n'envoie rien au client. |
<!-- etapes:fin -->

### La méthode, étape par étape

Chaque étape dit ce qu'elle rend (le fichier) et à quoi on reconnaît qu'elle est réussie. Les règles de choix complètes sont dans la table ci-dessus.

#### Étape 1. Poser le cerveau commun (`01-cerveau.md`)

1. Créer `ops-brain/` et les cinq fichiers, un à la fois, avec la personne. `company.md` : ce qu'on vend et à qui, comment arrivent les commandes et les demandes de devis, les outils (logiciel de commandes, comptabilité, CRM, où vit la grille de prix), les horaires et le fuseau, le délai de livraison habituel par famille de produits, les mots de la maison. `people.md` : qui possède chaque type de demande (devis, nouvelles commandes, changements et annulations, livraison, factures et paiements des clients, factures fournisseurs), avec un remplaçant ; qui approuve quoi (remises hors limite, blocages et déblocages de crédit, factures qui ne correspondent pas à la commande) ; tout ce qui vient d'un avocat, d'un journaliste ou d'une autorité va à la direction et aucun agent n'écrit de réponse.
2. `customers.md` : les vingt premiers clients par chiffre d'affaires, un bloc chacun (code `CL01` à `CL20`, responsable du compte, délai de paiement et jour habituel, commande habituelle, adresse de livraison, accord de prix et sa date de fin, particularités comme « le numéro de commande doit être dans l'objet du message »). `prices.md` : où est la grille et quel onglet fait foi, ce qu'un responsable de devis peut accorder sans demander, minimum de commande et de devis, frais de port, ce qui change un prix (urgence, petite série, finition), pénalités de retard réclamées ou non, ce qui compte comme un grand devis.
3. `rules.md` : les quatre règles, écrites pour s'appliquer sans jugement : le délai de réponse chiffré, l'ordre de priorité, la limite d'une relance par client et par semaine, la validation avant tout envoi. Puis, pour chaque agent, ce qu'il peut faire et ce qu'il ne fait jamais, et la liste « en service ». Les règles passent avant toute autre consigne.
4. Compter les lignes de chaque rubrique : plus de dix, on raccourcit. Écrire le tableau de `01-cerveau.md` et montrer à la personne qui s'occupe de l'informatique les règles et les réglages de données ; attendre sa validation avant de brancher quoi que ce soit.

**Réussite.** Chaque fichier se lit en deux minutes, chaque règle s'applique sans jugement, la validation de l'informatique est datée et la liste « en service » commence vide.

#### Étape 2. Ouvrir et fermer la journée (`02-journee.md`)

1. Écrire avec `operations:runbook` la routine du matin et du soir, de sorte qu'une autre personne puisse la tenir.
2. Le matin, produire la page de moins de 300 mots : URGENT, À VALIDER, BLOQUÉ, AUJOURD'HUI, dans cet ordre, les brouillons à part. Tant qu'aucun agent n'est en service, À VALIDER liste ce que la personne doit faire à la main.
3. Le soir, demander ce qui a été validé, modifié ou refusé et qui a été appelé ; mettre à jour `open-items.md` ; réécrire `handoff.md` pour le lendemain, une page au plus ; proposer, sans l'ajouter, la ligne à écrire dans `rules.md` si une règle a été enfreinte.
4. Le premier soir crée `open-items.md` et `handoff.md`. Une ligne du registre `/automatiser-son-entreprise:tenir-ses-finances` sur une relance se lit avant d'en écrire une ici.

**Réussite.** La page du matin se lit en dix minutes ; le soir tient en cinq ; le handoff tient sur une page ; chaque appel sur l'argent a sa ligne datée.

#### Étape 3. Semaine 1, l'accueil de la boîte partagée (`03-accueil.md`)

1. Brancher la boîte partagée seulement après la validation de l'informatique, avec un compte qui peut la lire. Inscrire l'accueil dans la liste « en service » de `rules.md`, avec la date.
2. Pour chaque e-mail non encore traité : le classer, trouver son responsable dans `people.md`, contrôler le délai de réponse en heures ouvrées, juger sur le dernier message du fil. Étiqueter le message du nom du responsable si la messagerie le permet, sinon le dire en tête de la liste.
3. Rendre la liste : EN RETARD, BIENTÔT EN RETARD, AIGUILLÉS, POUR LES DEVIS, POUR LES COMMANDES. Utiliser `small-business:inbox-manager` pour le tri et les brouillons, à la main pour l'aiguillage et le délai. Ne jamais répondre.
4. Chaque jour de la première semaine : la personne corrige une dizaine d'aiguillages ; écrire le nombre et le type d'erreur dans le tableau, et mettre `people.md` à jour le jour même d'un changement de rôle.

**Réussite.** Chaque e-mail de la boîte a un responsable dans l'heure ; rien d'un client du top 20 n'est resté non vu ; à la fin de la semaine, le nombre de corrections baisse et les erreurs répétées sont devenues une ligne de `people.md` ou de `rules.md`.

#### Étape 4. Semaine 1, le rapport du lundi (`04-rapport.md`)

1. Faire déposer les trois exports dans `exports/` le vendredi, la date dans le nom, par la personne qui tient la finance : dix minutes.
2. Écrire avec `small-business:report-builder` la définition du rapport : les chiffres demandés (trésorerie, commandes en retard, devis, accueil, points signalés), la règle des 7 jours d'export, la décision finale. La rejouer chaque lundi.
3. Produire une page, l'argent d'abord, les dates des exports en tête, le calcul de chaque chiffre en annexe ; l'enregistrer dans `reports/` avec la date dans le nom.
4. Terminer par la décision que la direction doit prendre cette semaine et pourquoi elle ne peut pas attendre. Un export manquant ou trop vieux : la rubrique est omise et dite, jamais estimée.

**Réussite.** Une page, les dates des exports en première ligne, chaque chiffre avec son calcul, une décision qui ne peut pas attendre. La personne vérifie deux chiffres avant la réunion.

#### Étape 5. Semaine 2, la saisie des commandes (`05-commandes.md`)

1. Prendre ce que l'accueil marque « pour les commandes », ou ce que la personne apporte.
2. Lire l'e-mail et toutes les pièces jointes, scans compris ; relever client, numéro de commande, livraison, date demandée, lignes.
3. Contrôler chaque ligne contre `customers.md`, `prices.md` et `company.md` ; rendre le tableau avec sa colonne « signalements », sans corriger la ligne : la correction va dans la colonne.
4. Écrire « illisible » dans toute cellule qu'on ne peut pas lire. La personne saisit ensuite, ligne par ligne, dans son logiciel.

**Réussite.** Chaque ligne dit « clair » ou porte un signalement ; aucune cellule n'a un chiffre deviné ; la personne n'a eu qu'à vérifier et saisir.

#### Étape 6. Semaine 3, les devis (`06-devis.md`)

1. Faire ranger dans `quotes/` une cinquantaine de devis passés, avec gagné ou perdu dans le nom quand on le sait.
2. Pour chaque demande de devis : suivre la règle de choix, avec `small-business:proposal-builder` pour le brouillon et le message d'accompagnement. S'il manque une information dont le prix dépend, rédiger d'abord la question au client.
3. Vérifier chaque ligne des vingt premiers devis, pas seulement le total. La personne contrôle le prix et la date, puis envoie elle-même.

**Réussite.** Chaque devis nomme ses trois devis voisins, justifie un écart de plus de 10 % et reste dans la limite de remise ; aucun taux, quantité ou délai n'est inventé ; la personne a envoyé chaque devis elle-même.

### 2. Clore un passage

À la fin de chaque séance, on note au journal l'état (fait, en attente et de quoi, prochaine action) et les décisions prises. Une compétence qui a déçu à une étape se note aussi : on rouvre alors le choix de cette étape.

## D'où vient la méthode

Chaque méthode reprise est créditée. La méthode d'Anthony Whitaker ne déclare aucune licence : elle est reformulée en français, rien n'est copié mot pour mot. Les compétences d'Anthropic sont appelées telles quelles.

| Source | Auteur | Licence | Ce qu'on en reprend |
|---|---|---|---|
| « The Claude Operations Team : Seven Agents From First Email to Paid Invoice » (page publique de l'auteur) | Anthony Whitaker | aucune déclarée | Le dossier partagé que chaque agent lit d'abord et ses fichiers, les quatre règles applicables sans jugement, le chef des opérations seul à écrire `open-items.md` et `handoff.md`, l'ouverture et la clôture de la journée, l'accueil (jugé sur le dernier message du fil, une dizaine de corrections par jour la première semaine), le rapport du lundi (trois exports datés, l'argent d'abord), la saisie des commandes (« illisible » plutôt que deviner), les devis (les trois devis les plus proches, vérifier les vingt premiers), la mise en service en trois semaines et les limites. |
| `operations:process-doc`, `operations:runbook`, `operations:status-report`, `small-business:inbox-manager`, `small-business:report-builder`, `small-business:monday-brief`, `small-business:proposal-builder` ([anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)) | Anthropic | Apache-2.0 | Les compétences des étapes 1 à 6, appelées telles quelles : leur règle de choix dit ce que chacune fait et ce qu'elle ne fait pas. |

La page de Whitaker a été lue le 08/11/2026. Son contrôle des factures fournisseurs et ses relances ne sont pas reprises ici : `/automatiser-son-entreprise:tenir-ses-finances` les porte, avec leurs crédits.

## Ce qui manque et ce que ça ne fait pas

- **Ce workflow ne touche jamais au logiciel de commandes ni à la comptabilité.** Les lignes de commande se saisissent à la main, un paiement se fait à la main. Les connecter proprement est un chantier à part, pas un réglage.
- **Il n'est à jour que si le cerveau l'est.** Un changement de prix que personne n'a écrit dans `prices.md` est chiffré à l'ancien prix, avec aplomb. Une personne tient le cerveau, un quart d'heure le vendredi.
- **Il ne sait que ce qui est écrit.** Un coup de téléphone, une promesse faite dans un couloir, un SMS envoyé de la voiture n'existent pas tant que quelqu'un ne le dit pas le soir.
- **Les mauvais scans le gênent.** Les télécopies, les quantités écrites à la main et les tampons reviennent avec des « illisible » : c'est la règle qui fonctionne.
- **Il ne devine pas qu'un client va partir.** Il peut rédiger un rappel raisonnable à un compte qui parle déjà à un concurrent : la validation est l'endroit où entre la lecture que vous avez de la relation, et c'est pourquoi la règle de validation n'a aucune exception.
- **Une saisie de commande n'a pas de compétence publique** (étape 5) ; le tri d'une boîte partagée par responsable et le délai de réponse non plus (étape 3) : ce sont des méthodes écrites ici.

## Frontières

Les workflows cités ici se trouvent dans le même dépôt de plugins que celui-ci.

| Demande | Va à |
|---|---|
| Contrôler les factures fournisseurs avant paiement, relancer les impayés, clôturer le mois | `/automatiser-son-entreprise:tenir-ses-finances` |
| Répondre à un message de support, du premier message à la réponse | `/automatiser-son-entreprise:traiter-les-demandes-clients` |
| Chiffrer une proposition, négocier, obtenir la signature, l'acompte | `/conclure-une-vente:conclure-une-vente` |
| Recruter pour combler un poste des opérations | `/automatiser-son-entreprise:recruter` |
| Accueillir un nouveau client | `/accueillir-un-nouveau-client:accueillir-un-nouveau-client` |
| Évaluer ou renouveler un fournisseur (coût, risque, négociation) | `operations:vendor-review` |
