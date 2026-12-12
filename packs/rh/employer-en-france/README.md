# Employer en France : embaucher, payer, tenir ses obligations

Six étapes pour employer un salarié en France sans se tromper : préparer la première embauche (dont la DPAE), écrire le contrat, vérifier le salaire et la fiche de paie, gérer congés et protection sociale, tenir les obligations de chaque année, et se séparer dans les règles. Le calcul de la paie lui-même reste au logiciel de paie ou au cabinet.

## Installer

```text
claude plugin install employer-en-france --marketplace Florentmaisoncelle/zerogravity-skills
```

Une seule commande : tout ce que le workflow appelle est dans le pack.

Le calcul de la paie (cotisations, net, DSN) reste au logiciel de paie ou au cabinet : aucune compétence publique ne le fait aujourd'hui. Le pack vérifie la fiche de paie ; il ne la calcule pas.

## Lancer

Dans Claude Code : `/employer-en-france:employer-en-france`, ou décrire simplement le besoin.

## Les étapes

1. **Préparer l'embauche** : La liste de ce qu'il faut faire avant le premier jour : DPAE à l'Urssaf, affiliations, registre du personnel, visite d'information, convention collective, et ce que change le passage de 11 ou 50 salariés.
2. **Écrire le contrat** : Le contrat de travail (CDI ou CDD) relu clause par clause, avec la convention collective appliquée.
3. **Vérifier le salaire et la fiche de paie** : Le salaire comparé au SMIC et au minimum de la convention, les heures supplémentaires calculées, la fiche de paie contrôlée ligne par ligne.
4. **Gérer les congés et la protection sociale** : Les congés payés acquis et pris, la mutuelle et la prévoyance mises en place avec leurs dispenses.
5. **Tenir les obligations de chaque année** : Le calendrier des obligations RH qui reviennent : entretiens professionnels, affichages, document unique, déclarations.
6. **Se séparer dans les règles** : La procédure à suivre pour une fin de période d'essai ou une rupture conventionnelle, avec ses délais.

## D'où viennent les compétences

Nos workflows (MIT) s'appuient sur des compétences publiques, embarquées sans modification avec leur licence et leur mention d'origine (`shared/NOTICE.md`, `shared/NOTICE-originskill.md`) :

- [originlabs-app/origin-skill-install](https://github.com/originlabs-app/origin-skill-install) (OriginSkill, 3 étoiles au 12/12/2026, CC BY 4.0)

Le connecteur payant d'OriginSkill que ses fiches présentent n'est pas requis : chaque fiche marche sans lui. Il envoie à leur serveur les données saisies.
