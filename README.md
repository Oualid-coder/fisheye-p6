# FishEye

Site statique présentant des photographes indépendants et leurs réalisations. Le README d'origine du dépôt l'identifie comme le « P6 – Parcours Front-end ».

## Fonctionnalités

**Page d'accueil (`index.html`)**

- Liste des photographes générée en JavaScript à partir de `data/photographers.json` (portrait, nom, ville, slogan, tarif journalier).
- Un clic sur une carte ouvre `photographer.html?id=<id>`.

**Page photographe (`photographer.html`)**

- En-tête de profil : nom, ville, slogan, portrait.
- Galerie des médias du photographe (images et vidéos `.mp4`).
- Menu « Trier par » : Titre, Popularité (nombre de likes), Date.
- Likes : un clic sur le cœur ajoute un like, un second le retire ; le total est affiché dans un encart fixe avec le tarif journalier.
- Lightbox : média agrandi avec son titre, boutons précédent / suivant / fermer, navigation au clavier (flèches gauche et droite, Échap).
- Modale de contact : champs prénom, nom, e-mail et message. Le prénom, le nom et le format de l'e-mail sont vérifiés à la soumission. Aucune donnée n'est envoyée à un serveur : les valeurs sont affichées dans la console puis la modale se ferme.

Les éléments générés portent des attributs d'accessibilité (`alt`, `aria-label`, `aria-expanded`, `aria-hidden`, `role`).

## Stack

- HTML5, CSS3
- JavaScript natif (aucune dépendance, aucun bundler, pas de `package.json`)
- Données locales au format JSON, chargées avec `fetch`
- Police DM Sans chargée depuis Google Fonts
- Fichier de configuration ESLint (`.eslintrc.js` : indentation de 4 espaces, fins de ligne Unix)

## Architecture

```
.
├── index.html                  # Page d'accueil : liste des photographes
├── photographer.html           # Page d'un photographe (paramètre ?id=)
├── css/
│   ├── style.css               # Styles communs, importe photographer.css
│   └── photographer.css        # Styles de la page photographe
├── data/
│   └── photographers.json      # Photographes et médias
├── scripts/
│   ├── pages/
│   │   ├── index.js            # Chargement et affichage de la liste
│   │   └── photographer.js     # Profil, galerie, tri, likes, lightbox
│   ├── factories/
│   │   ├── photographer.js     # Carte d'un photographe (accueil)
│   │   ├── profile.js          # Bloc d'informations du profil
│   │   ├── profilePhoto.js     # Portrait du profil
│   │   ├── photos.js           # Vignette d'un média (image ou vidéo)
│   │   ├── price-likes.js      # Encart total des likes + tarif
│   │   └── tri.js              # Menu déroulant de tri
│   └── utils/
│       └── contactForm.js      # Modale de contact et validation
├── assets/                     # Logo, icônes, portraits et médias
└── .eslintrc.js
```

## Installation

Aucune dépendance à installer.

```bash
git clone https://github.com/Oualid-coder/fisheye-p6.git
cd fisheye-p6
```

## Lancement

Les données sont chargées avec `fetch("data/photographers.json")`. La plupart des navigateurs bloquent cette requête quand la page est ouverte directement depuis le disque (`file://`) : il faut servir le dossier avec un serveur HTTP statique, quel qu'il soit. Par exemple :

```bash
python3 -m http.server 8000
```

Puis ouvrir `http://localhost:8000/index.html`.

## Tests

Le dépôt ne contient aucun test automatisé.

## Points à confirmer

- Le cadre exact du projet (formation, cahier des charges) n'apparaît pas dans le code ; seul l'intitulé « P6 – Parcours Front-end » y figure.
- ESLint est configuré mais n'est déclaré nulle part comme dépendance : la version utilisée et la commande de lint ne sont pas définies dans le dépôt.
- Le niveau de conformité en accessibilité n'est documenté par aucun rapport d'audit dans le dépôt.
- Les feuilles de style ne contiennent aucune media query : le comportement sur mobile est à vérifier.
