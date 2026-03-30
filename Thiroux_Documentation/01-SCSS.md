# README - Le SCSS pour les nuls

---

## Qu'est ce que le SCSS ?

Le SCSS n'est rien de plus que du CSS amélioré, il permet de coder plus vite et d'avoir un temps de chargement du site plus rapide. Il nous offre des fonctionnalités très appréciable que le CSS classique n'a pas.

Le CSS classique est très répititif, il faut également savoir quoi cibler.
Le plupart du temps, on cible mal :

- Soit on cible pas assez précisément donc notre style n'est pas appliqué à notre élement ou alors il est trop générique et modifie un élément qu'on ne voulait pas.

- Soit on cible trop et on écrit beaucoup trop de code, ce qui peut rendre un fichier CSS très long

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

  <footer>
    <nav>
      <ul>
        <li><a>Lien</a></li>
        <li><a>Lien</a></li>
        <li><a>Lien</a></li>
      </ul>
    </nav>
  </footer>
  ```

- _ex_ : on peut avoir une navigation dans le header mais également dans le footer sans pour autant qu'elles aient la même fonctionnalité ou le même style.

  ```css
  a {
    color: red;
  }
  ```

  **Rendu :**

  > Ici les liens ont une couleur rouge

  ```css
  header nav ul li a {
    color: red;
  }
  footer nav ul li a {
    color: yellow;
  }
  ```

  **Rendu :**

  > Ici les liens de la navigation du header seront rouge.
  > Et les liens de la navigation du footer seront jaune.

---

## Comment utiliser le SCSS

Le SCSS est un préprocesseur qui n'est pas lu directement par le navigateur. On doit donc l'installer au préalable.

### Installation

**Installation à partir de npm**

```bash
npm install -d sass
```

**Dans package.json, on doit rajouter un script pour que les fichiers SCSS soit directement et automatiquement transformé en fichiers CSS**

```json
"scripts": {
    "build":"sass --watch assets/scss:assets/css"
  }
```

**Et on a juste à lancer la commande pour lancer SCSS :**

```bash
npm run build
```

---

[⬅ Précédent : Sommaire](./README.md) | [Suivant : BEM ➡](./02-bem.md)
