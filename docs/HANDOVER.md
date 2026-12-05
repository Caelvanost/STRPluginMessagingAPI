# Passation

Snapshot : 2026-12-06.

## À lire en premier

1. ../AGENTS.md
2. STATUS.md
3. ce document
4. ARCHITECTURE.md
5. KNOWN_ISSUES.md
6. DECISIONS.md

## Situation en une phrase

main est la baseline STRPM 0.10.1 validée sur Skyrim 1.6.1170 + SKSE 2.2.8 + STR 1.8.4 ; inventory-service est une branche expérimentale 0.11.6, 161 commits devant main au snapshot, avec un Inventory Bridge compilé mais encore non validé à deux clients.

## Avant toute reprise

Sur le clone local :

~~~powershell
git branch --show-current
git status --short --branch
git log -5 --oneline
~~~

L'environnement qui a produit ce document n'avait pas accès au git status du clone Windows. Ne supposez donc jamais que le répertoire utilisateur est propre.

## Si la tâche concerne la baseline STRPM

Travailler depuis main, sauf instruction contraire. Les points ouverts les plus immédiats sont :
- CI main cassée par quoting de STRPM_SKYRIM_RUNTIME ;
- validation runtime 1.7.104 ;
- sémantique Host ;
- reporting direct du local ConnectionID ;
- clarification licence.

Le bug CI est déjà corrigé par l'exemple de syntaxe présent dans inventory-service : citer la définition runtime entière sous PowerShell.

## Si la tâche concerne TradeTogether / inventaires

Ne réimplémentez pas le service sur main. Examiner inventory-service et son docs/INVENTORY-BRIDGE.md.

État connu au head 4e5586f :
- STRPM 0.11.6 ;
- Inventory Interface v2 ;
- snapshots portables STR GameId ;
- metadata étendues ;
- protocole PREPARE/READY/COMMIT/APPLIED ;
- correctifs successifs des items tempérés et noms personnalisés ;
- CI de head verte ;
- validation runtime Inventory Bridge encore pending.

Le dernier problème travaillé était la fidélité des objets renommés : 0.11.6 sérialise le nom rendu par ExtraDataList::GetDisplayName(object) et le tronque à customNameLength ; le receiver utilise SetName(). Tester avant tout nouveau refactor.

## Précautions

- Ne pas transmettre de FormID 0xFF local comme identité.
- Ne pas remettre du travail lourd dans le VEH.
- Ne pas utiliser ProcessLists/name matching comme chemin principal pour un player.
- Ne pas réintroduire un UDP dédié consumer.
- Ne pas copier les channels chaos.* depuis MIGRATION_NOTES.md.
- Ne pas supprimer les anciennes sources de chat suppression simplement parce qu'elles semblent inutilisées ; valider d'abord.
- Ne pas merge inventory-service sur main avant test runtime.
- Ne pas ajouter LICENSE sans décision propriétaire.

## Contradictions déjà connues

- main README/code : 0.10.1 ; inventory-service : 0.11.6. Ce n'est pas une erreur : ce sont deux branches de maturité différente.
- main CI : échec de quoting ; inventory-service CI : quoting corrigé.
- inventory-service code 0.11.6 mais CI package nommé 0.11.3 et vcpkg.json 0.10.1.
- INI main mentionne encore STR 1.8.0/relay v3 dans ses commentaires alors que la cible est 1.8.4/v4.
- relay manifest indique MIT mais dépôt sans LICENSE.

## Prochaines actions concrètes

Ordre recommandé :
1. préserver et inspecter tout changement local ;
2. choisir explicitement main ou inventory-service selon la tâche ;
3. corriger le CI main si le travail porte sur l'infrastructure ;
4. pour Inventory Bridge, construire un package test 0.11.6 puis exécuter la matrice deux-clients de TESTING.md ;
5. aligner les versions de packaging inventory-service seulement après la validation/décision de release ;
6. tester le profil 1.7.104 ;
7. traiter la décision de licence.

## Informations potentiellement manquantes

- changements non commités présents sur le PC de développement ;
- éventuelle mémoire locale Codex non exposée à cette session ;
- résultats de tests effectués hors conversations/historique Git ;
- décision juridique explicite sur la licence ;
- disponibilité actuelle d'un environnement 1.7.104.

Si une de ces informations devient disponible, la consigner dans STATUS.md/MEMORY.md plutôt que de la laisser uniquement dans une conversation.
