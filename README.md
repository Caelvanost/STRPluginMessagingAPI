# STR Plugin Messaging API

STRPluginMessagingAPI (STRPM) est une couche commune de messagerie, de résolution des joueurs distants et, sur cette branche, d'expérimentation de services d'inventaire pour les mods SKSE utilisant Skyrim Together Reborn.

**Branche actuelle : inventory-service / STRPM 0.11.6 — expérimental, non runtime-validé pour l'Inventory Bridge.**  
**Baseline stable de référence : main / STRPM 0.10.1.**

## Objectifs

Le socle STRPM fournit :

- une API de canaux de messagerie partagée ;
- un transport à travers la connexion officielle STR et un relay Lua serveur ;
- un ProxyResolver ConnectionID -> proxy FormID local ;
- une suppression des enveloppes techniques dans l'UI de chat STR ;
- un package FOMOD multi-runtime ;
- un client diagnostic optionnel.

Cette branche ajoute Inventory Interface v2 afin que les consumers tels que TradeTogether puissent manipuler des représentations portables d'objets sans reconstruire eux-mêmes les ExtraDataList.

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
  - bridge STR 1.8.4
  - Inventory Interface v2 (inventory-service)
        |
        v
Skyrim Together Reborn 1.8.4
        |
        v
serveur STR officiel + strpm-chat-relay v4
~~~

Voir [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) et [docs/INVENTORY-BRIDGE.md](docs/INVENTORY-BRIDGE.md).

## Inventory Bridge v2

Responsabilités STRPM sur cette branche :

- snapshot de l'inventaire local vers des entrées portables basées sur STR GameId ;
- mapping des FormID à travers la mod table authentifiée du serveur ;
- préservation des metadata supportées : charge, enchantement, temper/health, poison, soul, custom name, ownership/rank, CannotWear ;
- protocole owner-to-owner PREPARE/READY/COMMIT/APPLIED ;
- mutations locales via le chemin natif STR/Skyrim.

Le consumer conserve l'UI, les règles de trade, le consentement, les items autorisés et les erreurs utilisateur.

Restrictions actuelles : base forms temporaires, items équipés/worn, quest items, poisons temporaires et enchantements custom de plus de 32 effets sont rejetés.

**Le service est source-audité et compile-testé, mais il n'est pas encore déclaré validé en runtime à deux clients.**

## Compatibilité

| Profil | SKSE | STR | Socle messaging/ProxyResolver | Inventory Bridge |
|---|---:|---:|---|---|
| Skyrim 1.6.1170 | 2.2.8 | 1.8.4 | baseline 0.10.1 runtime-validée | 0.11.6 à valider |
| Skyrim 1.7.104 | 2.3.1 | 1.8.4 | package/source préparés, runtime pending | à valider après le socle |

## Prérequis développement

- Windows ;
- CMake >= 3.21 ;
- C++20 ;
- Visual Studio/MSVC ;
- vcpkg ;
- commonlibsse-ng-flatrim via le registry Colorglass ;
- Skyrim Together Reborn 1.8.4.

Les baselines vcpkg sont épinglées dans vcpkg-configuration.json. Ne les mettre à jour qu'avec un build et une validation associés.

## Installation

Le FOMOD propose Client + Server, Client Only ou Server Files Only, puis le runtime client 1.6.1170 ou 1.7.104.

Le relay serveur se place sous :

~~~text
Data/SkyrimTogetherReborn/resources/strpm-chat-relay/
~~~

Le serveur doit charger relay v4.

## Compilation

Release multi-runtime 0.11.6 :

~~~powershell
.\build-vortex.ps1
~~~

Package de test avec client diagnostic :

~~~powershell
.\build-test-vortex.ps1
~~~

Sorties locales attendues :

~~~text
dist/STRPluginMessagingAPI-v0.11.6.zip
dist/STRPluginMessagingAPI-v0.11.6-test.zip
~~~

Attention : le workflow GitHub de cette branche compile actuellement avec succès au head audité, mais son étape de packaging CI contient encore des noms 0.11.3. Voir [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md).

## État du dernier correctif

0.11.6 sérialise le nom personnalisé tel que Skyrim le rend pour l'instance concrète via ExtraDataList::GetDisplayName(object), puis limite la chaîne à customNameLength. Le receiver continue de reconstruire le nom via ExtraTextDisplayData::SetName().

Ce correctif répond au problème observé où un objet renommé perdait sa majuscule et provoquait ensuite une erreur de vérification. Il doit encore être confirmé dans une session runtime à deux clients avant qu'une nouvelle modification structurelle soit engagée.

## Documentation

Point d'entrée : [docs/INDEX.md](docs/INDEX.md).  
État de branche : [docs/STATUS.md](docs/STATUS.md).  
Passation : [docs/HANDOVER.md](docs/HANDOVER.md).  
Tests Inventory : [docs/TESTING.md](docs/TESTING.md).  
Historique : [CHANGELOG.md](CHANGELOG.md).

## Licence

Le manifest du relay déclare MIT, mais le dépôt ne contient pas de LICENSE racine. GitHub issue #4 demande une clarification. Ne pas ajouter ou supposer une licence de dépôt sans décision explicite du propriétaire.
