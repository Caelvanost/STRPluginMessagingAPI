# État actuel du projet

Snapshot documentaire : 2026-12-06.

## Branche documentée

Branche : main.  
Head avant cette restructuration documentaire : 44f8519a83aa4e905bb2eee735c64c263103af75.  
Version runtime/code : STRPM 0.10.1.

Une branche de développement séparée, inventory-service, était au même audit à 4e5586f1df04c7e4cc13ab5ef90e0c9ded66786b, soit 161 commits devant main et 0 derrière, avec STRPM 0.11.6 expérimental.

## Fonctionnel et validé

- Messaging Interface v2 et transport STR chat tunnel.
- Relay serveur v4 / 0.4.0 avec identité sender authentifiée.
- ProxyResolver v1 et heartbeat strpm.identity.v1.
- Receive pipeline hors VEH dynamique.
- Suppression des enveloppes STRPM du chat.
- FOMOD multi-runtime 1.6.1170 / 1.7.104.
- Baseline 0.10.1 validée en runtime à deux clients sur Skyrim 1.6.1170 + SKSE 2.2.8 + STR 1.8.4.

## Implémenté mais à vérifier

- Profil Skyrim 1.7.104 + SKSE 2.3.1 + STR 1.8.4 : code et package existent, validation runtime à deux clients non prouvée.
- TargetKind::kHost : présent dans l'ABI, sémantique finale à compléter.
- getLocalConnectionID : présent dans l'ABI ; la découverte directe de l'ID local STR reste citée comme travail restant dans le README historique.
- Compatibilité Wine/Proton : issue externe avec patches 1.8.0, non validée contre la cible actuelle 1.8.4.

## Travail en cours sur une autre branche

inventory-service / 0.11.6 ajoute Inventory Interface v2 et le service d'inventaire partagé. L'implémentation est source-auditée et compile-testée ; aucun document disponible ne permet de la déclarer runtime-validée à deux clients.

Dernier correctif connu : sérialisation des noms custom via ExtraDataList::GetDisplayName(object) avec customNameLength.

## CI / build

Main : le dernier workflow observé au head 44f8519a a échoué avant compilation. Cause confirmée : argument PowerShell non cité ; CMake reçoit STRPM_SKYRIM_RUNTIME='1' et .6.1170 comme chemin supplémentaire.

inventory-service : le workflow de head 4e5586f a réussi. Le workflow cite correctement les valeurs runtime et configure vcpkg/CommonLibSSE. Toutefois son étape de packaging nomme encore l'archive 0.11.3 alors que le code est 0.11.6.

## Blocages et risques

- CI main rouge pour une raison de quoting, donc pas de preuve CI courante sur ce head.
- 1.7.104 non runtime-validé.
- Inventory Bridge non runtime-validé.
- Versioning de package inventory-service incohérent.
- Absence de LICENSE racine alors que le manifest du relay déclare MIT.
- Issues ouvertes : Wine/Proton, demande 1.7.99, clarification de permission/licence.

## Modifications locales

Non vérifiables depuis l'environnement de cette session : l'accès disponible porte sur GitHub, pas sur le clone Windows de l'utilisateur ni sur un git status local. Tout nouvel agent doit vérifier l'état local avant pull/switch/reset.

## Prochaines actions recommandées

1. Corriger le quoting du workflow main sans autre refactor et relancer la CI.
2. Continuer inventory-service uniquement après git status local et lire INVENTORY-BRIDGE.md.
3. Exécuter le test deux-clients Inventory Bridge 0.11.6.
4. Aligner les métadonnées de version inventory-service si la branche est destinée à publication.
5. Exécuter la matrice 1.7.104.
6. Décider explicitement la licence du dépôt.
