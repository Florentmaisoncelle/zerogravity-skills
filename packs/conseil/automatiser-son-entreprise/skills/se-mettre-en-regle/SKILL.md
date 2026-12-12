---
name: se-mettre-en-regle
description: >-
  Met une petite entreprise française en règle sur ses obligations les plus courantes, en une commande :
  affiche où on en est (état calculé depuis le dossier `en-regle/`), puis déroule six étapes dans l'ordre
  (le cadre, les mentions légales du site, les CGV, le registre des données personnelles, les contrats,
  le droit de prospecter), une compétence par étape. À utiliser quand quelqu'un dit « mes CGV sont-elles
  conformes ? », « vérifie mes mentions légales », « dois-je tenir un registre RGPD ? », « ai-je le droit
  de contacter ce prospect ? », « je dois négocier ce contrat ». Pas pour un litige ni un contentieux
  (un avocat), pas pour la compta (/automatiser-son-entreprise:tenir-ses-finances), pas pour l'embauche (/automatiser-son-entreprise:employer-en-france).
metadata:
  scope: "TPE et PME françaises ; droit français en vigueur à la date de la fiche"
  owns: "l'ordre des six étapes, l'état dérivé du dossier en-regle/, le journal des décisions"
  consumes: "les fiches OriginSkill embarquées (CC BY 4.0) ; le plugin legal d'Anthropic en autre choix"
---

# /automatiser-son-entreprise:se-mettre-en-regle : être en règle, point par point

## Ce qu'elle fait

Une petite entreprise apprend souvent qu'elle n'était pas en règle le jour d'un litige ou d'un contrôle. Ce workflow passe en revue ce qu'on lui demande le plus souvent, dans l'ordre, et rend pour chaque sujet un contrôle point par point et la liste de ce qui reste à corriger.

**Règle commune.** Le workflow contrôle et prépare ; il ne publie, ne signe ni n'envoie rien. Chaque règle citée porte sa source et sa date ; une règle sans source ne s'écrit pas. Un sujet à risque (litige, licenciement, contentieux) part chez un avocat.

## Avant de commencer

- **Le dossier** : `en-regle/` à la racine du projet de l'entreprise. Aucune donnée personnelle dedans : des numéros, jamais des noms.
- Les fiches citées viennent d'OriginSkill (CC BY 4.0, copiées sans modification, `shared/NOTICE-originskill.md`). Leur connecteur payant n'est pas requis.
- Une règle change (taux légal, seuils) : la fiche donne sa date de relevé ; au-delà de six mois, on vérifie la source officielle avant de conclure.

<!-- prerequis:debut -->
## Prérequis

Tout ce dont ce workflow a besoin est dans le plugin. Un compagnon conseillé s'installe à part ; il n'est pas indispensable : s'il manque, le workflow fait l'étape à la main.

```text
/plugin marketplace add anthropics/knowledge-work-plugins
/plugin install legal@knowledge-work-plugins
```
<!-- prerequis:fin -->

## L'état, puis l'étape suivante

Lire `en-regle/journal.md` et les fichiers d'étape présents ; dire en une ligne où on en est et quelle étape suit ; lancer sa compétence ; écrire le fichier de l'étape ; passer à la suivante sans redemander.

<!-- etapes:debut (généré par workflow_outil.py, ne pas éditer à la main) -->
| # | Étape | Compétences | Règle de choix |
|---|---|---|---|
| 1 | Poser le cadre (une seule fois) | manque déclaré | Une question à la fois, une réponse par défaut proposée. Rien ne se cherche en ligne sur l'entreprise sans son accord. |
| 2 | Vérifier les mentions légales du site | Contrôler les mentions légales : `automatiser-son-entreprise:mentions-legales-site-fr` | On lit la page publiée, jamais un brouillon supposé. Une mention manquante se liste avec son texte à ajouter ; la page ne se modifie pas sans la personne. |
| 3 | Vérifier ses conditions générales de vente | Contrôler les CGV : `automatiser-son-entreprise:cgv-conformes-fr` | Les CGV entre professionnels et avec des particuliers ne portent pas les mêmes clauses obligatoires : on le tranche d'abord. Le taux des pénalités se compare au plancher légal du semestre. |
| 4 | Tenir le registre des données personnelles | Tenir le registre RGPD : `automatiser-son-entreprise:rgpd-registre-traitements-fr` | Un traitement par ligne, sans nom de personne. Un outil en ligne utilisé (CRM, messagerie, paie) est un traitement ou un sous-traitant à lister. |
| 5 | Négocier et relire ses contrats | Négocier un contrat : `automatiser-son-entreprise:negocier-un-contrat` · Relire un contrat : `legal:review-contract` | Une remise ou un délai se négocie contre une contrepartie écrite. Un contrat important passe par un avocat : le workflow prépare la relecture, il ne la remplace pas. |
| 6 | Prospecter dans les règles | Vérifier le droit de contacter : `automatiser-son-entreprise:droit-de-contacter-fr` | Un professionnel et un particulier ne se prospectent pas sous les mêmes règles. Une opposition reçue s'applique tout de suite et partout. |
<!-- etapes:fin -->

## Ce qu'elle ne fait jamais

- Publier une page, signer un contrat ou envoyer un message.
- Remplacer un avocat sur un litige ou un contrat à fort enjeu.
- Citer une règle sans sa source et sa date.

## Ce qu'elle écrit

`en-regle/journal.md` (une ligne par décision) et un fichier par étape, listé dans le tableau ci-dessus.

*Fiches OriginSkill, CC BY 4.0, copiées sans modification avec leur mention d'origine. Le plugin legal d'Anthropic reste un compagnon installé à part.*
