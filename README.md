# Hockey Pool Dek

Site des formations du pool : joueurs, salaires et plafond, recrues, choix au repêchage, choix de recrues et extrapoolers.

Tout est dans `index.html`. Il n'y a ni base de données, ni installation, ni étape de compilation.

## Voir le site

Ouvrir `index.html` dans un navigateur.

## Mettre à jour après un échange

Dans `index.html`, chercher `const TEAMS`. Chaque pooler a ses listes :

- **Joueurs** : déplacer la ligne complète d'une équipe à l'autre. Les cinq valeurs sont les salaires en millions de 2026-27 à 2030-31, ou `"RFA"` / `"UFA"` quand le contrat est terminé.
- **Choix** : `"2e"` est son propre choix, `"2e de Tomy"` vient de Tomy.
- **Extrapoolers** : ajouter ` (utilisé)` après le numéro, par exemple `"#1 (utilisé)"`.

- **Transactions** : ajouter une ligne en haut de `const TRANSACTIONS` pour qu'elle paraisse dans l'historique.
- **Bourse 5 ans** : dans `const BOURSE`, changer le dernier chiffre de chaque pooler (points de 2026-27, colonne Cumulatif TOT du Marqueur) et `BOURSE_DATE`.

Changer aussi la date au bas de la page.

## Mettre en ligne

Sur Vercel : importer ce dépôt, choisir « Other » comme framework, puis déployer. Chaque modification poussée sur `main` met le site à jour.
