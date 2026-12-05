# État actuel du projet

Snapshot documentaire : 2026-12-06.

## Branche documentée

Branche : inventory-service.  
Head avant cette restructuration documentaire : 4e5586f1df04c7e4cc13ab5ef90e0c9ded66786b.  
Version runtime/code : STRPM 0.11.6.

Au snapshot, inventory-service est 161 commits devant main et 0 derrière. La branche main reste la baseline 0.10.1 de référence.

## Baseline héritée validée

Le socle messaging/ProxyResolver 0.10.1 est runtime-validé sur :
- Skyrim 1.6.1170 ;
- SKSE 2.2.8 ;
- STR 1.8.4 ;
- deux clients connectés.

Sont validés pour cette baseline : send/receive, ProxyResolver, heartbeat d'identité relay v4 et suppression du chat technique.

## Inventory Bridge 0.11.6

Implémenté :
- Inventory Interface v2 ;
- snapshots d'inventaire portables ;
- STR GameId et mod table serveur authentifiée ;
- PREPARE/READY/COMMIT/APPLIED ;
- metadata charge/enchant/temper/poison/soul ;
- custom name ;
- ownership/rank ;
- CannotWear ;
- exact-instance removal ;
- reconstruction des extra data via les chemins STR/Skyrim.

Restrictions documentées :
- base forms temporaires ;
- items équipés/worn ;
- quest items ;
- poisons temporaires ;
- custom enchantments >32 effets.

**État de validation : source-audité et compile-testé ; validation runtime deux clients encore pending.**

## Dernier correctif

0.11.6 modifie la sérialisation des noms personnalisés : ExtraDataList::GetDisplayName(object), tronqué à customNameLength ; réception via SetName().

Ce correctif fait suite aux problèmes de casse et de vérification des objets renommés observés pendant les essais TradeTogether. Il n'existe pas encore de preuve documentée d'un test multiplayer final après 0.11.6.

## CI / build

Workflow head 4e5586f : succès observé (run 41333668289).

Cependant :
- workflow archive/artifact encore nommé 0.11.3 ;
- vcpkg.json conserve version-string 0.10.1 ;
- code, CMake, build-vortex, FOMOD et SKSE metadata sont 0.11.6.

Cette incohérence bloque une publication propre mais pas le build local 0.11.6.

## Profil 1.7.104

Skyrim 1.7.104 + SKSE 2.3.1 + STR 1.8.4 reste à runtime-valider. Ne pas déduire du CI compile que ce profil a été testé en jeu.

## Modifications locales

Non vérifiables depuis l'environnement de cette session : l'accès disponible porte sur GitHub, pas sur le clone Windows de l'utilisateur ni sur une mémoire locale Codex privée. Vérifier git status avant toute reprise.

## Blocages actuels

1. Test runtime à deux clients de l'Inventory Bridge 0.11.6.
2. Cohérence des versions de packaging CI/vcpkg.
3. Validation 1.7.104.
4. Licence de dépôt non clarifiée.
5. Issues Wine/Proton et 1.7.99 non résolues.

## Prochaine action recommandée

Construire le package de test 0.11.6 depuis inventory-service, l'installer sur les deux clients et exécuter la matrice Inventory de TESTING.md avant toute nouvelle refactorisation ou merge vers main.
