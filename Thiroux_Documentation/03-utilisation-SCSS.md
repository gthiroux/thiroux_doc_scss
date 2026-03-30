# README - Le SCSS pour les nuls

---

## Ecrire en SCSS

Il est possible d'imbriquer les blocs les uns dans les autres en utilisant '&' au début de la ligne, ce qui n'est pas possible en CSS classique. '&' permet de faire un copier-coller du nom de l'élément précédent.

```html
<header>
  <nav>
    <ul>
      <li><a>Lien</a></li>
      <li><a>Lien</a></li>
      <li><a>Lien</a></li>
    </ul>
  </nav>
</header>
```

```scss
header {
  & nav {
    & ul {
      background: red;
    }
  }
}
```

**Le navigateur le lira de la façon suivante en css :**

```css
header nav ul {
  background: red;
}
```

> On évite alors les répétitions de classes pour changer des éléments qui sont dans le même bloc.

---

## Les variables SCSS

Les variables sont très utiles pour éviter d'avoir à répéter des milliers de fois la même chose et permet de ne change la valeur qu'une seule fois, plutôt qu'à chaque fois où on l'aurait utilisé.

> ⚠️ Les variables SCSS sont remplacés par leur valeur dans le code CSS.

Pour écrire une variable SCSS, rien de plus simple : `$nom_variable : valeur;`

```scss
$color-bg: #0a0a0a;
$font-main:
  "Segoe UI",
  system-ui,
  -apple-system,
  sans-serif;
$space-sm: 0.75rem;
```

---

## Les mixins SCSS

Les mixins permet de copier-coller des morceaux de code qui sont réutilisables.

Pour écrire une mixin SCSS :
`@mixin nom_mixin { code; };`

Le meilleur exemple est pour faire du responsive :

```scss
@mixin tablet {
  @media (min-width: 768px) {
    @content;
  }
}
```

---

## Les fonctions SCSS

Les fonctions renvoient une valeur, comparé aux mixins qui renvoient plusieurs lignes de codes.

Pour écrire une fonction SCSS :
`@function nom_fonction { @return valeur; }`

Le meilleur exemple est lorsqu'on doit convertir une valeur pour garder le même espacement entre les éléments :

```scss
@function rem($px) {
  @return $px / 16px * 1rem;
}
```

---

## Les listes et map SCSS

Les listes et map permettent de stocker plusieurs valeurs dans la même variables.

Un des meilleur exemple est lorque je dois créer toutes mes variables pour les tailles de textes. Les listes/map peuvent être combinés avec les boucles pour générer du code CSS répétitif en peu de ligne.

**Pour créer une liste** : `$tailles: 8px, 16px, 24px, 32px;`.
On accède à une valeur en utilisant la fonction primitive de CSS `nth(nom_list, index)`. `nth(nom_list, index)` prend donc le nom de la liste et l'index de la valeur voulue.

> ⚠️ Les listes ne commencent pas à l'index 0 comme les tableaux en JS. On commence à l'index 1, donc pour avoir le premier élément : `$premiere: nth($tailles, 1);`.

**Pour créer un map** : `$tailles:('sm': 8px,'md': 16px, 'lg': 24px,);`.
On accède à une valeur en utilisant la fonction primitive de CSS `map-get(nom_list, key)`. `map-get(nom_list, key)` prend donc le nom de la liste et la clé de la valeur voulue.

---

## Les boucles SCSS

Les boucles permettent de générer du code CSS plus rapidement et en peu de ligne. On peut les combiner ou non avec une liste / map.

Il existe plusieurs boucles :

- Boucle For :
  On fait une boucle un certain nombre de fois, ce qui crée le nombre de fois le code.

  Pour écrire une boucle for en SCSS :

  ```scss
  @for $i from 1 through 4 {
    .col-#{$i} {
      width: 25% * i;
    }
  }
  ```

  > Ici on boucle de 1 à 4 inclus, il y aura donc 4 morceaux de code en CSS . Le `#{$i}` permet d'écrire le nombre que prend i, on appelle ça une interpolation.

  **Rendu CSS :**

  ```css
  .col-1 {
    width: 25%;
  }
  .col-2 {
    width: 50%;
  }
  .col-3 {
    width: 75%;
  }
  .col-4 {
    width: 100%;
  }
  ```

- Boucle Each :
  On fait une boucle sur la longueur d'une liste/ map, ce qui crée le nombre de fois le code.

  Pour écrire une boucle each en SCSS :

  ```scss
  $couleurs: rouge, bleu, vert;

  @each $couleur in $couleurs {
    .texte-#{$couleur} {
      color: $couleur;
    }
  }
  ```

  > Ici on boucle sur la longueur de`$couleurs`, il y aura donc 3 morceaux de code en CSS . Le `#{$couleur}` permet d'écrire la couleur à chaque itération, on appelle ça une interpolation.

  **Rendu CSS :**

  ```css
  .texte-rouge {
    color: rouge;
  }
  .texte-bleu {
    color: bleu;
  }
  .texte-vert {
    color: vert;
  }
  ```

  ***

  ## Les conditions SCSS

      Les conditions sont comme en logique utile pour vérifier une condition et ainsi changer le comportement.

      Pour ça, on utilise le `@if`, `@else if` et `@else`.
      Le meilleur exemple est si on souhaite utilisé le même design sur plusieurs site en changeant juste les couleurs. Ou bien pour le thème sombre.
      ```scss
        @mixin theme($mode) {
        @if $mode == 'dark' {
        background: #1a1a1a;
        color: white;
        } @else if $mode == 'light' {
        background: white;
        color: #1a1a1a;
        } @else {
        background: grey;
        }
        }

        ```

> On crée donc une variable dans le fichier style qui sera utilisé pour la condition, ici `$mode`.

---

[⬅ Précédent : BEM](./02-bem.md) | [Suivant : Architecture ➡](./04-architecture.md)
