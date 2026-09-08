# Architecture de impots-france-mcp

[Ouvrir le HTML autonome](architecture.html) · [Spécification Archify](architecture.archify.json)

Télécharger le HTML et l'ouvrir localement dans un navigateur : GitHub affiche son code et ne l'exécute pas. Aucun hébergement supplémentaire n'est nécessaire.

Vue compacte des composants du dépôt au commit `b0b965c13cadf5c167725442b366a4dd5c494acb`. Les flèches représentent les opérations indiquées, pas une preuve de déploiement ni un graphe exhaustif des appels. Les composants secondaires sans flèche complètent l'inventaire ; leurs liens détaillés restent dans les sources ci-dessous.

Architecture du code, sans vérification du service déployé ni validation juridique des résultats. Les registres embarqués ont leur propre période de validité.

Le texte du diagramme est en français. Les commandes fixes du Viewer et l'attribut HTML `lang` restent en anglais, langue de repli d'Archify 2.17. Affichage statique initial, thèmes clair et sombre ; aucune animation activée.

![Aperçu de la carte](architecture-preview.png)

## Sources vérifiées

| Composant | Source au commit de référence |
| --- | --- |
| Client MCP | [edge/src/index.ts:1–9](https://github.com/murillo-consulting/impots-france-mcp/blob/b0b965c13cadf5c167725442b366a4dd5c494acb/edge/src/index.ts#L1-L9) |
| Contrôle Access | [edge/src/index.ts:38–46](https://github.com/murillo-consulting/impots-france-mcp/blob/b0b965c13cadf5c167725442b366a4dd5c494acb/edge/src/index.ts#L38-L46) |
| Serveur MCP | [edge/src/server.ts:39–47](https://github.com/murillo-consulting/impots-france-mcp/blob/b0b965c13cadf5c167725442b366a4dd5c494acb/edge/src/server.ts#L39-L47) |
| WebAssembly | [crates/fiscal-wasm/src/lib.rs:5–13](https://github.com/murillo-consulting/impots-france-mcp/blob/b0b965c13cadf5c167725442b366a4dd5c494acb/crates/fiscal-wasm/src/lib.rs#L5-L13) |
| Moteur fiscal Rust | [crates/fiscal-core/src/engine.rs:67–75](https://github.com/murillo-consulting/impots-france-mcp/blob/b0b965c13cadf5c167725442b366a4dd5c494acb/crates/fiscal-core/src/engine.rs#L67-L75) |
| Registres TOML | [crates/fiscal-core/src/registry.rs:38–46](https://github.com/murillo-consulting/impots-france-mcp/blob/b0b965c13cadf5c167725442b366a4dd5c494acb/crates/fiscal-core/src/registry.rs#L38-L46) |

## Reproduction

Prérequis : Node.js et le skill [Archify](https://github.com/tt-a1i/archify), version 2.17 (MIT). Depuis la racine du dépôt, remplacer `<ARCHIFY>` par le répertoire du skill installé :

```text
rtk node <ARCHIFY>/bin/archify.mjs validate architecture docs/architecture/architecture.archify.json --repo-root . --quality showcase --json
rtk node <ARCHIFY>/bin/archify.mjs deliver architecture docs/architecture/architecture.archify.json docs/architecture/architecture.html --repo-root . --quality showcase --json
rtk node <ARCHIFY>/bin/archify.mjs visual-check docs/architecture/architecture.html --json
```

La révision source doit être présente dans le clone pour vérifier les références. Après une modification du JSON, relancer les trois commandes puis inspecter les captures des deux thèmes. Ne pas éditer le HTML généré.

## Vérifications et limites

Validation et livraison : **9/9 contrôles showcase**, zéro erreur et zéro avertissement. Le reçu portable `acceptance.json` lie les octets exacts aux contrôles et distingue la preuve navigateur de la revue des images.

Les tests applicatifs ne sont pas relancés : seuls le JSON, le HTML, les preuves documentaires et le lien du README changent. Cette documentation n'établit pas la santé d'un service, la sécurité d'une installation ni une conformité réglementaire.

Retour arrière : retirer le lien du README et les cinq fichiers de cette documentation, ou révoquer son commit. Aucun changement applicatif ou déploiement n'est associé.
