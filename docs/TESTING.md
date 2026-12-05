# Stratégie de test

## Principe

Un build réussi prouve uniquement la compilation/packaging. Il ne prouve pas la compatibilité runtime, le réseau à deux clients, ProxyResolver, la sécurité de transaction ou la suppression du chat.

Toute affirmation de validation doit indiquer la configuration testée.

## Tests automatisés / CI

Le workflow Windows doit :
1. configurer 1.6.1170 ;
2. compiler API, bridge et diagnostic ;
3. configurer 1.7.104 ;
4. compiler les mêmes cibles ;
5. vérifier les fichiers de package/XML ;
6. produire un FOMOD public sans DLL diagnostic.

État au snapshot 2026-12-06 :
- main head 44f8519a : dernier workflow observé en échec avant compilation à cause du quoting du runtime ; aucun résultat de build de ce run ne doit être présenté comme réussi.
- inventory-service head 4e5586f : workflow observé réussi, mais cela ne valide pas l'Inventory Bridge en jeu.

## Package diagnostic

Construire avec :

~~~powershell
.\build-test-vortex.ps1
~~~

Le ZIP -test doit contenir STRPluginMessagingDiagnostic.dll pour chaque profil runtime. Le ZIP public normal ne doit pas la contenir.

## Test manuel baseline à deux clients

Préconditions :
- même version STRPM sur les deux clients ;
- STR 1.8.4 ;
- relay v4 chargé côté serveur ;
- versions Skyrim/SKSE correspondant au profil testé.

Séquence :
1. lancer serveur ;
2. lancer deux clients ;
3. connecter les deux sans provoquer de trafic consumer volontaire ;
4. attendre le bootstrap d'identité ;
5. vérifier les logs des deux côtés ;
6. envoyer un trafic diagnostic dans les deux sens ;
7. tester un chat STR ordinaire ;
8. quitter/reconnecter un client et vérifier le nettoyage/reconstruction des mappings.

Critères de validation :
- transport send/receive résolu ;
- identity heartbeat envoyé/reçu ;
- ProxyResolver mapping ready pour le joueur distant sur chaque client ;
- résolution du bon FormID dynamique local ;
- handshake diagnostic bidirectionnel ;
- enveloppes STRPM absentes de l'UI de chat ;
- chat utilisateur normal présent ;
- mappings cleared à la déconnexion puis reconstruits ;
- aucun crash/freeze lié au test.

## Tests de non-régression receiver

Sous trafic soutenu ou fragmenté :
- aucun parsing dynamique dans le VEH ;
- aucune perte silencieuse lorsque la queue fixe est pleine ;
- ordre des captures respecté ;
- callback consommateur hors VEH ;
- aucune mutation Skyrim directe depuis le callback sans scheduling.

## Matrice connue

| Version | Skyrim | SKSE | STR | Build | Runtime 2 clients | ProxyResolver | Chat suppression |
|---|---|---|---|---|---|---|---|
| 0.9.3 | profil historique | historique | 1.8.0-era | oui historique | validé | validé | validé |
| 0.10.0 | 1.6.1170 | 2.2.8 | 1.8.3 | oui | validé | validé | validé |
| 0.10.1 | 1.6.1170 | 2.2.8 | 1.8.4 | oui | validé | validé | validé |
| 0.10.1 | 1.7.104 | 2.3.1 | 1.8.4 | source/package | pending | pending | pending |
| 0.11.6 inventory-service | 1.6.1170 au minimum prévu | selon profil | 1.8.4 | CI vert | Inventory Bridge pending | baseline héritée | baseline héritée |

La ligne 0.9.3 est volontairement résumée ; consulter l'historique pour les versions exactes de runtime utilisées lors de cette validation si nécessaire.

## Inventory Bridge — plan de validation minimum

Sur inventory-service :
1. snapshot d'inventaire stable ;
2. transfert d'un objet standard P1 -> P2 ;
3. transfert inverse ;
4. objet tempéré/forge-improved ;
5. objet renommé en vérifiant casse exacte ;
6. metadata ownership/rank/CannotWear si un cas reproductible est disponible ;
7. custom enchant supporté ;
8. refus d'un item équipé ;
9. refus d'un quest item ;
10. duplicate COMMIT simulé ou rejoué sans duplication ;
11. timeout/ACK manquant après COMMIT sans ré-addition dangereuse ;
12. reconnexion/session cleanup.

Pour chaque cas, comparer inventaires avant/après et logs des deux clients.

## Avant publication

- git status propre ou modifications comprises ;
- version cohérente dans toutes les métadonnées ;
- CI verte pour les profils déclarés buildables ;
- validation runtime réellement exécutée pour tout profil présenté comme supporté ;
- FOMOD testé dans Vortex ;
- relay serveur chargé ;
- package public sans diagnostic ;
- CHANGELOG/STATUS/HANDOVER à jour ;
- aucun secret dans le diff.
