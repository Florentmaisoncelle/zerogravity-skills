# Tenir ses finances : clôturer le mois, payer, encaisser, prévoir

Le cycle financier d'un mois en sept étapes : poser le cadre une fois, rapprocher le mois et retrouver les factures manquantes, contrôler les factures fournisseurs avant paiement, relancer les impayés, prévoir la trésorerie, remettre le dossier au cabinet comptable, préparer la TVA et la facture électronique. Rien ne se paie, ne s'envoie ni ne se corrige tout seul : chaque paiement, chaque envoi et chaque écriture restent un geste de la personne.

## Installer

```text
claude plugin install tenir-ses-finances --marketplace Florentmaisoncelle/zerogravity-skills
```

Une seule commande : tout ce que le workflow appelle est dans le pack.

Pour la comptabilité française complète (plan comptable, FEC, liasse), conseillé : `claude plugin install paperasse --marketplace romainsimon/paperasse` ([romainsimon/paperasse](https://github.com/romainsimon/paperasse), 2 663 étoiles, MIT). Ses scripts appellent des services en ligne (Qonto, Stripe, Pennylane) : nous l'avons laissé à part plutôt que de l'embarquer sans l'avoir relu ligne à ligne. Client chez Qonto : le connecteur officiel https://mcp.qonto.com/mcp et [qonto/skills](https://github.com/qonto/skills) (12 étoiles, MIT).

## Lancer

Dans Claude Code : `/tenir-ses-finances:tenir-ses-finances`, ou décrire simplement le besoin.

## Les étapes

1. **Poser le cadre (une seule fois)** : Le cadre de l'entreprise : l'outil comptable ou les relevés disponibles, la banque, le cabinet comptable, la tolérance d'écart, le seuil de pièce manquante, la décision sur les pénalités de retard, l'horizon de la prévision.
2. **Rapprocher le mois et retrouver les factures manquantes** : Le mois rapproché : écritures non catégorisées ou non rapprochées, écarts avec les encaissements des processeurs de paiement, doublons suspects décidés, dépenses sans pièce, factures fournisseurs manquantes retrouvées, relancées ou reportées.
3. **Contrôler les factures fournisseurs avant paiement** : Les factures du mois dédoublonnées, lues, imputées et rapprochées du bon de commande, la liste « à payer » et la liste « bloquée » avec une question rédigée pour chaque blocage, un plan de paiement proposé et jamais exécuté.
4. **Relancer les impayés** : Les créances échues classées par tranche de retard, recoupées avec les paiements récents, un brouillon par client qui regroupe ses factures, la liste des appels à passer pour les retards de 45 jours et plus. Rien n'est envoyé.
5. **Prévoir la trésorerie** : Une prévision à 30, 60 et 90 jours avec des bandes d'incertitude, au plus cinq risques nommés, le solde d'ouverture établi et daté, et la liste des sources lues.
6. **Remettre le dossier du mois au cabinet comptable** : Le récit du mois en langage clair, le dossier de clôture (rapprochement, points ouverts, prévision) et le message d'envoi au cabinet, rédigé et montré. L'envoi est un geste de la personne.
7. **Préparer la TVA et la facture électronique** : La déclaration de TVA du mois ou du trimestre préparée case par case, les factures émises contrôlées (mentions obligatoires), le point sur la facture électronique (réception dès le 01/09/2026, émission des PME le 01/09/2027) et le calendrier des échéances des prochains mois.

## D'où viennent les compétences

Nos workflows (MIT) s'appuient sur des compétences publiques, embarquées sans modification avec leur licence et leur mention d'origine (`shared/NOTICE.md`, `shared/NOTICE-originskill.md`) :

- [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) (plugin small-business, 37 926 étoiles au 12/12/2026, Apache 2.0)
- [originlabs-app/origin-skill-install](https://github.com/originlabs-app/origin-skill-install) (OriginSkill, 3 étoiles au 12/12/2026, CC BY 4.0)

Le connecteur payant d'OriginSkill que ses fiches présentent n'est pas requis : chaque fiche marche sans lui. Il envoie à leur serveur les données saisies.
