# Guide de développement

## Environnement

Baseline main observée :
- Windows ;
- CMake >= 3.21 ;
- C++20 ;
- Visual Studio/MSVC ;
- scripts locaux configurés pour Visual Studio 18 2026 Community et son Ninja ;
- Skyrim Together Reborn 1.8.4.

Profils package :
- Skyrim 1.6.1170 / SKSE 2.2.8 ;
- Skyrim 1.7.104 / SKSE 2.3.1.

La branche main 0.10.1 n'a pas de vcpkg.json. La branche inventory-service ajoute CommonLibSSE-NG flat trim via vcpkg et doit donc être configurée avec la toolchain vcpkg.

## Clone et reprise

Après clone :

~~~powershell
git branch --show-current
git status --short --branch
git log -5 --oneline
~~~

Lire ensuite AGENTS.md, docs/STATUS.md et docs/HANDOVER.md.

Ne jamais exécuter git reset --hard ou clean pour obtenir un arbre propre tant que les modifications locales ne sont pas comprises.

## Build FOMOD local

Release :

~~~powershell
.\build-vortex.ps1
~~~

Diagnostic :

~~~powershell
.\build-test-vortex.ps1
~~~

Le script compile deux builds et assemble un ZIP unique dans dist/.

Attention : build-vortex.ps1 contient des chemins Visual Studio absolus. Sur une nouvelle machine, inspecter ces variables avant exécution plutôt que modifier à l'aveugle l'environnement global.

## CMake manuel

Exemple 1.6.1170 sous PowerShell :

~~~powershell
cmake -S . -B build-16 -A x64 ^
  -DSTRPM_ENABLE_UDP_BACKEND=OFF ^
  -DSTRPM_BUILD_STR184_BRIDGE_PROBE=ON ^
  "-DSTRPM_SKYRIM_RUNTIME=1.6.1170"

cmake --build build-16 --config Release --parallel
~~~

Dans PowerShell interactif, remplacer les continuations ^ par des backticks PowerShell ou exécuter la commande sur une seule ligne.

Pour 1.7.104, remplacer la valeur runtime.

La citation de la définition runtime est importante sous PowerShell : la CI main auditée échoue précisément parce que la valeur contenant plusieurs points n'est pas citée dans le workflow.

## inventory-service et vcpkg

Sur inventory-service, utiliser la toolchain vcpkg. Le workflow GitHub utilise VCPKG_INSTALLATION_ROOT et x64-windows.

Exemple :

~~~powershell
$toolchain = Join-Path $env:VCPKG_ROOT "scripts/buildsystems/vcpkg.cmake"
cmake -S . -B build-16 -A x64 -DCMAKE_TOOLCHAIN_FILE="$toolchain" -DVCPKG_TARGET_TRIPLET=x64-windows -DSTRPM_ENABLE_UDP_BACKEND=OFF -DSTRPM_BUILD_STR184_BRIDGE_PROBE=ON "-DSTRPM_SKYRIM_RUNTIME=1.6.1170"
cmake --build build-16 --config Release --parallel
~~~

Le manifest branche inventory-service référence commonlibsse-ng-flatrim et un registry Colorglass. Vérifier les baselines du manifest avant toute mise à jour de dépendance.

## Déploiement client

Fichiers normaux :

~~~text
Data/SKSE/Plugins/STRPluginMessagingAPI.dll
Data/SKSE/Plugins/STRPluginMessagingBridge.dll
Data/SKSE/Plugins/STRPluginMessagingAPI.ini
~~~

Package diagnostic :

~~~text
Data/SKSE/Plugins/STRPluginMessagingDiagnostic.dll
~~~

Ne pas inclure le diagnostic dans le package public.

## Déploiement serveur

~~~text
Data/SkyrimTogetherReborn/resources/strpm-chat-relay/main.lua
Data/SkyrimTogetherReborn/resources/strpm-chat-relay/strpm-chat-relay.manifest
~~~

Le serveur doit loguer le chargement du relay v4.

## Logs utiles

Selon le composant, les logs sont écrits sous Data/SKSE/Plugins ou dans les logs SKSE. Pour ProxyResolver/bridge, rechercher notamment :
- transport connected/disconnected ;
- identity channel listener registered ;
- identity bootstrap announcement sent ;
- identity channel observed ;
- ProxyResolver proxy observed ;
- ProxyResolver mapping ready.

Éviter de déduire un succès multiplayer d'un seul message de bootstrap.

## Debugging

### Send ne se résout pas
Vérifier la cible STR exacte et src/STRPMSTRCompatibility.h avant de changer des offsets à la main.

### Proxy observé mais pas de mapping
Vérifier relay v4, heartbeat strpm.identity.v1, identité ConnectionID/PlayerId et cycle de connexion. Consulter KNOWN_ISSUES.md avant de réintroduire une heuristique de nom.

### Paquets techniques dans le chat
Vérifier que STRPMChatUiSuppressBootstrap::Start() s'exécute et que l'implémentation V3 s'arme.

### Freeze receiver
Inspecter toute régression de travail dynamique dans le VEH. Ne pas corriger par ajout de locks supplémentaires dans l'exception handler.

## Secrets et fichiers locaux

Aucun secret n'est nécessaire au build. Ne pas stocker de token Nexus/GitHub/OpenAI dans le repo. Les états d'agents .codex/ et .chatgpt/ sont ignorés et ne remplacent jamais la documentation versionnée.
