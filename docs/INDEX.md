# Index de la documentation

Ce fichier est le point d'entrée de navigation. Un agent doit commencer par AGENTS.md à la racine, puis STATUS.md et HANDOVER.md.

| Document | Rôle | Quand le consulter |
|---|---|---|
| [../AGENTS.md](../AGENTS.md) | Règles permanentes des agents | Avant toute tâche |
| [STATUS.md](STATUS.md) | État exact au dernier audit | À chaque reprise |
| [HANDOVER.md](HANDOVER.md) | Passation immédiate | À chaque reprise ou changement d'agent |
| [MEMORY.md](MEMORY.md) | Mémoire persistante et connaissances implicites | Avant un travail qui touche à l'architecture ou aux choix historiques |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Modules, flux, threads, APIs, points d'extension | Avant de modifier le code |
| [DECISIONS.md](DECISIONS.md) | Registre des décisions/ADR | Avant de remettre en cause un choix existant |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Exigences fonctionnelles et techniques | Pour vérifier le comportement attendu |
| [ROADMAP.md](ROADMAP.md) | Priorités explicites et suggestions | Pour planifier la suite |
| [KNOWN_ISSUES.md](KNOWN_ISSUES.md) | Problèmes connus, résolus ou ouverts | Avant debug/release |
| [CONVENTIONS.md](CONVENTIONS.md) | Style, nommage, logs, versions et Git | Avant d'écrire/modifier du code |
| [DEVELOPMENT.md](DEVELOPMENT.md) | Mise en place, build, debug et packaging | Pour configurer une machine ou builder |
| [TESTING.md](TESTING.md) | Stratégie et matrice de tests | Avant validation/publication |
| [../CHANGELOG.md](../CHANGELOG.md) | Historique reconstructible | Pour comprendre l'évolution des versions |
| [HISTORICAL_README.md](HISTORICAL_README.md) | Archive intégrale du README pré-restructuration de la branche | Archéologie et détails historiques |
| [FOMOD.md](FOMOD.md) | Installation FOMOD multi-runtime | Packaging/installation |
| [OFFICIAL_STR_CHAT_TUNNEL.md](OFFICIAL_STR_CHAT_TUNNEL.md) | Conception du transport par le chat STR officiel | Maintenance du bridge |
| [STR_INTERNAL_CONNECTION.md](STR_INTERNAL_CONNECTION.md) | Notes internes sur la connexion STR | Reverse engineering / bridge |
| [STR_DEV_PROPOSAL.md](STR_DEV_PROPOSAL.md) | Proposition historique d'intégration STR | Contexte historique |
| [STR_1_8_0_BINARY_FINGERPRINT.md](STR_1_8_0_BINARY_FINGERPRINT.md) | Empreintes historiques STR 1.8.0 | Archéologie uniquement |
| [STR_1_8_0_RTTI_NOTES.md](STR_1_8_0_RTTI_NOTES.md) | Notes RTTI historiques STR 1.8.0 | Archéologie uniquement |
| [MIGRATION_NOTES.md](MIGRATION_NOTES.md) | Plan ancien de migration depuis UDP | Historique uniquement ; plusieurs recommandations sont obsolètes |

Sur cette branche, [INVENTORY-BRIDGE.md](INVENTORY-BRIDGE.md) est la référence fonctionnelle du service d'inventaire expérimental. Ce fichier n'existe pas sur la baseline main 0.10.1.

## Hiérarchie de fiabilité

En cas de contradiction :

1. Le code source décrit le comportement effectivement implémenté.
2. REQUIREMENTS.md décrit le comportement attendu.
3. STATUS.md et KNOWN_ISSUES.md décrivent les écarts connus.
4. DECISIONS.md décrit les choix validés.
5. Les documents historiques STR 1.8.0 et MIGRATION_NOTES.md servent uniquement à l'archéologie.

Aucun document ne doit transformer une hypothèse ou un test non exécuté en fait validé.
