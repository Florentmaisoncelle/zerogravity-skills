# Tenir sa boîte mail, du tri au brouillon prêt

Sept étapes dans l'ordre : régler sa boîte une fois, trier et dire ce qui attend, répondre vite aux demandes entrantes, écrire dans sa voix, relancer sans harceler, ranger et filtrer, apprendre de ses corrections. Brouillon seulement : la personne envoie.

## Installer

```text
claude plugin install tenir-sa-boite-mail --marketplace Florentmaisoncelle/zerogravity-skills
```

Une seule commande : le tri et la réponse rapide s'appuient sur deux compétences d'Anthropic, inbox-manager et speed-to-lead (Apache 2.0), embarquées dans le pack avec leur mention d'origine. Conseillé pour les cas délicats : `claude plugin install customer-support --marketplace anthropics/knowledge-work-plugins`.

## Lancer

Dans Claude Code : `/tenir-sa-boite-mail:tenir-sa-boite-mail`, ou décrire simplement le besoin (« trie ma boîte mail », « qui dois-je relancer ? »).

Le pack ne fait que des brouillons : vous envoyez vous-même. Aucun mail ne part, aucun filtre ne se crée et aucun mail d'une personne ne s'archive sans votre oui. Une demande « stop » ou « désinscrivez-moi » passe toujours en tête et ne reçoit jamais de réponse commerciale.

## Les étapes

1. **Régler sa boîte** : Les règles de tri écrites en phrases, la liste « que faire de chaque libellé », la table « qui reçoit quoi », le profil de voix (vouvoiement, formules, règles d'écriture) et les interdits, validés une fois par la personne.
2. **Trier et dire ce qui attend** : Un brief court des nouveaux mails en trois seaux (à vous, brouillon prêt, traité), rangés par conséquence, avec les promesses enfouies ; un mail « stop » ou « désinscrivez-moi » en tête, ajouté à la liste d'exclusion.
3. **Répondre vite aux demandes entrantes** : Chaque demande entrante (formulaire, mail, prise de contact) qualifiée en quatre seaux, avec un brouillon de réponse qui propose de vrais créneaux ; une demande chaude signalée à la personne par son canal.
4. **Écrire dans sa voix** : Chaque brouillon écrit d'après le profil de voix, dans le fil, sans prix, date ni engagement absent du fil, et sans donnée sensible recopiée.
5. **Relancer sans harceler** : La liste des fils sans réponse, des devis envoyés et des promesses échues, chacun avec un brouillon de relance espacé, arrêté dès une réponse ou une opposition.
6. **Ranger et filtrer** : Des filtres et des libellés proposés d'après les expéditeurs automatiques qui reviennent, chacun avec un témoin positif et un négatif, créés seulement après le oui de la personne.
7. **Apprendre de ses corrections** : Chaque correction de la personne devenue une règle datée, une ligne de journal par passage et une revue de la semaine (ce qui a été corrigé, ce qui a manqué).

## Licence

MIT pour nos compétences. inbox-manager, speed-to-lead et le dossier `shared/` viennent du plugin small-business d'Anthropic : ils gardent leur licence Apache 2.0 (`shared/LICENSE-APACHE-2.0`) et leur mention d'origine (`shared/NOTICE.md`).
