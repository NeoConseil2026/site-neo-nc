# Consignes pour modifier le site neo.nc

Le site est une sortie Gatsby 2 compilée, sans les sources. Il n'y a pas de build : Netlify publie `site/` tel quel (voir `netlify.toml`). Chaque push sur `main` met le site en ligne.

## Où se trouve le contenu

Chaque page existe en deux exemplaires, qui doivent rester identiques :

- `site/<page>/index.html` : la page rendue, affichée quand on ouvre l'adresse directement ;
- `site/page-data/<page>/page-data.json` : les données que Gatsby charge quand on arrive sur la page par le menu (contenu dans `result.data.markdownRemark.frontmatter.blockscollection`).

Les textes communs à tout le site (pied de page, mentions légales, politique de confidentialité, configuration) sont aussi dans `site/commons.js` et `site/page-data/sq/d/*.json`.

Toute modification de contenu doit donc être faite à la fois dans le HTML et dans le JSON correspondant, sinon la page change selon la façon d'y arriver.

## Méthode

1. Repérer le texte avec `grep -rl` dans `site/`.
2. Modifier le HTML et le JSON (avec un script Python qui vérifie le nombre de remplacements ; garder le JSON valide).
3. Vérifier en local : `python3 -m http.server` dans `site/`, puis ouvrir la page directement et via le menu (Playwright).
4. Commit en français, décrivant la modification, puis push sur `main`.

## À ne pas faire

- Ne pas renommer ni déplacer les fichiers JS ou CSS (leurs noms sont référencés partout).
- Ne pas changer la casse des fichiers de `site/static/webfonts/` (la police ne se chargerait plus).
- Ne pas ajouter de page ou de bloc d'un nouveau type : sans les sources, c'est hors de portée ; proposer plutôt une refonte.
