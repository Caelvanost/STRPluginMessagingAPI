# Architecture technique

## Vue d'ensemble

~~~mermaid
flowchart TD
    C[Mod SKSE consommateur] --> API[STRPluginMessagingAPI.dll]
    C --> PR[ProxyResolver API]
    API --> T[TransportInterface]
    T --> B[STRPluginMessagingBridge.dll]
    B --> STR[Skyrim Together Reborn 1.8.4]
    STR --> R[strpm-chat-relay v4]
    R --> S[Serveur STR officiel]
    S --> R2[Relay vers les autres ConnectionID]
    R2 --> STR2[STR client distant]
~~~

Le découpage est intentionnel : l'API publique reste stable et le bridge absorbe les détails version-spécifiques de STR.

## Arborescence et responsabilités

### include/STRPluginMessagingAPI/STRPluginMessagingAPI.h

ABI publique.

Versions actuelles sur main :
- Messaging Interface v2 ;
- Diagnostics Interface v2 ;
- Transport Interface v1, principalement interne ;
- ProxyResolver Interface v1 ;
- payload max 24 KiB ;
- channel max 96 caractères.

Types centraux : ConnectionID, Target, Sender, Message, ListenerHandle, ProxyFormID, ProxyMappingEvent.

### src/STRPluginMessagingAPIRuntime.cpp

Implémente le broker runtime dans STRPluginMessagingAPI.dll :
- enregistrement des channels ;
- routage des messages ;
- diagnostics ;
- chargement du transport bridge ;
- code backend UDP historique derrière STRPM_ENABLE_UDP_BACKEND.

Exports principaux :
- STR_QueryPluginMessagingInterface ;
- STR_QueryPluginMessagingDiagnostics.

### src/STRPluginMessagingAPI.cpp

Helpers côté consommateur : LoadFromModule, LoadDiagnosticsFromModule, LoadTransportFromModule, LoadProxyResolverFromModule, ResultToString.

### src/STRPluginMessagingBridge.cpp

Couche send version-spécifique :
- résolution native de TransportService::Send ;
- capture de l'instance TransportService ;
- BuildEnvelopes ;
- SendEnvelopeThroughSTR ;
- bootstrap du send/receive ;
- export STRPM_QueryTransportInterface.

La génération MSVC dans CMake transforme une partie du resolver en version guarded utilisant ReadProcessMemory pour éviter de scanner directement certaines régions remappées par STR.

### src/STRPluginMessagingBridgeReceive.cpp

Couche receive :
- résolution de TransportService::OnConsume ;
- interception des paquets chat STRPM ;
- capture bornée dans une file préallouée ;
- dispatch du parsing sur un thread séparé.

Constantes significatives :
- kMaxCapturedPacketBytes = 16 KiB ;
- kCaptureQueueCapacity = 64.

Si la file fixe est saturée, le paquet n'est pas supprimé : STR est autorisé à le traiter plutôt que de perdre silencieusement les données.

### src/STRPluginMessagingBridgeSKSE.cpp

Entrée SKSE du bridge. Démarre :
- STRPMChatUiSuppressBootstrap ;
- STRPMProxyResolverBootstrapV2 ;
- STRPMProxyResolverTrace ;
- worker du heartbeat d'identité.

Le listener du channel strpm.identity.v1 parse le PlayerId authentifié injecté par le relay et appelle ObserveSender.

### ProxyResolver

src/STRPMProxyResolverRuntime.h contient le registre public ConnectionID -> ProxyFormID et ses listeners.

src/STRPMProxyResolverBridge.h observe les événements natifs STR, maintient :
- PlayerId -> local FormID ;
- ConnectionID -> PlayerId.

Puis il publie le mapping résolu dans le runtime.

src/STRPMProxyResolverBootstrapV2.h et src/STRPMProxyResolverTrace.h assurent la découverte/hook des fonctions lifecycle STR.

~~~mermaid
flowchart LR
    E[Envelope relay] --> C[ConnectionID authentifié]
    E --> P[PlayerId authentifié]
    L[Lifecycle STR local] --> P2[PlayerId local observé]
    L --> F[proxy FormID local]
    P --> J{join}
    P2 --> J
    C --> J
    F --> J
    J --> M[ConnectionID -> FormID]
~~~

### Chat suppression

STRPMChatUiSuppressBootstrap.h utilise l'implémentation V3. Les fichiers STRPMChatUiSuppress.h et V2.h sont conservés comme implémentations expérimentales/anciennes ; leur suppression est reportée jusqu'à une validation de non-régression.

### Serveur relay

extras/str-server-resources/strpm-chat-relay/main.lua :
- reçoit les messages chat STR ;
- ignore le chat normal ;
- valide les enveloppes STRPM|v2| ;
- authentifie le sender à partir de PlayerManager ;
- injecte ConnectionID, PlayerId, username et tick serveur ;
- transforme le heartbeat d'identité en payload PlayerId ;
- route vers all, id:<ConnectionID> ou server.

Le relay est version 0.4.0 / v4.

## Flux d'émission

~~~mermaid
sequenceDiagram
    participant M as Mod consommateur
    participant A as API.dll
    participant B as Bridge.dll
    participant T as STR TransportService
    participant S as Relay serveur

    M->>A: send(channel, target, payload, flags)
    A->>B: TransportInterface::send
    B->>B: BuildEnvelopes STRPM|v2|
    B->>T: SendChatMessageRequest
    T->>S: chat technique
    S->>S: validate + metadata authentifiées
    S-->>T: NotifyChatMessageBroadcast
~~~

Les messages peuvent être fragmentés en plusieurs enveloppes chat. Le relay ne doit jamais faire confiance à un ConnectionID fourni par le client pour l'identité du sender.

## Flux de réception et threading

~~~mermaid
flowchart TD
    OC[TransportService::OnConsume / VEH] --> Q[Copie bornée vers slot fixe]
    Q --> X[Préfixe STRPM local + suppression]
    X --> RT[Retour immédiat au code STR]
    Q --> D[Thread capture dispatcher]
    D --> P[Decode chat + fragments + hex]
    P --> F[Completed-message FIFO]
    F --> CB[Callback consommateur]
    CB --> GT[SKSE task / game thread pour mutations Skyrim]
~~~

Règle critique : ne jamais remettre de travail dynamique complexe dans le VEH.

## Protocole public

Préfixe wire : STRPM|v2|.

Champs principaux produits par le bridge : msg, seq, channel, target, flags, part, parts, payload. Le serveur ajoute les métadonnées sender authentifiées.

TargetKind public contient Server, Host, Player et AllPlayers. La sémantique Host reste incomplètement finalisée ; voir ROADMAP.md.

## Cycle de vie

1. SKSE charge API.dll puis Bridge.dll.
2. API démarre son broker et charge le transport.
3. Bridge résout les chemins send/receive de STR.
4. Les bootstraps chat suppression et ProxyResolver s'arment.
5. Quand STR est connecté, le worker envoie périodiquement strpm.identity.v1.
6. Le relay authentifie l'identité.
7. Les mappings ProxyResolver apparaissent quand le PlayerId et le proxy local sont tous deux connus.
8. À la déconnexion, les mappings sont vidés.

## Compatibilité et profils runtime

src/STRPMSKSERuntimeProfile.h sélectionne à la compilation :
- STRPM_RUNTIME_1_6_1170 ;
- STRPM_RUNTIME_1_7_104.

src/STRPMSTRCompatibility.h centralise actuellement la cible STR 1.8.4, les opcodes 37/35 et kReliablePacketFlag=0.

Le package FOMOD contient deux paires de DLL compilées depuis la même source et partage l'INI et le relay.

## Persistance

STRPM ne dépend pas d'une base de données. Les mappings de session, fragments, peers et registres sont en mémoire et doivent être reconstruits à chaque connexion. Les artefacts persistants sont essentiellement :
- configuration INI ;
- logs ;
- ressources serveur ;
- documentation et historique Git.

## Inventory Bridge sur inventory-service

Cette branche ajoute notamment :
- src/STRPMInventoryBridge.cpp ;
- src/STRPMInventoryNative.h ;
- src/STRPMServerModMap.h ;
- src/STRPMSessionState.h ;
- Inventory Interface v2 dans le header public ;
- CommonLibSSE-NG via vcpkg.

Ce composant est expérimental et ne fait pas partie du code main 0.10.1. Voir docs/INVENTORY-BRIDGE.md lorsqu'on travaille sur cette branche.

## Points d'extension

- Nouveaux consumers : ajouter un channel public stable, sans coupler le consumer aux internes STR.
- Nouvelle version STR : adapter STRPMSTRCompatibility et les resolvers/hooks dans le bridge, puis refaire la matrice runtime.
- Nouveau runtime Skyrim : ajouter un profil compile-time, package FOMOD et validation.
- Services partagés supplémentaires : concevoir une ABI versionnée ; éviter de déplacer la logique métier des consumers vers STRPM sans bénéfice transverse clair.
