# Problèmes connus

## KI-001 — Workflow main casse STRPM_SKYRIM_RUNTIME

- Statut : ouvert, confirmé.
- Gravité : élevée pour CI ; n'indique pas un bug runtime.
- Symptôme : Configure Skyrim 1.6.1170 échoue avant build.
- Reproduction : workflow .github/workflows/windows-build.yml de main au head 44f8519a.
- Observé : PowerShell passe 1 à CMake et traite .6.1170 comme chemin ; CMake émet Unsupported STRPM_SKYRIM_RUNTIME='1'.
- Attendu : valeur complète 1.6.1170.
- Cause : argument -DSTRPM_SKYRIM_RUNTIME=1.6.1170 non cité.
- Contournement : utiliser "-DSTRPM_SKYRIM_RUNTIME=1.6.1170".
- Solution déjà présente ailleurs : inventory-service cite l'argument et son workflow de head est vert.
- Référence : run GitHub Actions 41188154096, job 124499199392.

## KI-002 — Versions package inventory-service incohérentes

- Statut : ouvert, confirmé.
- Gravité : élevée avant publication, faible pour le code déjà compilé.
- Branche : inventory-service.
- Observé : code/README/SKSE metadata 0.11.6 ; workflow package/artifact encore 0.11.3 ; vcpkg.json version-string 0.10.1.
- Attendu : toutes les métadonnées de distribution reflètent la version décidée.
- Solution : aligner après décision de release, puis ajouter un check automatisé.

## KI-003 — Profil Skyrim 1.7.104 non validé en runtime

- Statut : ouvert.
- Gravité : élevée pour une publication prétendant supporter ce profil.
- Implémenté : DLL/package dédiés, SKSE 2.3.1 prévu.
- Manque : session à deux clients validant send/receive, ProxyResolver, chat suppression et stabilité.

## KI-004 — Inventory Bridge 0.11.6 non validé à deux clients

- Statut : ouvert.
- Gravité : critique avant merge/release.
- Branche : inventory-service.
- Observé : source-audité, compile-testé ; workflow de head vert.
- Attendu : validation runtime couvrant transferts simples et metadata-backed.
- Risque : perte/duplication d'objet ou divergence d'état malgré compilation correcte.

## KI-005 — Skyrim 1.7.99 non supporté

- Statut : ouvert, demande externe.
- Gravité : compatibilité.
- Source : GitHub issue #2.
- Symptôme rapporté : Unsupported address library format.
- Attendu par le demandeur : support Skyrim SE 1.7.99.
- État projet : les profils packagés actuels sont 1.6.1170 et 1.7.104. Ne pas prétendre supporter 1.7.99.

## KI-006 — Wine/Proton

- Statut : ouvert, rapport externe non intégré.
- Source : GitHub issue #1.
- Contexte du rapport : STRPM 0.8.2, STR 1.8.0, Skyrim 1.6.1170, Proton GE-10-34.
- Symptômes : RtlLookupFunctionEntry et ProxyResolver/hooks sous Wine ; patches heuristiques proposés.
- Limite : la cible projet actuelle est STR 1.8.4 et le code a beaucoup évolué. Les patches ne doivent pas être appliqués sans ré-évaluation.
- Contournement historique côté consumers : certains forks usaient d'un fallback par nom/ProcessLists ; ce n'est pas l'architecture cible.

## KI-007 — Licence du dépôt ambiguë

- Statut : ouvert.
- Gravité : juridique/distribution.
- Source : GitHub issue #4.
- Observé : strpm-chat-relay.manifest indique license = MIT ; aucun fichier LICENSE racine.
- Attendu : décision explicite du propriétaire.
- Solution : ne pas ajouter une licence sur la seule base du manifest.

## KI-008 — Commentaires INI historiques

- Statut : ouvert, documentation.
- Fichier : package/Data/SKSE/Plugins/STRPluginMessagingAPI.ini.
- Observé sur main audité : commentaires mentionnent STR 1.8.0 et relay v3, alors que le code cible STR 1.8.4 et relay v4.
- Comportement : les valeurs fonctionnelles Mode=STR/STRBridgeModule restent cohérentes ; le problème est documentaire.
- Solution : corriger les commentaires lors d'un petit nettoyage sans modifier les valeurs.

## KI-009 — MIGRATION_NOTES.md contient des recommandations obsolètes

- Statut : mitigé par la documentation.
- Historique : le document proposait UDP fallback et channels chaos.*.
- État actuel : conservé pour l'historique, mais marqué obsolète ; AGENTS.md et DECISIONS.md prévalent.

## KI-R01 — Receiver freeze dû au travail dans VEH

- Statut : résolu en v0.9.0 ; conserver comme régression critique.
- Symptôme historique : freeze possible sous trafic consumer.
- Cause : parsing/allocation/reassembly dans le VEH malgré callback déporté.
- Correction : file fixe 64 x 16 KiB + parsing sur thread.
- Références : commits b3cbc30c, 0e6c0882.

## KI-R02 — ProxyResolver cold start sans mapping

- Statut : résolu/validé en v0.9.3.
- Symptôme historique : proxy observé mais mapping ConnectionID -> FormID absent.
- Correction : heartbeat strpm.identity.v1 authentifié par relay v4 et join PlayerId.
- Critère de non-régression : mapping prêt avant trafic consumer.
