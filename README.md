# Mon site portfolio

Site en ligne : https://ennioevs-spec.github.io

Site statique, 2 fichiers seulement : pas de framework, rien à installer.

| Fichier | Rôle |
|---|---|
| `index.html` | Tout le texte du site (une section par partie : Profil, Formation…) |
| `style.css` | Couleurs et mise en page (les couleurs sont en haut du fichier) |
| `cv.pdf` | (optionnel) Ton CV : ajoute-le puis décommente le bouton dans `index.html` |

## Modifier le texte (depuis le navigateur)

1. Sur GitHub, ouvre `index.html` puis clique sur le crayon ✏️ (« Edit this file »).
2. Modifie le texte entre les balises, par ex. `<p>ton texte</p>`. Ne touche pas aux `< >`.
3. Clique sur **Commit changes**. Le site se met à jour en 1 à 2 minutes.

Astuce : les commentaires `<!-- ... -->` dans le fichier expliquent chaque section.
Pour ajouter un diplôme, une expérience ou un projet, copie-colle un bloc existant.

## Remplacer le CV

**Add file → Upload files**, dépose ton PDF nommé exactement `cv.pdf`, puis **Commit changes**. Ensuite, dans `index.html`, enlève `<!--` et `-->` autour de la ligne du bouton CV. Conseil : retire ton numéro de téléphone du PDF avant, le site est public.

## Changer les couleurs

Dans `style.css`, modifie `--accent` (couleur principale) et `--bg` (fond).

## Voir le site en local avant de publier (optionnel)

Télécharge le dépôt (**Code → Download ZIP**) et ouvre `index.html` dans ton navigateur.

## Publication

GitHub Pages est activé sur la branche `main`, dossier racine (**Settings → Pages**).
Chaque commit sur `main` republie le site automatiquement.
