# Changelog

Ce fichier ne prétend pas reconstruire les versions pour lesquelles les informations disponibles sont insuffisantes. Les entrées ci-dessous proviennent du code, du README historique et de l'historique Git.

## Unreleased — documentation persistante

### Ajouté
- Architecture documentaire autonome : AGENTS.md et docs/INDEX.md, MEMORY.md, ARCHITECTURE.md, DECISIONS.md, ROADMAP.md, STATUS.md, KNOWN_ISSUES.md, REQUIREMENTS.md, CONVENTIONS.md, DEVELOPMENT.md, TESTING.md, HANDOVER.md.
- Règles de reprise de session, passation et maintenance documentaire.
- Registre explicite des divergences main / inventory-service et des validations réellement exécutées.

### Modifié
- README recentré sur l'utilisation, la compatibilité et la navigation documentaire.
- MIGRATION_NOTES.md marqué comme document historique lorsque ses recommandations contredisent la stratégie STRPM actuelle.
- .gitignore renforcé pour exclure les états locaux d'agents et fichiers d'environnement.

## 0.11.x — branche inventory-service, expérimental et non fusionné sur main

### 0.11.6 — 2026-11-01
- Correction de la sérialisation des noms personnalisés : utilisation du nom rendu par ExtraDataList::GetDisplayName(object), tronqué à customNameLength.
- Commit de tête audité : 4e5586f1df04c7e4cc13ab5ef90e0c9ded66786b.
- Inventory Bridge toujours non validé en runtime à deux clients.

### 0.11.5
- Reconstruction des noms personnalisés via ExtraTextDisplayData::SetName() afin de préserver la casse et fiabiliser la vérification post-apply.

### 0.11.4
- Matching exact du nom personnalisé à partir de customNameLength et filtrage des variantes de texte qui ne sont pas des noms utilisateur.

### 0.11.3
- Retrait exact des instances ExtraData-backed/temperées et vérification post-retrait différée d'un tick de tâche.

### 0.11.2
- Allocation d'une ExtraDataList via le chemin natif STR GetExtraDataFromItem au lieu d'un constructeur CommonLib non linkable.

### 0.11.1
- Extension de Inventory Interface v2 : custom name, ownership, rank et CannotWear.

### 0.11.0
- Première version de l'Inventory Bridge : snapshots portables, GameId, coordination PREPARE/READY/COMMIT/APPLIED et mapping de la mod table serveur.

## 0.10.1 — 2026-10-28
- Ciblage Skyrim Together Reborn 1.8.4.
- Adaptation à la nouvelle signature TransportService::Send avec EPacketFlags::kReliable.
- Package FOMOD unique contenant les variantes Skyrim 1.6.1170 et 1.7.104.
- Profil 1.6.1170 + SKSE 2.2.8 + STR 1.8.4 validé en runtime.
- Profil 1.7.104 + SKSE 2.3.1 + STR 1.8.4 préparé mais pas encore validé en runtime.
- Commits structurants : d4f6b9d9, c5a522da, 680a0d65, 25f9aa75, c895cdc2, fdb3b66a, cf3bd963, 7e028e95, 181fc30e, 44f8519a.

## 0.10.0 — 2026-10-13
- Retarget du bridge vers STR 1.8.3.
- Déplacement des opcodes chat vers 37/35 et centralisation dans STRPMSTRCompatibility.h.
- Validation à deux clients sur Skyrim 1.6.1170 + SKSE 2.2.8 + STR 1.8.3.
- Commit ProxyResolver principal : 93ad20fd11f765014ca1afa2790ce82f3636f7ed.

## 0.9.3 — 2026-09-11
- Heartbeat d'identité authentifié strpm.identity.v1.
- Relay serveur v4 / 0.4.0 injectant le PlayerId authentifié.
- Validation du cold start ProxyResolver, de la résolution bidirectionnelle et de la suppression des enveloppes techniques dans le chat.
- Commit documentaire de validation : 62143fd463f305d9da6c5284b58d571e8671d7c5.

## 0.9.0 — 2026-08
- Déplacement de tout le parsing dynamique de réception hors du handler VEH.
- File fixe de capture : 64 slots de 16 KiB.
- Le VEH ne fait plus que des opérations bornées et la copie ReadProcessMemory ; parsing/réassemblage/callbacks sont déportés.

## 0.8.3 — 2026-08
- Déport des callbacks consommateurs via FIFO bornée hors du contexte OnConsume/VEH.
- Étape intermédiaire ensuite complétée par 0.9.0.
- Commit notable : b3cbc30c84e19b205ab61c52a5d1c172c889906d.

## 0.8.2 — 2026-08
- Réinitialisation de la session diagnostic à chaque reconnexion.
- Suppression des logs répétitifs de mappings ProxyResolver inchangés.

## 0.8.1 / 0.8.0 — 2026-08
- Introduction de ProxyResolver public et de son registre runtime.
- Optimisation du bootstrap de résolution.
- Commits principaux : 6923436c, 83bae3e7, 7f50acb5, d84837a6, 0bd5c6f1.

## Historique antérieur

Le dépôt contient des versions antérieures et le prototype UDP initial, mais leur historique fonctionnel n'a pas été reconstruit de manière suffisamment fiable pour être présenté ici comme un changelog exhaustif. Utiliser git log et les documents historiques de docs/ pour l'archéologie technique.
