# Roadmap

Les tâches sont séparées entre demandes/objectifs déjà établis et suggestions de maintenance. Une suggestion n'est pas une exigence approuvée.

## Court terme — objectifs établis

### P0 — Valider STRPM 0.10.1 sur Skyrim 1.7.104

- Profil : Skyrim 1.7.104 + SKSE 2.3.1 + STR 1.8.4.
- Vérifier deux clients connectés.
- Critères : send/receive bidirectionnel, ProxyResolver dans les deux sens, heartbeat avant trafic consumer, paquets STRPM invisibles dans le chat, chat normal intact, absence de crash lié à STRPM.
- Dépendance : environnement 1.7.104 disponible.

### P0 — Valider Inventory Bridge 0.11.6 avant toute promotion

- Branche : inventory-service.
- Test à deux clients de snapshots et transferts.
- Couvrir au minimum objet standard, objet amélioré/tempered, objet renommé, métadonnées ownership/rank/CannotWear lorsque des fixtures sont disponibles.
- Vérifier les chemins d'échec et l'idempotence de COMMIT.
- Critère de sortie : pas de duplication/perte, état Complete cohérent sur les deux peers, inventaires finaux corrects.
- Ne pas marquer release-ready avant preuve de runtime.

### P1 — Finaliser getLocalConnectionID

Le header public expose getLocalConnectionID, mais la découverte/rapport direct de l'ID STR local reste un point de travail historique. Vérifier l'implémentation réelle avant de modifier l'ABI.

### P1 — Définir complètement TargetKind::kHost

Documenter et implémenter une sémantique non ambiguë, puis ajouter des tests relay/bridge.

### P1 — Poursuivre la migration des consumers

Les consumers doivent utiliser la messagerie STRPM et ProxyResolver plutôt qu'un réseau dédié ou des heuristiques d'identité.

## Moyen terme — objectifs reportés

- Runtime-tester Skyrim 1.6.1179 si ce profil redevient officiellement ciblé. Attention : le package 0.10.1 courant ne propose que 1.6.1170 et 1.7.104.
- Évaluer la compatibilité Wine/Proton à partir de l'issue #1 contre la codebase STR 1.8.4 actuelle, sans copier aveuglément des patches 1.8.0.
- Supprimer les anciennes implémentations STRPMChatUiSuppress seulement après validation de non-régression et décision explicite.
- Étendre Inventory Bridge uniquement après validation des restrictions actuelles.

## Suggestions de maintenance

### S1 — Corriger le workflow main

Le workflow main échoue à la configuration parce que PowerShell découpe -DSTRPM_SKYRIM_RUNTIME=1.6.1170. Reprendre le quoting déjà présent dans inventory-service.

### S2 — Synchroniser les versions de inventory-service

Le code est 0.11.6, mais le workflow package encore 0.11.3 et vcpkg.json conserve 0.10.1. Décider quelle source fait autorité et aligner package, manifest et métadonnées avant release.

### S3 — Clarifier la licence

Répondre à l'issue #4 et ajouter un LICENSE seulement après décision explicite du propriétaire.

### S4 — Ajouter des contrôles de cohérence automatisés

Idées :
- vérifier que CMake project VERSION, SKSE metadata, FOMOD, script build et nom d'artefact concordent ;
- valider XML FOMOD ;
- vérifier les liens Markdown ;
- détecter les versions périmées dans les docs de statut.

## Fonctionnalités abandonnées / non prioritaires

- Transport UDP dédié par consumer : abandonné.
- Channels préfixés par un pseudonyme personnel : abandonné.
- Résolution principale par nom/ProcessLists à la place de ProxyResolver : rejetée comme architecture cible.
