# README - Le SCSS pour les nuls

---

## Architecture SCSS

Maintenant qu'on a vu les variables, les mixins et les functions en SCSS, on va voir comment on organise tout ce bazar .

Les variables, les mixins et les functions n'existent pas tel quel dans le code CSS. Ils n'ont pas besoin d'être transformé en fichier CSS . On doit donc les rendre 'abstract' (abstrait). C'est à dire qu'ils ne seront pas transformé en fichier CSS. Pour qu'un fichier soit abstract, on doit donc mettre un '\_' (un underscore) devant le nom.

Généralement, chacun doit être dans un fichier différent.
On aurait donc un fichier `style.scss` pour le style, un fichier `_variable.scss` pour toutes les variables, un fichier `_mixin.scss` pour toutes les mixins et un fichier `_function.scss` pour toutes les fonctions.

C'est un sacré bazar avec tous ces fichiers . Et n'oublions pas que si c'est un gros site, on aura plusieurs fichiers de style.

Tous les fichiers abstracts doivent être dans un dossier `abstract` dans le dossier `assets/scss`

```
assets/
├── css/
|   └── style.css
└── scss/
    ├── style.scss
    └── abstract/
        ├── _variable.scss
        ├── _functions.scss
        └── _mixins.scss

```

**Mais alors comment on utilise un fichier dans un autre ?**

> On importe nos fichiers avec des `@use` ou `@forward`.

### @use VS @forward

`@use` permet d'importer les fichiers abstracts, par exemple dans nos fichiers style: ` @use "../abstracts" as *;`
En utilisant l'alias `*`, cela nous permet de ne pas écrire d'où vient notre variables.

- ex : ` @use "../abstracts/variable";` nous forcerait d'écrire `$variable.couleur`. Si on utilise ` @use "../abstracts/variable" as *;`, on peut simplement appeler `$couleur`.

```scss
// dans ./style.scss
@use "./variable" as *;
@use "./mixin" as *;
@use "./function" as *;
```

> Ca peut faire beaucoup d'import pour un fichier style :

`@forward` permet de faire le lien entre les fichiers abstraits et les fichiers de styles.

> On crée un fichier `_index.scss` dans abstracts pour mettre tous les `@forward` nécessaire.

```scss
// dans ./abstracts/_index.scss
@forward "variables";
@forward "mixins";
```

> On n'a qu'à importer le fichier `_index.scss` dans chaque fichier style.

---

[⬅ Précédent : Utilisation SCSS](./03-utilisation-SCSS.md) | [Suivant : Sommaire ➡](./README.md)
