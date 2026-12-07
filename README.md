# Journal archivé

Les billets, leurs permaliens datés, le flux et la page 404 restent consultables dans cette branche d’archive. La branche publiée `master` conserve le renvoi vers [anisayari.com](https://anisayari.com/). Ne pas la remplacer par cette copie historique. Les liens externes et le contenu du journal datent de sa publication.

Thème [Beautiful Jekyll](https://github.com/daattali/beautiful-jekyll), © 2016 Dean Attali. Voir [LICENSE](LICENSE). La recette Docker obsolète est retirée : une seule construction Ruby est maintenue.

## Reconstituer le rendu hors publication

Sous Linux, avec Ruby 3.2.3 et Bundler (version en fin de `Gemfile.lock`) :

```sh
export BUNDLE_FROZEN=true BUNDLE_PATH="$HOME/.cache/jekyll-archive"
bundle install
bundle exec jekyll build --trace
find _site -type f \( -name '*.html' -o -name '*.xml' \) | LC_ALL=C sort
```

Le verrou fixe les dépendances du rendu local. Comparer les routes, pas les horodatages du flux. Cette recette d’archive n’expose aucun serveur. GitHub Pages peut utiliser sa propre chaîne. L’ancienne documentation du thème figure dans la révision `cbc3e8b6818f7939673a23d562c030e30c95ca36`.
