# Ajouter un article
Dans le dossier `_posts` [_posts](https://github.com/Starbound-Fr/Starbound-Fr.github.io/tree/master/_posts), cliquez sur le bouton `new file`.

En nom de fichier, prenez modèle sur les posts déjà existants : ANNEES-MOIS-JOURS-nom-article.EXTENSION
L'extension doit être `.html` pour une rédaction en html, `.md` ou `.markdown` pour rédiger en [kramdown](http://kramdown.gettalong.org/syntax.html)

## Entête du fichier
```
---
layout: post
author: Votre Nom D'auteur (de préférence votre username github)
title: Titre de l'article (doit refléter le nom du fichier sans la date du début)
cover: "/wp-content/uploads/2016/02/phoenix.jpg" (chemin de l'image pour l'entête)
cover_alt: cover
categories:
- News
tags:
- news
---
```

Concernant la cover (image à la une), ce serait vachement bien d'en avoir une. Voir [cette page](Uploader Des Images)

Suite à l'entête, écrivez votre article dans la syntaxe choisie lors du choix de l'extension.

-----

Quand votre article est rédigé, corrigé et enregistré, cliquez sur le bouton `new pull request`