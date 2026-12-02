# Passation — Lxx-X
**Statut proposé : REVIEW / BLOCKED.** Ne pas déclarer DONE soi-même.

## Identité
Tâche ; propriétaire ; profil demandé et effectivement observé si exposé ; branche/worktree ; commit de base ; commit livré ; versions des contrats ; jeu/runtime si utilisés ; sauvegarde de test.

## Résultat
Décrire ce qui a été effectivement développé, les choix importants et les chemins modifiés. Séparer les fonctions complètes, stubs autorisés et travaux non faits. Référencer les R-* couvertes.

## Tests et preuves
| Test | Commande ou capacité MCP réellement utilisée | Statut | Rapport / preuve |
|---|---|---|---|
| Txx-xx | À renseigner | NOT_RUN | À renseigner |

Ajouter métriques, unités et conditions froid/chaud, avec seed/config/commit. Un test prévu mais non exécuté reste NOT_RUN. Ne pas inclure de secrets ou dumps personnels.

Pour toute sortie spatiale, référencer les PNG et `manifest.json` produits suivant [la cartographie de recette](../docs/15-CARTOGRAPHIE-DE-RECETTE.md), avec leur chemin, hash, emprise, palette et l’oracle numérique associé. Une image seule ne vaut pas preuve de conformité.

## Deux revues avant intégration
Deux agents distincts de l’auteur et l’un de l’autre rendent successivement leur avis. Renseigner les avis réellement reçus ; une case vide n’est jamais un `ACCEPT`. Les deux validations doivent porter sur le même commit final. Toute modification impose leur revalidation explicite, ciblée sur le delta et ses impacts.

| Revue | Agent relecteur | Commit exact validé | Verdict | Rapport, preuves et limites |
|---|---|---|---|---|
| 1 — conformité et correction | À désigner | À renseigner | EN_ATTENTE | À renseigner |
| 2 — analyse indépendante et anticipation des consommateurs | À désigner | À renseigner | EN_ATTENTE | À renseigner |

## Contrats et impacts
Aucun changement / proposition précise. Lister consommateurs touchés, besoin de re-générer goldens ou modifier schéma/version. Ne pas présenter un changement silencieux de contrat comme une simple refactorisation.

## Risques et blocages
Cause, reproduction minimale, tests affectés et condition de reprise. Mentionner les outils indisponibles sans prétendre que la capacité a été validée autrement.

## Expertise et notification
Consultation/délégation experte éventuelle, périmètre exclusif, référence livrée et intégration par le responsable du lot. Notification compacte : `Tâche | Événement | Référence du code | Résultat ou blocage | Preuves | Décision attendue`.

## Reprise exacte
Dernier état vérifié, fichiers non committés, processus éventuellement actifs, verrou MCP et prochaine action limitée. Résumé à transmettre à l’orchestrateur : quelques paragraphes, pas tous les logs.
