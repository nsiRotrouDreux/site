# Créer un petit site web (HTML & CSS)

*Cours NSI Première, thème « Interactions entre l’homme et la machine sur le Web ». Durée conseillée : 3 séances de 2 h (cours + TP).*

## Objectifs

À la fin du cours, l’élève sait :

- expliquer ce qui se passe quand on ouvre une page web ;
- écrire une page HTML structurée ;
- créer des liens entre plusieurs pages ;
- mettre en forme avec CSS ;
- construire un menu de navigation (horizontal, puis déroulant) ;
- réaliser un petit site de 3 à 4 pages.

**Matériel :** un éditeur de texte (VS Code, Notepad++, Thonny…) et un navigateur (Firefox, Chrome…).

## 1. Comment fonctionne le Web ?

Quand on tape une adresse dans le navigateur :

1. le **client** (le navigateur) envoie une **requête HTTP** à un **serveur** ;
2. le serveur renvoie un **fichier** (souvent `.html`) ;
3. le navigateur **lit** ce fichier et **affiche** la page.

Une page web est composée de trois langages :

| Langage | Rôle |
| --- | --- |
| **HTML** | le **contenu** et la **structure** (titres, paragraphes, liens, images) |
| **CSS** | l’**apparence** (couleurs, tailles, positions) |
| **JavaScript** | le **comportement** (interactions), vu plus tard |

Dans ce cours : **HTML + CSS** uniquement.

## 2. Préparer le travail

Créer un dossier `monsite/` contenant :

```
monsite/
├── index.html
├── style.css
└── images/
```

**Règles :** pas d’espaces ni d’accents dans les noms de fichiers, tout en minuscules, un seul dossier pour tout le site.

## 3. Ma première page HTML

Fichier `index.html` :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Mon premier site</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <h1>Bienvenue sur mon site</h1>
  <p>Je suis en première NSI et je découvre le HTML.</p>

</body>
</html>
```



### Anatomie d’une page

- `<head>` : informations sur la page (titre de l’onglet, lien vers le CSS). **Rien n’y est affiché.**
- `<body>` : tout ce qui est **visible**.
- Une **balise** s’ouvre `<p>` et se ferme `</p>`. Le contenu est entre les deux.
- Une **balise** peut avoir des **attributs** : `<a href="page.html">` (ici `href` est l’attribut).

## 4. Les balises essentielles

| Balise | Rôle | Exemple |
| --- | --- | --- |
| `<h1>` à `<h6>` | titres (du plus important au moins important) | `<h2>Mes loisirs</h2>` |
| `<p>` | paragraphe | `<p>Du texte.</p>` |
| `<a>` | lien | `<a href="contact.html">Contact</a>` |
| `<img>` | image | `<img src="images/chat.jpg" alt="Un chat">` |
| `<ul>` / `<li>` | liste à puces | voir ci-dessous |
| `<ol>` / `<li>` | liste numérotée | idem |
| `<strong>` / `<em>` | gras / italique | `<strong>important</strong>` |
| `<div>` | bloc neutre pour regrouper | `<div class="carte">…</div>` |

### Liste

```html
<ul>
  <li>Python</li>
  <li>HTML</li>
  <li>CSS</li>
</ul>
```

### Lien et image

```html
<a href="https://www.wikipedia.org">Aller sur Wikipédia</a>
<img src="images/photo.jpg" alt="Description de la photo">
```

- `<img>` n’a **pas de balise fermante**.
- L’attribut `alt` est **obligatoire** : il décrit l’image (accessibilité).

## 5. Relier plusieurs pages

Un site, c’est plusieurs fichiers `.html` reliés par des liens.

```
monsite/
├── index.html
├── loisirs.html
├── contact.html
└── style.css
```

Dans `index.html` :

```html
<a href="loisirs.html">Mes loisirs</a>
```

Dans `loisirs.html`, penser à un lien de retour :

```html
<a href="index.html">Retour à l’accueil</a>
```

**Chemin relatif :** `href="loisirs.html"` signifie « dans le même dossier que la page actuelle ». Pour un fichier dans un sous-dossier : `href="pages/loisirs.html"`.

## 6. Mettre en forme avec CSS

Fichier `style.css`. Une règle CSS a toujours la même forme :

```css
selecteur {
  propriete: valeur;
}
```

Exemple :

```css
body {
  font-family: Arial, sans-serif;
  background-color: #f4f4f4;
  margin: 0;
}

h1 {
  color: #2c3e50;
  text-align: center;
}

p {
  line-height: 1.6;
}
```

### Les sélecteurs

| Sélecteur | Cible | Exemple |
| --- | --- | --- |
| `p` | toutes les balises `<p>` | `p { color: gray; }` |
| `.carte` | tous les éléments avec `class="carte"` | `.carte { border: 1px solid black; }` |
| `#entete` | l’élément avec `id="entete"` (unique) | `#entete { height: 100px; }` |

Dans le HTML : `<div class="carte">…</div>`.

### Propriétés à connaître

| Propriété | Effet |
| --- | --- |
| `color` | couleur du texte |
| `background-color` | couleur de fond |
| `font-size` | taille du texte (`18px`) |
| `margin` | espace **à l’extérieur** d’un élément |
| `padding` | espace **à l’intérieur** d’un élément |
| `border` | bordure (`2px solid black`) |
| `width` | largeur (`300px`, `50%`) |
| `text-align` | alignement (`left`, `center`, `right`) |

## 7. Le menu de navigation

### 7.1 Menu horizontal simple

HTML (à copier dans **chaque** page) :

```html
<nav>
  <ul class="menu">
    <li><a href="index.html">Accueil</a></li>
    <li><a href="loisirs.html">Loisirs</a></li>
    <li><a href="contact.html">Contact</a></li>
  </ul>
</nav>
```

CSS :

```css
.menu {
  list-style: none;      /* enlève les puces */
  margin: 0;
  padding: 0;
  display: flex;         /* éléments côte à côte */
  background-color: #2c3e50;
}

.menu a {
  display: block;
  padding: 15px 25px;
  color: white;
  text-decoration: none;
}

.menu a:hover {
  background-color: #34495e;
}
```

### 7.2 Menu déroulant

On place une **liste dans un élément de liste** :

```html
<li>
  <a href="#">Cours</a>
  <ul class="sous-menu">
    <li><a href="python.html">Python</a></li>
    <li><a href="html.html">HTML / CSS</a></li>
  </ul>
</li>
```

CSS à ajouter :

```css
.menu li {
  position: relative;        /* repère pour le sous-menu */
}

.sous-menu {
  display: none;             /* caché par défaut */
  position: absolute;        /* ne décale pas le reste */
  top: 100%;                 /* juste sous le parent */
  left: 0;
  min-width: 160px;
  list-style: none;
  margin: 0;
  padding: 0;
  background-color: #34495e;
}

.menu li:hover .sous-menu {
  display: block;            /* visible au survol */
}
```

## 8. Organiser le contenu d’une page

HTML propose des balises qui décrivent le rôle de chaque zone :

```html
<body>
  <header> … titre du site … </header>
  <nav> … menu … </nav>
  <main> … contenu principal … </main>
  <footer> … © 2026 – Mon nom … </footer>
</body>
```

Un exemple de mise en forme simple pour centrer le contenu :

```css
main {
  max-width: 800px;
  margin: 20px auto;   /* auto = centré horizontalement */
  padding: 0 20px;
}

footer {
  text-align: center;
  padding: 20px;
  color: gray;
}
```

## 9. Erreurs fréquentes

| Problème | Cause probable |
| --- | --- |
| Le CSS ne s’applique pas | mauvais nom dans `<link href="style.css">` ou fichier dans un autre dossier |
| La page n’a pas changé | oubli d’**enregistrer** ou d’**actualiser** (F5) |
| Image absente | mauvais chemin, majuscule/minuscule, extension fausse |
| Tout est « cassé » après un ajout | balise non fermée (`</p>`, `</div>`…) |
| Caractères bizarres (Ã©) | oubli de `<meta charset="UTF-8">` ou fichier non enregistré en UTF-8 |
| Le menu reste vertical | `display: flex` oublié sur `.menu` |
| Le sous-menu est toujours visible | `display: none` oublié sur `.sous-menu` |

**Réflexe de debug :** ouvrir les outils du navigateur avec **F12** pour inspecter la page.

## 10. TP guidé (séance 1 à 3)

### Séance 1 : une page

1. Créer le dossier `monsite/` et le fichier `index.html`.
2. Écrire un titre, deux paragraphes, une liste et une image.
3. Créer `style.css` et changer la police, la couleur du titre et le fond.

### Séance 2 : plusieurs pages et menu

1. Créer `loisirs.html` et `contact.html`.
2. Ajouter le menu horizontal dans **les trois pages**.
3. Styliser le menu en CSS.

### Séance 3 : finitions

1. Ajouter un **menu déroulant** (par exemple sous « Loisirs »).
2. Utiliser `<header>`, `<main>`, `<footer>`.
3. Vérifier que tous les liens fonctionnent.

## 11. Projet : mon mini-site

**Sujet libre** (un sport, un jeu, un groupe de musique, un métier, un projet personnel…).

**Cahier des charges :**

- 3 pages minimum, reliées par un menu commun ;
- un menu déroulant ;
- au moins une image avec `alt`, une liste et un lien externe ;
- une feuille de style **unique** `style.css` ;
- un site propre : noms de fichiers corrects, code indenté.

**Grille d’évaluation (sur 20) :**

| Critère | Points |
| --- | --- |
| Structure HTML correcte (`head`, `body`, balises fermées) | 4 |
| Navigation entre les pages fonctionnelle | 4 |
| Menu horizontal et déroulant | 4 |
| Mise en forme CSS soignée et cohérente | 4 |
| Contenu pertinent, orthographe, propreté du code | 4 |

## 12. À retenir

- **HTML** = structure et contenu ; **CSS** = apparence.
- Une balise s’ouvre et se ferme ; les attributs vont dans la balise ouvrante.
- Un site = plusieurs fichiers reliés par des `<a href="…">`.
- Une règle CSS : `selecteur { propriete: valeur; }`.
- Un menu = une liste `<ul>` mise en forme avec CSS ; un sous-menu = une liste dans une liste.
- En cas de problème : enregistrer, actualiser, vérifier les chemins et ouvrir F12.

## Pour aller plus loin

- Rendre le site adaptable aux téléphones (`@media`, `meta viewport`).
- Créer un formulaire (`<form>`, `<input>`) 
- Ajouter un peu de JavaScript (bouton, calcul, changement de thème).
