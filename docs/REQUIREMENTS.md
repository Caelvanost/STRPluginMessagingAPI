# Exigences

Les exigences décrivent le comportement attendu. Elles peuvent être plus strictes que l'état actuel ; toute divergence est signalée dans STATUS.md ou KNOWN_ISSUES.md.

## Messagerie

### MSG-001 — API partagée
STRPM doit offrir aux mods consommateurs une interface de canaux versionnée sans leur imposer les détails internes de STR.

### MSG-002 — Payload
L'ABI publique actuelle accepte au maximum 24 KiB par message et des channels jusqu'à 96 caractères.

### MSG-003 — Routage
Le système doit prendre en charge au minimum AllPlayers et Player ciblé par ConnectionID. Server existe. Host doit rester documenté comme incomplet tant que sa sémantique n'est pas finalisée.

### MSG-004 — Flags
Reliable, Ordered et AllowLoopback font partie du contrat public. Leur interprétation côté bridge/relay ne doit pas changer silencieusement.

## Identité et ProxyResolver

### ID-001 — Sender authentifié
Le client ne doit pas pouvoir s'auto-déclarer comme un autre ConnectionID/PlayerId. Le relay obtient l'identité depuis PlayerManager côté serveur.

### ID-002 — Mapping autoritatif
ProxyResolver doit exposer ConnectionID -> proxy FormID local lorsque le mapping est connu.

### ID-003 — Join d'identité
Le mapping repose sur ConnectionID -> PlayerId -> FormID local.

### ID-004 — FormID local
Un proxy FormID dynamique ne doit jamais être utilisé comme identifiant portable inter-client.

### ID-005 — Cycle de vie
Les listeners doivent recevoir Added, Updated, Removed et Cleared ; un listener tardif doit obtenir le snapshot existant selon l'implémentation actuelle.

## Transport STR

### STR-001 — Production sans UDP dédié
Les packages normaux doivent utiliser le bridge STR et compiler le backend UDP OFF.

### STR-002 — Encapsulation
Les opcodes, signatures, anchors, RTTI, adresses et hooks STR restent dans le bridge.

### STR-003 — Chat technique invisible
Les enveloppes STRPM ne doivent pas apparaître dans l'UI de chat.

### STR-004 — Chat normal préservé
Le chat utilisateur non STRPM doit être transmis et affiché normalement.

### STR-005 — Relay requis
Le serveur hôte doit charger le relay compatible. Pour la baseline actuelle : v4 / 0.4.0.

## Threading et sûreté

### THR-001 — VEH borné
Le chemin OnConsume/VEH ne doit pas faire de parsing dynamique, allocation conteneur complexe, lock lourd, callback consumer ou logging massif.

### THR-002 — Backpressure sûre
Si la capture fixe est saturée, le système ne doit pas supprimer silencieusement un packet non capturé.

### THR-003 — Mutations Skyrim
Les callbacks STRPM/ProxyResolver ne garantissent pas le game thread. Les consumers doivent planifier les mutations Skyrim.

## Compatibilité

### COMP-001 — Skyrim 1.6.1170
Le package 0.10.1 doit inclure une variante compatible SKSE 2.2.8 et STR 1.8.4. Ce profil est runtime-validé.

### COMP-002 — Skyrim 1.7.104
Le package doit inclure une variante prévue pour SKSE 2.3.1 et STR 1.8.4. Tant que le test à deux clients n'est pas fait, la documentation doit dire validation pending.

### COMP-003 — Version STR
La cible actuelle est STR 1.8.4 avec opcodes chat 37/35 et TransportService::Send(..., kReliable=0).

### COMP-004 — Version unique
Les variantes runtime d'un même package portent le même numéro STRPM.

## Packaging

### PKG-001 — FOMOD unique
Le ZIP public doit proposer Client + Server, Client Only ou Server Files Only, puis le runtime client si applicable.

### PKG-002 — Diagnostic séparé
STRPluginMessagingDiagnostic.dll est autorisé dans le package -test mais doit être absent du package public normal.

### PKG-003 — Relay serveur
Les fichiers du relay doivent être installables sous SkyrimTogetherReborn/resources/strpm-chat-relay.

## Conventions de channels

### CH-001
Un channel doit être stable et neutre, sans pseudonyme personnel.

### CH-002
Les channels réservés STRPM doivent être namespaceés strpm.* et versionnés lorsque le payload/ABI change.

## Inventory Bridge — exigences expérimentales sur inventory-service

### INV-001 — Séparation des responsabilités
STRPM gère représentation portable, mapping GameId et mutations owner-local ; le consumer gère UI et politique de trade.

### INV-002 — Transaction owner-to-owner
Le transfert suit PREPARE/READY/COMMIT/APPLIED.

### INV-003 — Idempotence
Un COMMIT dupliqué ne doit pas appliquer deux fois l'objet.

### INV-004 — Pas de rollback aveugle après COMMIT
Après envoi réussi du COMMIT, un ACK absent ne doit pas provoquer une ré-addition automatique côté sender.

### INV-005 — Métadonnées v2
Le service expérimental doit préserver les metadata officiellement prises en charge : charge, enchantement, temper/health, poison, soul, custom name, ownership/rank, CannotWear et flags documentés.

### INV-006 — Restrictions
Tant qu'elles ne sont pas validées, refuser plutôt que dégrader silencieusement : base forms temporaires, items équipés/worn, quest items, poisons temporaires, enchantements custom >32 effets.

### INV-007 — Gate de release
Compile-test/source audit ne suffit pas ; validation à deux clients obligatoire avant de présenter Inventory Bridge comme stable.

## Comportements explicitement refusés

- réseau UDP propre à chaque consumer comme fallback normal ;
- identité cross-client fondée sur un FormID local ;
- matching de nom comme mécanisme principal à la place de ProxyResolver ;
- modifications Skyrim directes depuis un callback thread arbitraire ;
- publication d'une fonctionnalité non testée comme validée ;
- channel contenant un pseudonyme personnel.
