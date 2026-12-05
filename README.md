# STR Plugin Messaging API

STRPluginMessagingAPI (STRPM) est une couche commune de messagerie et de résolution de joueurs distants pour les mods SKSE utilisant Skyrim Together Reborn.

**Baseline de la branche main : STRPM 0.10.1.**  
**Développement expérimental : inventory-service / STRPM 0.11.6.**

## Objectifs

STRPM évite que chaque mod consommateur réimplémente son propre réseau ou tente de deviner quel Actor Skyrim représente un joueur STR distant. Il fournit :

- une API de canaux de messagerie partagée ;
- un transport à travers la connexion officielle STR et un relay Lua serveur ;
- un ProxyResolver ConnectionID -> proxy FormID local ;
- une suppression des enveloppes techniques dans l'UI de chat STR ;
- un package FOMOD multi-runtime ;
- un client diagnostic optionnel pour les tests.

Des consommateurs historiques ou prévus incluent notamment AnimSyncTogether, OStimTogether, MorphSyncTogether, IEDSyncTogether, TradeTogether, DAVSyncTogether et AcheronTogether.

## Architecture synthétique

~~~text
mod SKSE consommateur
        |
        v
STRPluginMessagingAPI.dll
  - Messaging Interface v2
  - Diagnostics Interface v2
  - ProxyResolver Interface v1
        |
        v
STRPluginMessagingBridge.dll
        |
        v
Skyrim Together Reborn 1.8.4
        |
        v
serveur STR officiel + strpm-chat-relay v4
~~~

Le protocole utilise des enveloppes réservées STRPM|v2| transportées par le chemin chat de STR. Le serveur injecte les métadonnées authentifiées du sender. Le bridge intercepte les enveloppes STRPM avant leur affichage ; le chat utilisateur normal reste inchangé.

Voir [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Compatibilité

| Profil | SKSE | STR | État |
|---|---:|---:|---|
| Skyrim 1.6.1170 | 2.2.8 | 1.8.4 | runtime validé à deux clients pour la baseline 0.10.1 |
| Skyrim 1.7.104 | 2.3.1 | 1.8.4 | package/source préparés ; validation runtime à deux clients encore requise |

Le bridge cible TiltedEvolution v1.8.4. Les opcodes chat actuellement centralisés dans src/STRPMSTRCompatibility.h sont 37 (SendChatMessageRequest) et 35 (NotifyChatMessageBroadcast).

## Prérequis

Pour l'utilisation :

- Skyrim Special Edition avec l'un des runtimes packagés ;
- SKSE correspondant au runtime ;
- Skyrim Together Reborn 1.8.4 ;
- STRPluginMessagingAPI.dll et STRPluginMessagingBridge.dll côté client ;
- le relay serveur strpm-chat-relay lorsque l'on héberge le serveur.

Pour le développement : Windows, CMake >= 3.21, C++20 et une toolchain MSVC compatible. Le script local actuel vise Visual Studio 18 2026. La branche inventory-service ajoute CommonLibSSE-NG via vcpkg ; la branche main 0.10.1 n'a pas ce manifest.

## Installation

Le FOMOD propose :

1. Client + Server, Client Only ou Server Files Only.
2. Pour une installation client : Skyrim 1.6.1170 ou Skyrim 1.7.104.

Le relay serveur est installé sous :

~~~text
Data/SkyrimTogetherReborn/resources/strpm-chat-relay/
~~~

Au démarrage, le serveur doit afficher :

~~~text
[STRPM] Chat relay v4 loaded (authenticated identity payload enabled)
~~~

Voir [docs/FOMOD.md](docs/FOMOD.md).

## Configuration

Le fichier package/Data/SKSE/Plugins/STRPluginMessagingAPI.ini configure le runtime. Le package normal utilise Mode=STR et compile le backend UDP historique désactivé.

N'ajoutez pas de secret dans ce fichier ou dans le dépôt. Les paramètres SharedSecret/UDP conservés dans le fichier sont historiques lorsque le backend UDP n'est pas compilé.

## API et utilisation

Le header public se trouve dans include/STRPluginMessagingAPI/STRPluginMessagingAPI.h.

Principaux points :

- Interface de messagerie v2 : registerChannel, unregisterChannel, send, getLocalConnectionID, setLogCallback, setLocalDisplayName ;
- payload public maximum : 24 KiB ;
- channel maximum : 96 caractères ;
- ProxyResolver v1 : resolve(ConnectionID) et listeners de cycle de vie ;
- callbacks hors garantie game thread : planifier toute mutation Skyrim via le mécanisme de tâche adapté.

L'exemple minimal est dans examples/ClientUsageExample.cpp.

## Compilation et packaging

Release FOMOD multi-runtime :

~~~powershell
.\build-vortex.ps1
~~~

Package de test avec STRPluginMessagingDiagnostic.dll :

~~~powershell
.\build-test-vortex.ps1
~~~

Sorties attendues pour main :

~~~text
dist/STRPluginMessagingAPI-v0.10.1.zip
dist/STRPluginMessagingAPI-v0.10.1-test.zip
~~~

Consulter [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) et [docs/TESTING.md](docs/TESTING.md) avant de conclure qu'un build est validé.

## État du développement

La baseline main 0.10.1 est la référence stable actuellement documentée. La branche inventory-service est 161 commits devant le head main audité et porte un Inventory Bridge 0.11.6 encore non validé en runtime à deux clients.

Les détails de reprise sont dans [docs/STATUS.md](docs/STATUS.md), [docs/ROADMAP.md](docs/ROADMAP.md) et [docs/HANDOVER.md](docs/HANDOVER.md).

## Documentation

Point d'entrée : [docs/INDEX.md](docs/INDEX.md).

La mémoire persistante et les choix historiques sont dans [docs/MEMORY.md](docs/MEMORY.md) et [docs/DECISIONS.md](docs/DECISIONS.md). L'historique de versions reconstructible est dans [CHANGELOG.md](CHANGELOG.md).

## Licence

Le manifest du relay déclare MIT, mais le dépôt ne contient pas actuellement de fichier LICENSE racine. Une issue GitHub ouverte demande une clarification. Ne pas extrapoler une licence de dépôt complète tant que le propriétaire n'a pas tranché.
