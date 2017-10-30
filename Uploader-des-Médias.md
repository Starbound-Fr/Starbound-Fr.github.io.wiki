# Emplacement des Uploads
`/Assets/uploads/ANNEE/MOIS` Si ce dossier n'existe pas, créez le.

# Usage dans un article ou une page
`{{site.asset_path.uploads}}/ANNEE/MOIS/NOM_FICHIER.EXT`

dans le YAML (header de page) l'utilisation de variable est pour le moment impossible donc utilisez : 

`/Assets/uploads/ANNEE/MOIS/NOM_FICHIER.EXT`

# Règle globales
## Images
Utilisez des jpeg en progressif autant que possible.

Syntaxe markdown : `![alt text]({{site.asset_path.uploads}}/ANNEE/MOIS/NOM_FICHIER.EXT)`

dimension des images de cover : **620px × 350px** ça permet qu'elles passent bien en pour les deux formats de cover

## Vidéo
préférez les mp4

Syntaxe markdown et html : 

```html
<video controls>
  <source src="{{site.asset_path.uploads}}/ANNEE/MOIS/NOM_FICHIER.EXT)">
  Your browser does not support the video tag.
</video>
```

## Audiohtml
preferez les mp3

Syntaxe markdown et html : 

```html
<audio controls>
  <source src="{{site.asset_path.uploads}}/ANNEE/MOIS/NOM_FICHIER.EXT)">
  Your browser does not support the audio element.
</audio>
```