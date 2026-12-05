# Instructions permanentes pour les agents

## Projet

STRPluginMessagingAPI (STRPM) fournit une couche commune de messagerie et de résolution des proxies joueurs pour des mods SKSE compatibles avec Skyrim Together Reborn (STR). La branche par défaut main porte la baseline validée STRPM 0.10.1. La branche inventory-service contient le développement expérimental 0.11.6 de l'Inventory Bridge et ne doit pas être confondue avec la baseline publiée.

La documentation détaillée est indexée dans [docs/INDEX.md](docs/INDEX.md). L'état courant est dans [docs/STATUS.md](docs/STATUS.md) et la passation immédiate dans [docs/HANDOVER.md](docs/HANDOVER.md).

## Règles impératives

- Lire ce fichier, docs/STATUS.md et docs/HANDOVER.md avant toute modification.
- Vérifier la branche active, git status, les modifications locales et les écarts avec le remote avant d'éditer.
- Préserver les modifications locales existantes. Ne jamais les écraser, les stasher, les réinitialiser ou les supprimer sans accord explicite.
- Ne jamais réécrire l'historique et ne jamais faire de push forcé.
- Ne jamais committer de secret, jeton, mot de passe, authentification ChatGPT/Codex ou fichier local d'agent.
- Ne pas modifier le comportement du logiciel pour une préférence d'organisation documentaire.
- Ne pas annoncer un test comme réussi s'il n'a pas été réellement exécuté.
- Ne pas présenter une fonctionnalité de inventory-service comme release-ready avant un test runtime à deux clients.
- Les internes STR, adresses, opcodes, signatures et hooks doivent rester encapsulés dans STRPluginMessagingBridge.dll. Les consommateurs utilisent l'API publique.
- Le transport de production est STRPM via STR. Ne pas réintroduire de transport UDP dédié par mod. Le backend UDP historique n'est qu'un code de compatibilité/diagnostic compilé désactivé dans les packages normaux.
- L'identité réseau est ConnectionID -> STR PlayerId -> proxy FormID local. Un FormID dynamique 0xFF...... est local au client et ne doit jamais servir d'identité cross-client.
- Les callbacks STRPM/ProxyResolver ne sont pas garantis sur le game thread. Toute mutation Skyrim doit être planifiée sur le thread approprié.
- Les noms de canaux doivent être stables, neutres et sans pseudonyme personnel. Préférer des noms comme strpm.identity.v1, strpm.inventory.v2 ou morphsync.together.v1.
- Maintenir une seule version STRPM partagée par les variantes runtime d'un même package FOMOD.
- Versionnement projet : incrémenter le dernier nombre pour un correctif ou un ajout mineur ; incrémenter le deuxième nombre et remettre le dernier à zéro pour un changement structurel conséquent. Une modification purement documentaire ne crée pas artificiellement une nouvelle version runtime.

## Début de session

Avant de commencer une tâche :

1. Lire AGENTS.md.
2. Lire docs/STATUS.md.
3. Lire docs/HANDOVER.md.
4. Consulter docs/INDEX.md.
5. Lire les sections pertinentes de la documentation.
6. Vérifier l'état du dépôt Git.
7. Identifier les éventuelles modifications locales.
8. Examiner les contraintes et décisions existantes avant de modifier le code.

Commandes minimales :

~~~powershell
git branch --show-current
git status --short --branch
git log -5 --oneline
~~~

## Pendant le développement

- Respecter les décisions déjà validées.
- Préserver les fonctionnalités existantes.
- Éviter les modifications sans rapport avec la demande.
- Documenter les nouvelles décisions importantes.
- Consigner les erreurs significatives et leurs solutions.
- Identifier les risques de régression.
- Mettre à jour la documentation concernée lorsque le comportement du projet évolue.
- Ne pas répéter une approche précédemment rejetée sans justification.
- Distinguer dans les documents : confirmé, testé, supposé, proposé, historique/obsolète.

## Compilation

Release multi-runtime :

~~~powershell
.\build-vortex.ps1
~~~

Package diagnostic :

~~~powershell
.\build-test-vortex.ps1
~~~

Pour une configuration CMake manuelle sous PowerShell, citer la valeur runtime contenant des points :

~~~powershell
cmake -S . -B build-16 -A x64 "-DSTRPM_SKYRIM_RUNTIME=1.6.1170" -DSTRPM_ENABLE_UDP_BACKEND=OFF -DSTRPM_BUILD_STR184_BRIDGE_PROBE=ON
cmake --build build-16 --config Release --parallel
~~~

Voir [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) et [docs/TESTING.md](docs/TESTING.md). La CI de main possède actuellement un défaut connu de quoting ; ne pas interpréter son échec comme un échec du code sans lire docs/KNOWN_ISSUES.md.

## Fin de session

Avant de considérer une tâche comme terminée :

1. Vérifier les modifications effectuées.
2. Exécuter les tests pertinents lorsque possible.
3. Mettre à jour docs/STATUS.md.
4. Mettre à jour docs/HANDOVER.md.
5. Mettre à jour docs/MEMORY.md si de nouvelles connaissances durables ont été acquises.
6. Mettre à jour docs/DECISIONS.md si une décision importante a été prise.
7. Mettre à jour docs/KNOWN_ISSUES.md si un problème a été identifié ou résolu.
8. Mettre à jour docs/ROADMAP.md si les priorités évoluent.
9. Mettre à jour les spécifications et la documentation technique concernées.
10. Mettre à jour CHANGELOG.md lorsque pertinent.
11. Fournir un bilan des modifications et des vérifications effectuées.

La mise à jour documentaire fait partie intégrante du développement.

## Opérations nécessitant une décision du propriétaire

- Changement incompatible de l'API publique ou du protocole STRPM|v2|.
- Fusion de inventory-service vers main avant validation runtime.
- Ajout/modification d'une licence de dépôt : le manifest du relay mentionne MIT, mais aucune LICENSE racine ne formalise actuellement la licence du dépôt.
- Suppression ou renommage de fichiers sources, anciennes implémentations de suppression UI ou documents historiques.
- Abandon d'un runtime pris en charge ou ajout d'un nouveau runtime sans matrice de test.
