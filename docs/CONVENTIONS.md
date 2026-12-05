# Conventions de développement

## Langue

- Documentation projet : français par défaut.
- Identifiants, symboles, noms d'API et termes de protocole : conserver leur nom technique original.
- Messages de log runtime : actuellement en anglais ; conserver une langue cohérente au sein d'un composant.

## C++

- C++20.
- Style observé : indentation 4 espaces, accolades sur ligne suivante pour fonctions/blocs, noms PascalCase pour beaucoup de fonctions/types, préfixe k pour constantes.
- Éviter les exceptions traversant une frontière ABI C.
- Les callbacks publics utilisent STRPM_CALL.
- Vérifier tous les pointeurs et versions d'interface avant utilisation.
- Les détails version-spécifiques STR restent dans le bridge, pas dans les consumers.

## Nommage des channels

- Minuscules lisibles, segments séparés par des points.
- Suffixe de version lorsque le format change : .v1, .v2.
- Namespace strpm.* réservé aux services internes/partagés STRPM.
- Aucun pseudonyme personnel. Les anciens exemples chaos.* sont obsolètes.

## Gestion des erreurs

- Utiliser STRPM::Result pour l'ABI publique.
- Ne pas convertir silencieusement une erreur de mapping en succès.
- Dans les chemins de transaction d'inventaire, préférer le refus explicite à une perte de metadata.
- Distinguer not connected, not available, target not found et transport error dans les diagnostics.

## Journalisation

- Logs concis et actionnables.
- Inclure ConnectionID/FormID/état lorsque cela aide au debug, sans données personnelles.
- Éviter le spam : les mappings inchangés et traces répétitives doivent être rate-limités.
- Ne jamais logger de secret, token ou contenu d'authentification.

## Threading

- Le VEH est une zone critique : seulement opérations bornées.
- Les callbacks consumer ne sont pas game-thread-safe par défaut.
- Toute API qui exige le game thread doit le documenter explicitement.

## Organisation

- Ne pas déplacer/renommer des sources uniquement pour l'esthétique.
- Ajouter les détails de nouvelle architecture dans ARCHITECTURE.md et les choix dans DECISIONS.md.
- Conserver les documents historiques utiles avec un marquage clair plutôt que les effacer.

## Versionnement

Convention propriétaire :
- correctif ou feature mineure : +1 sur le dernier nombre, par exemple 0.11.5 -> 0.11.6 ;
- changement structurel conséquent : +1 sur le deuxième nombre et dernier nombre à 0, par exemple 0.11.x -> 0.12.0 ;
- toutes les variantes runtime du même package utilisent la même version.

Pour une modification uniquement documentaire, ne pas inventer une version runtime. Le changelog peut utiliser Unreleased.

Avant publication, aligner au minimum :
- CMake project VERSION ;
- SKSEPlugin_Version ;
- build-vortex.ps1 / build-test-vortex.ps1 ;
- FOMOD info.xml ;
- README/CHANGELOG ;
- noms d'artefacts CI ;
- vcpkg manifest si sa version est utilisée comme métadonnée de package.

## Commits Git

L'historique existant emploie majoritairement :
- feat:
- fix:
- docs:
- build:
- ci:
- chore:
- fomod:

Préférer un message impératif court et un commit cohérent. Ne pas réécrire l'historique et ne pas force-push.

## Sécurité du dépôt

Ne jamais committer :
- .codex/, .chatgpt/ ;
- .env contenant des secrets ;
- tokens GitHub/Nexus/Discord/OpenAI ;
- fichiers d'authentification ou cookies ;
- données personnelles inutiles.

## Maintenabilité

Un changement important doit répondre à trois questions dans la documentation : quel comportement change, pourquoi, et comment le valider. Les hypothèses non testées doivent rester explicitement marquées comme telles.
