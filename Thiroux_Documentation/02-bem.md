# README - Le SCSS pour les nuls

---

## La méthode BEM

La méthode BEM est une convention la plus populaire.
Cela sert à structurer notre façon de coder.

- Bloc : un élément qui est indépédant / qui fonctionne seul
  - ex : une card peut être n'importe où sur le site, elle aura le même style
- Elément : un élement qui dépend d'un bloc
  - ex : une image dans une card va dépendre de la card pour son style
- Modifier : élément qui a un état
  - ex : lors de la navigation sur le site, on veut savoir sur quelle page on est, on donnera donc une classe supplémentaire à notre élément qui permettra de lui donner un style particulier.

  ### Synthaxe

  Pour nommer les classes, on utilise "\_\_" (double underscore) pour les élements et "--" (double tirets) pour les modifiers

  ```html
  <header>
    <nav class="header__nav">
      <ul>
        <li><a class="header__nav__link header__nav__link--active">Lien</a></li>
        <li><a class="header__nav__link">Lien</a></li>
        <li><a class="header__nav__link">Lien</a></li>
      </ul>
    </nav>
  </header>
  ```

  > Ici le header est un bloc indépendant, la navigation est un élément de header et les liens sont des éléments de la navigation. Le premier lien est un modifier.

---

[⬅ Précédent : SCSS](./01-SCSS.md) | [Suivant : Utilisations SCSS ➡](./03-utilisation-SCSS.md)
