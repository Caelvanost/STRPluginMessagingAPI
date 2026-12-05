# Passation — inventory-service

Snapshot : 2026-12-06.

## Situation immédiate

Vous êtes sur la branche de développement Inventory Bridge. Avant cette restructuration documentaire, son head était 4e5586f1df04c7e4cc13ab5ef90e0c9ded66786b et sa version 0.11.6. Elle était 161 commits devant main et 0 derrière.

main reste la baseline 0.10.1 validée. Ne fusionnez pas inventory-service vers main avant validation runtime.

## Première action sur une nouvelle machine

~~~powershell
git branch --show-current
git status --short --branch
git log -5 --oneline
~~~

Puis lire :
1. ../AGENTS.md
2. STATUS.md
3. INVENTORY-BRIDGE.md
4. TESTING.md
5. KNOWN_ISSUES.md
6. ARCHITECTURE.md

Le git status local du PC utilisateur n'était pas accessible lors de cette consolidation : préserver tout changement non commité.

## Travail interrompu / dernier sujet

Le développement récent portait sur TradeTogether et la fidélité des instances d'inventaire.

Progression connue :
- objets standards : chemin de transfert établi ;
- objets ExtraData/tempered : correctifs jusqu'en 0.11.3 ;
- noms personnalisés : correctifs successifs 0.11.4, 0.11.5 et 0.11.6 ;
- 0.11.6 sérialise le nom rendu par GetDisplayName(object), limité à customNameLength ;
- receiver : ExtraTextDisplayData::SetName().

Le symptôme utilisateur précédant ce dernier correctif était : transfert effectué, mais nom perdant sa majuscule et message d'erreur après l'échange. **Ne pas considérer ce symptôme résolu définitivement sans nouveau test 0.11.6.**

## Ce qu'il faut tester maintenant

Sur deux clients :
1. objet standard P1 -> P2 ;
2. objet standard P2 -> P1 ;
3. objet amélioré/tempered ;
4. objet renommé avec casse visible exacte ;
5. vérifier absence de message d'erreur après succès ;
6. vérifier que l'instance source a réellement disparu ;
7. vérifier qu'une seule instance cible existe ;
8. si possible ownership/rank/CannotWear ;
9. reconnexion/session cleanup ;
10. duplicate COMMIT/idempotence si reproductible.

Conserver les logs P1/P2 et mettre STATUS, TESTING, KNOWN_ISSUES et CHANGELOG à jour après le résultat.

## Risques à ne pas réintroduire

- rollback automatique après COMMIT potentiellement appliqué : duplication ;
- retrait d'un stack équivalent au lieu de l'ExtraDataList exact : mauvaise instance ;
- reconstruction custom name par un chemin différent de SetName() : casse/matching ;
- perte silencieuse de metadata : refuser plutôt que dégrader ;
- mutation de l'inventaire d'un autre owner directement : incompatible avec le modèle STR stock ;
- utilisation d'un proxy FormID local comme identité réseau.

## Infrastructure à nettoyer après le test

- CI package/artifact encore 0.11.3 ;
- vcpkg.json encore 0.10.1 ;
- vérifier toutes les métadonnées 0.11.6 avant publication ;
- main CI a séparément un bug de quoting runtime ; ne pas confondre avec inventory-service.

## Informations manquantes

- statut non commité du clone Windows ;
- résultats d'un éventuel test 0.11.6 effectué hors historique disponible ;
- décision sur la licence ;
- disponibilité d'un environnement 1.7.104.

Si elles deviennent disponibles, les versionner dans la documentation au lieu de les laisser uniquement dans une conversation.
