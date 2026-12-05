# Registre des décisions

Les entrées sont conservées même lorsqu'elles sont remplacées. Lorsque la justification historique exacte n'est pas connue, elle est signalée au lieu d'être inventée.

## ADR-001 — API de transport partagée

- Date : 2026-08, date exacte non reconstituée.
- Statut : acceptée.
- Contexte : plusieurs mods STR maintenaient ou envisageaient des transports propres.
- Problème : duplication de découverte réseau, peers, relay et maintenance.
- Décision : centraliser la messagerie dans STRPluginMessagingAPI.
- Justification : mutualiser le transport et permettre aux consommateurs de se concentrer sur leur domaine.
- Alternatives : UDP par mod ; maintien de transports indépendants.
- Conséquences : l'API devient une dépendance partagée et doit rester stable.
- Références : README historique, docs/MIGRATION_NOTES.md (historique).

## ADR-002 — Transport de production à travers STR

- Date : 2026-08.
- Statut : acceptée ; remplace la stratégie UDP comme cible de production.
- Décision : utiliser la connexion officielle STR via le tunnel chat + relay serveur.
- Alternatives : sockets UDP dédiés, port partagé autonome.
- Conséquences : le backend UDP peut rester dans le source pour l'historique/diagnostic, mais les packages normaux le compilent OFF.
- Références : CMakeLists.txt, docs/OFFICIAL_STR_CHAT_TUNNEL.md.

## ADR-003 — Channels neutres et stables

- Date : décision utilisateur antérieure à cette consolidation.
- Statut : acceptée.
- Décision : les channels ne contiennent pas de pseudonyme personnel.
- Alternatives rejetées : préfixes historiques chaos.*.
- Conséquences : MIGRATION_NOTES.md est historique et ne doit pas être copié tel quel.
- Références : strpm.identity.v1 ; strpm.inventory.v2 sur inventory-service.

## ADR-004 — Isolation des internes STR dans le bridge

- Date : 2026-08, consolidée ensuite.
- Statut : acceptée.
- Décision : opcodes, signatures, RTTI, scanning et hooks restent dans STRPluginMessagingBridge.dll.
- Justification : une mise à jour STR doit imposer une adaptation du bridge, pas de chaque consumer.
- Références : src/STRPluginMessagingBridge*.cpp, src/STRPMSTRCompatibility.h.

## ADR-005 — ProxyResolver comme autorité de résolution

- Date : 2026-08-18.
- Statut : acceptée.
- Décision : exposer ConnectionID -> ProxyFormID via ProxyResolver v1.
- Alternatives : ProcessLists, matching de noms, cache de FormID deviné.
- Conséquences : les consumers ne doivent pas scanner Skyrim comme chemin principal lorsque ProxyResolver fonctionne.
- Références : commits 6923436c, 83bae3e7, d84837a6 ; src/STRPMProxyResolverRuntime.h.

## ADR-006 — Ne jamais transporter le proxy FormID local comme identité

- Date : 2026-08.
- Statut : acceptée.
- Décision : joindre ConnectionID -> PlayerId -> FormID local.
- Justification : les FormID dynamiques de proxy ne sont pas stables entre clients.
- Références : src/STRPMProxyResolverBridge.h, relay Lua.

## ADR-007 — Aucun parsing dynamique lourd dans le VEH

- Date : 2026-08-21.
- Statut : acceptée.
- Contexte : freeze receiver mis en évidence avec TradeTogether.
- Décision : capture bornée dans 64 slots de 16 KiB, parsing sur thread dispatcher.
- Alternatives : déporter seulement le callback final, comme v0.8.3.
- Conséquences : toute régression qui remet allocations/mutex/callbacks dans OnConsume/VEH est interdite sans justification exceptionnelle.
- Références : commits b3cbc30c, 0e6c0882 ; src/STRPluginMessagingBridgeReceive.cpp.

## ADR-008 — Heartbeat d'identité authentifié relay v4

- Date : finalisé en v0.9.3, 2026-09-11.
- Statut : acceptée.
- Problème : cold start ProxyResolver et dépendance à l'ordre des handlers.
- Décision : channel réservé strpm.identity.v1 ; le serveur remplace son payload par le PlayerId authentifié et ajoute le ConnectionID authentifié.
- Alternatives : observer uniquement les métadonnées brutes OnConsume ; utiliser les noms.
- Conséquences : relay v4 / 0.4.0 requis pour le comportement validé.
- Références : commit 62143fd4 ; main.lua.

## ADR-009 — Package FOMOD multi-runtime unique

- Date : 2026-10-28.
- Statut : acceptée.
- Décision : un ZIP et un numéro STRPM communs, avec choix Skyrim 1.6.1170 ou 1.7.104 dans le FOMOD.
- Justification : éviter deux distributions divergentes d'une même version.
- Références : commits c895cdc2, fdb3b66a, 25f9aa75 ; build-vortex.ps1 ; docs/FOMOD.md.

## ADR-010 — 1.6.1170 est la baseline runtime validée

- Date : 2026-10-28.
- Statut : acceptée comme état de validation, pas comme abandon de 1.7.104.
- Décision : 1.6.1170 + SKSE 2.2.8 + STR 1.8.4 est le profil validé de 0.10.1 ; 1.7.104 + SKSE 2.3.1 reste à valider.
- Références : README historique ; commit 46f3547d.

## ADR-011 — Inventory Bridge isolé sur inventory-service jusqu'à validation

- Date : 2026-10/11, date de décision exacte non retrouvée.
- Statut : acceptée de fait dans l'organisation Git ; validation de release encore en attente.
- Décision : développer Inventory Interface v2 sur inventory-service et ne pas le présenter comme baseline main.
- Conséquences : un build/CI vert ne suffit pas pour le merge/release ; test à deux clients requis.
- Références : branch inventory-service ; docs/INVENTORY-BRIDGE.md sur cette branche.

## ADR-012 — Stratégie de transfert Inventory owner-to-owner

- Date : 2026-11, inventory-service.
- Statut : acceptée dans la branche expérimentale.
- Décision : PREPARE -> READY -> retrait owner local -> COMMIT -> apply owner distant -> APPLIED.
- Justification : le serveur STR stock refuse qu'un client mute directement l'inventaire d'un autre acteur possédé.
- Conséquence critique : après émission de COMMIT, ne pas ré-ajouter automatiquement l'objet sur ACK manquant, afin d'éviter une duplication.
- Références : docs/INVENTORY-BRIDGE.md.

## ADR-013 — Licence du dépôt

- Date : 2026-12-06.
- Statut : proposée / décision propriétaire requise.
- Contexte : le manifest du relay indique MIT ; aucun LICENSE racine n'existe ; issue GitHub #4 demande une clarification.
- Décision actuelle : ne pas ajouter de licence par supposition.
- Conséquences : le statut légal de réutilisation du dépôt reste ambigu tant que le propriétaire n'a pas statué.
