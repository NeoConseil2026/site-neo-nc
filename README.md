# Site web de Néo Conseil (www.neo.nc)

Ce dépôt contient le site de Néo Conseil, tel qu'il est publié. Netlify le met en ligne automatiquement à chaque modification enregistrée ici.

## Comment modifier le site

1. Demander la modification à Claude, en français (par exemple « retire X de la page Équipe » ou « change le numéro de téléphone »), en lui indiquant ce dépôt : `NeoConseil2026/site-neo-nc`.
2. Claude modifie les fichiers, vérifie le rendu et enregistre la modification ici.
3. Netlify publie la nouvelle version en une à deux minutes.

Chaque modification reste dans l'historique (onglet « Commits »), avec son auteur, et peut être annulée.

## Contenu du dépôt

- `site/` : le site prêt à publier (pages HTML, images, données).
- `netlify.toml` : indique à Netlify de publier le dossier `site`.
- `CLAUDE.md` : consignes techniques pour Claude.

## Origine

Le site a été réalisé par La Fabrik (Gatsby 2) et livré compilé, sans ses sources, en décembre 2026. Il a été corrigé en décembre 2026 : police des titres, carte de la page Contact (OpenStreetMap), mentions légales (hébergeur Netlify), page Équipe.
