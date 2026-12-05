# Mémoire persistante du projet

Dernière consolidation : 2026-12-06.

Cette mémoire capture les connaissances durables qui ne sont pas toujours déductibles du code. Pour l'état ponctuel, voir STATUS.md ; pour les choix formels, voir DECISIONS.md.

## Origine et évolution

STRPM est né du besoin de plusieurs mods Skyrim Together de partager un transport commun plutôt que de maintenir chacun des sockets UDP, de la découverte LAN, des pairs et des mécanismes de relais. Le dépôt conserve encore du code et des réglages UDP historiques, mais la stratégie retenue est désormais d'utiliser la connexion STR elle-même.

L'architecture a ensuite évolué en plusieurs étapes :

1. broker/API partagé ;
2. bridge natif version-spécifique vers le chemin chat de STR ;
3. interception des enveloppes STRPM|v2| et suppression de l'UI de chat ;
4. ProxyResolver pour remplacer les heuristiques de nom/FormID ;
5. durcissement du chemin de réception après des freezes révélés par TradeTogether ;
6. heartbeat d'identité authentifié par le serveur ;
7. compatibilité STR 1.8.3 puis 1.8.4 ;
8. package FOMOD multi-runtime 1.6.1170 / 1.7.104 ;
9. expérimentation Inventory Bridge sur une branche dédiée.

## Connaissances fonctionnelles durables

- STRPM est un socle partagé par plusieurs mods. Les consommateurs ne doivent pas dupliquer les détails internes de STR.
- La couche transport de production doit rester STRPM/STR. Les anciens transports UDP dédiés par mod sont une approche abandonnée.
- La résolution fiable d'un joueur distant est : ConnectionID authentifié -> STR PlayerId -> proxy FormID local.
- Les FormID dynamiques 0xFF...... des proxies STR sont locaux à chaque client. Les transmettre entre clients comme identité est incorrect.
- Les callbacks de réception et ProxyResolver peuvent arriver sur des threads du bridge. Les consommateurs doivent planifier les opérations Skyrim sur le game thread.
- Les enveloppes techniques doivent rester invisibles dans le chat jaune de STR ; le chat normal doit rester intact.
- Les canaux doivent être stables, neutres et ne pas contenir de pseudonyme personnel. Les anciens exemples chaos.* dans MIGRATION_NOTES.md sont obsolètes.
- Une variante runtime différente d'un même package ne doit pas avoir un numéro de version STRPM différent.

## Leçons tirées des bugs

### Receive path et VEH

v0.8.3 déportait le callback final mais laissait encore parsing, allocations, fragment reconstruction et mutex dans le contexte TransportService::OnConsume/VEH. TradeTogether a montré que cela pouvait encore geler le receiver.

La solution validée en v0.9.0 est plus stricte : le VEH ne fait que des opérations bornées, copie le paquet dans un slot préalloué et retourne. Le parsing dynamique est effectué sur un thread séparé. Ne jamais remettre des allocations complexes, des callbacks consommateurs ou du logging lourd dans le VEH.

### ProxyResolver cold start

Observer le proxy FormID local ne suffit pas : il faut associer le STR PlayerId localement observé au ConnectionID authentifié du sender. L'approche robuste v0.9.3 utilise le channel réservé strpm.identity.v1. Le relay v4 remplace le payload vide par le PlayerId authentifié du sender, puis le client rejoint cette identité avec le proxy observé.

La découverte brute des métadonnées dans OnConsume reste un fallback, pas la source principale.

### Chat suppression

Une régression a existé lorsque le bootstrap dédié à la suppression OverlayApp avait été omis. v0.9.3 a rétabli STRPMChatUiSuppressBootstrap::Start(). Lors d'une modification du démarrage du bridge, vérifier explicitement que les paquets STRPM restent invisibles et que le chat ordinaire fonctionne.

### Compatibilité STR

Les nombres d'opcodes et signatures natives changent avec STR. En 1.8.3 les opcodes chat sont passés à 37/35 ; en 1.8.4 la signature TransportService::Send a ajouté EPacketFlags. Ces détails doivent rester centralisés et isolés dans le bridge, notamment src/STRPMSTRCompatibility.h.

## Baselines connues

- STRPM 0.9.3 : ProxyResolver cold start et suppression chat validés à deux clients.
- STRPM 0.10.0 : STR 1.8.3 validé à deux clients sur Skyrim 1.6.1170.
- STRPM 0.10.1 : STR 1.8.4 validé sur Skyrim 1.6.1170 + SKSE 2.2.8. La variante 1.7.104 + SKSE 2.3.1 existe mais reste à valider en runtime.
- inventory-service / STRPM 0.11.6 : Inventory Bridge compilé/source-audité, mais pas encore déclaré runtime-validé.

## Inventory Bridge expérimental

La branche inventory-service est volontairement séparée de main. Elle fait de STRPM le propriétaire de la conversion d'inventaire locale vers une représentation portable STR GameId, du mapping via la mod table authentifiée et du transfert owner-to-owner.

TradeTogether ou un autre consommateur conserve la responsabilité de l'UI, du consentement, des règles de transaction et des erreurs utilisateur.

Le protocole de transfert choisi évite qu'un client tente de muter directement l'inventaire d'un autre joueur : PREPARE -> READY -> retrait local par le propriétaire -> COMMIT -> ajout local par l'autre propriétaire -> APPLIED.

Une fois COMMIT effectivement envoyé, un ACK manquant ne doit pas provoquer une ré-addition automatique chez l'expéditeur : le destinataire peut déjà avoir appliqué l'objet, ce qui créerait une duplication.

## Préférences de développement à conserver

- Corrections et ajouts mineurs : incrémenter le dernier nombre de version.
- Changement structurel conséquent : incrémenter le deuxième nombre et remettre le dernier à zéro.
- Garder un seul numéro STRPM pour les variantes multi-runtime.
- Favoriser les corrections ciblées, testables, et éviter les refactors sans rapport.
- Toujours documenter le statut réel d'un test ; un build réussi n'est pas une validation multiplayer.
- Conserver les erreurs et solutions utiles à la prévention des régressions.

## Approches rejetées ou dépréciées

- Un port UDP par mod ou fallback automatique vers un transport UDP dédié.
- Des channels contenant un pseudonyme/personne comme chaos.*.
- Scanner ProcessLists ou comparer les noms comme mécanisme principal de résolution de joueur lorsque ProxyResolver est disponible.
- Utiliser un FormID dynamique local comme identité réseau.
- Faire parsing/allocations/callbacks lourds dans le VEH.
- Faire dépendre les consommateurs de signatures/adresses internes STR.
- Considérer inventory-service comme release-ready sur la seule base d'un build.

## Sources de cette consolidation

Confirmé par le dépôt : code source, README historique, CMake, scripts de build, workflow GitHub, FOMOD, relay Lua et historique Git.

Confirmé par les échanges de projet disponibles dans cette session : préférences de versionnement, refus du transport UDP dédié, neutralité des noms de channels, répartition de responsabilité STRPM/consommateurs et validations précédemment effectuées.

Limites : aucune interface de cette session ne donne accès à un éventuel état local non commité du clone Windows ni à une mémoire locale privée de Codex non exposée. Ces éléments ne sont donc pas prétendus récupérés. À chaque reprise, git status local reste obligatoire.
