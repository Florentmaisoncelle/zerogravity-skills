# Se mettre en règle : site, CGV, données personnelles, contrats

Six étapes pour qu'une petite entreprise française soit en règle sur ce qu'on lui demande le plus souvent : le cadre, les mentions légales du site, les conditions générales de vente, le registre des données personnelles, les contrats et le droit de prospecter. Chaque étape rend un contrôle point par point et la liste de ce qui reste à corriger ; rien ne se publie ni ne se signe sans la personne.

## Installer

```text
claude plugin install se-mettre-en-regle --marketplace Florentmaisoncelle/zerogravity-skills
```

Une seule commande : tout ce que le workflow appelle est dans le pack.

Conseillé pour relire un contrat : `claude plugin install legal --marketplace anthropics/knowledge-work-plugins` (Anthropic, Apache 2.0). Pour un audit RGPD complet d'un site ou l'analyse d'un contrat de sous-traitance : les compétences de [lawve-ai/awesome-legal-skills](https://github.com/lawve-ai/awesome-legal-skills) (1 015 étoiles), sous licence AGPL-3.0, à installer à part : nous ne les embarquons pas.

## Lancer

Dans Claude Code : `/se-mettre-en-regle:se-mettre-en-regle`, ou décrire simplement le besoin.

## Les étapes

1. **Poser le cadre (une seule fois)** : Le cadre : forme de l'entreprise, clients professionnels ou particuliers, site web ou non, données personnelles traitées, contrats en cours.
2. **Vérifier les mentions légales du site** : La page des mentions légales contrôlée mention par mention : présent, absent, à corriger, avec l'article qui l'exige.
3. **Vérifier ses conditions générales de vente** : Les CGV contrôlées clause par clause (professionnels, particuliers ou les deux) : présente, absente ou non conforme, avec la correction proposée.
4. **Tenir le registre des données personnelles** : Le registre des traitements (article 30 du RGPD) : chaque traitement, sa finalité, ses données, ses destinataires, sa durée de conservation.
5. **Négocier et relire ses contrats** : Pour chaque contrat : ce qu'on demande, ce qu'on cède, la marge de négociation et les clauses à risque.
6. **Prospecter dans les règles** : Pour chaque campagne prévue (e-mail, téléphone, LinkedIn) : le droit de contacter ou non, la mention d'opposition à mettre, la base légale.

## D'où viennent les compétences

Nos workflows (MIT) s'appuient sur des compétences publiques, embarquées sans modification avec leur licence et leur mention d'origine (`shared/NOTICE.md`, `shared/NOTICE-originskill.md`) :

- [originlabs-app/origin-skill-install](https://github.com/originlabs-app/origin-skill-install) (OriginSkill, 3 étoiles au 12/12/2026, CC BY 4.0)

Le connecteur payant d'OriginSkill que ses fiches présentent n'est pas requis : chaque fiche marche sans lui. Il envoie à leur serveur les données saisies.
