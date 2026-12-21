# Liste officielle des Plateformes Agréées (PA) DGFiP : Open Data (CSV & JSON)

Jeu de données propre et normalisé de la liste officielle des **159 Plateformes Agréées** (anciennement PDP) publiée par la Direction générale des Finances publiques (DGFiP) pour la réforme de la facturation électronique en France (2026-2027).

> **Dernière mise à jour :** `2026-12-21` · **Nombre d'opérateurs :** `159`  
> **Source primaire :** [impots.gouv.fr](https://www.impots.gouv.fr/je-consulte-la-liste-des-plateformes-agreees) (enrichissement SIREN via data.gouv.fr)

## Fichiers disponibles

| Fichier | Format | Usage recommandé |
| --- | --- | --- |
| `data/plateformes-agreees.csv` | CSV (RFC 4180, UTF-8 avec BOM) | Excel, Google Sheets, pandas, R, DuckDB |
| `data/plateformes-agreees.json` | JSON structuré | Applications web, APIs, scripts Node.js / Python |
| `CHANGELOG.md` | Markdown | Historique daté des entrées, retraits et renommages |

- **Dernier mouvement (2026-12-21) :** Depuis sa mise à jour du 18 décembre 2026, impots.gouv.fr ne publie plus la liste séparée des opérateurs en attente de tests d'interopérabilité et conserve uniquement les 159 Plateformes Agréées ayant validé l'ensemble des tests.
- **Note sécurité CSV :** par sécurité tableur (Excel / Google Sheets), les cellules CSV commençant par `@`, `=`, `+` ou `-` (ex. `@GP`) sont préfixées d'une apostrophe (`'`). Utilisez `data/plateformes-agreees.json` pour les chaînes brutes exactes.

## Outils gratuits associés (sans inscription)

Ce dataset est maintenu chaque semaine par **[Comparateur Plateformes Agréées](https://comparateur-plateformes-agreees.fr/)** :

- [Annuaire interactif & Journal DGFiP](https://comparateur-plateformes-agreees.fr/plateformes-agreees/#journal-dgfip) (recherche instantanée par nom, SIREN ou SIRET)
- [Vérificateur PA DGFiP](https://comparateur-plateformes-agreees.fr/verifier-plateforme-agreee/) (contrôle rapide d'immatriculation)
- [Inspecteur Factur-X 100 % local](https://comparateur-plateformes-agreees.fr/inspecteur-factur-x/) (vérifie un PDF Factur-X dans votre navigateur sans envoi serveur)
- [Calculateur de vrai coût sur 12 mois](https://comparateur-plateformes-agreees.fr/calculateur-cout/)

## Exemple d'utilisation rapide

```bash
curl -sL "https://raw.githubusercontent.com/comparateur-plateformes-agreees/registre-plateformes-agreees-dgfip/main/data/plateformes-agreees.json" | jq '.totalCount'
```

## Licence et attribution

- **Données publiques DGFiP :** Licence Ouverte 2.0 (Etalab) pour les données publiques DGFiP.
- **Normalisation et historique :** librement réutilisable avec citation de la source primaire (`impots.gouv.fr`) et un lien d'attribution vers [https://comparateur-plateformes-agreees.fr/plateformes-agreees/](https://comparateur-plateformes-agreees.fr/plateformes-agreees/).
- **Contact / signalement d'anomalie :** contact@comparateur-plateformes-agreees.fr
