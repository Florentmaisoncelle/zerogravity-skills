---
name: employer-en-france
description: >-
  Accompagne l'employeur d'une petite entreprise française, en une commande : affiche où on en est
  (état calculé depuis le dossier `employer/`), puis déroule six étapes dans l'ordre (préparer
  l'embauche et la DPAE, écrire le contrat, vérifier le salaire et la fiche de paie, congés et
  protection sociale, obligations de chaque année, se séparer dans les règles), une compétence par
  étape. À utiliser quand quelqu'un dit « j'embauche mon premier salarié », « CDI ou CDD ? »,
  « ma fiche de paie est-elle juste ? », « combien de congés lui reste-t-il ? », « comment faire une
  rupture conventionnelle ? ». Pas pour recruter (trouver et choisir le candidat : /automatiser-son-entreprise:recruter),
  pas pour calculer la paie (logiciel de paie ou cabinet), pas pour un licenciement (un avocat).
metadata:
  scope: "employeurs français de 0 à 50 salariés ; droit du travail français à la date de la fiche"
  owns: "l'ordre des six étapes, l'état dérivé du dossier employer/, le journal des décisions"
  consumes: "les fiches OriginSkill embarquées (CC BY 4.0)"
---

# /automatiser-son-entreprise:employer-en-france : employer sans se tromper

## Ce qu'elle fait

Employer en France, c'est une suite de démarches à date fixe et de règles qui changent chaque année. Ce workflow dit où en est l'employeur, l'étape suivante, et lance la fiche qui la tient : de la DPAE avant le premier jour jusqu'à la fin du contrat.

**Règle commune.** Le workflow contrôle et prépare ; il ne déclare, ne signe ni ne paie rien. Le calcul de la paie reste au logiciel de paie ou au cabinet : ici, on le vérifie. Un licenciement part chez un avocat.

## Avant de commencer

- **Le dossier** : `employer/` à la racine du projet de l'entreprise. Aucune donnée personnelle dedans : les salariés s'y écrivent par numéro (S01…), jamais par nom ; les salaires réels restent dans le logiciel de paie.
- Les fiches citées viennent d'OriginSkill (CC BY 4.0, copiées sans modification, `shared/NOTICE-originskill.md`). Leur connecteur payant n'est pas requis.
- Un montant légal (SMIC, plafonds) change au 1er janvier, parfois en cours d'année : la fiche donne sa date ; au-delà de six mois, on vérifie la source officielle.

<!-- prerequis:debut -->
## Prérequis

Tout ce dont ce workflow a besoin est dans le plugin : rien à installer.
<!-- prerequis:fin -->

## L'état, puis l'étape suivante

Lire `employer/journal.md` et les fichiers d'étape présents ; dire en une ligne où on en est et quelle étape suit ; lancer sa compétence ; écrire le fichier de l'étape ; passer à la suivante sans redemander.

<!-- etapes:debut (généré par workflow_outil.py, ne pas éditer à la main) -->
| # | Étape | Compétences | Règle de choix |
|---|---|---|---|
| 1 | Préparer l'embauche | Embaucher son premier salarié : `automatiser-son-entreprise:premiere-embauche-fr` · Franchir 11 ou 50 salariés : `automatiser-son-entreprise:seuils-effectif-11-50-fr` | La DPAE se fait avant la prise de poste, au plus tôt huit jours avant (article R1221-4). Chaque démarche porte sa date limite. |
| 2 | Écrire le contrat | Rédiger ou relire le contrat : `automatiser-son-entreprise:contrat-travail-fr` · Terminer ou renouveler un CDD : `automatiser-son-entreprise:cdd-fr` · Appliquer la convention collective : `automatiser-son-entreprise:convention-collective-appliquer-fr` | Un CDD exige un motif écrit ; sans lui, il devient un CDI. La convention collective se trouve avant le contrat, jamais après. |
| 3 | Vérifier le salaire et la fiche de paie | Vérifier le SMIC et le minimum conventionnel : `automatiser-son-entreprise:smic-minimum-conventionnel-fr` · Calculer les heures supplémentaires : `automatiser-son-entreprise:heures-supplementaires-fr` · Contrôler la fiche de paie : `automatiser-son-entreprise:controle-fiche-de-paie-fr` | On contrôle une fiche de paie produite ailleurs ; on ne la calcule pas. Un écart se chiffre et se signale au cabinet ou au logiciel de paie. |
| 4 | Gérer les congés et la protection sociale | Calculer les congés payés : `automatiser-son-entreprise:conges-payes-fr` · Mettre en place mutuelle et prévoyance : `automatiser-son-entreprise:mutuelle-prevoyance-salaries-fr` | Les congés se comptent en jours ouvrables ou ouvrés selon ce qui est écrit, jamais mélangés. Une dispense de mutuelle se garde par écrit. |
| 5 | Tenir les obligations de chaque année | Suivre les obligations RH : `automatiser-son-entreprise:obligations-rh-periodiques-fr` | Chaque obligation porte sa date et sa preuve écrite ; une obligation sans preuve n'est pas faite. |
| 6 | Se séparer dans les règles | Mettre fin à une période d'essai : `automatiser-son-entreprise:rupture-periode-essai-fr` · Conclure une rupture conventionnelle : `automatiser-son-entreprise:rupture-conventionnelle-fr` | Un délai de prévenance ou de rétractation se compte en jours calendaires et se respecte au jour près. Un licenciement passe par un avocat ou un conseil : le workflow ne le conduit pas. |
<!-- etapes:fin -->

## Ce qu'elle ne fait jamais

- Déposer une DPAE, une DSN ou une déclaration à la place de l'employeur.
- Calculer une paie : elle la vérifie.
- Conduire un licenciement ou un contentieux.
- Écrire le nom d'un salarié ou son salaire réel dans le dossier d'état.

## Ce qu'elle écrit

`employer/journal.md` (une ligne par décision) et un fichier par étape, listé dans le tableau ci-dessus.

*Fiches OriginSkill, CC BY 4.0, copiées sans modification avec leur mention d'origine.*
