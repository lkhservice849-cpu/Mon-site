# Site LKH Service

Site statique (HTML, CSS, JavaScript sans dépendance) de LKH Service – Paul Claudio : débroussaillage, abattage d'arbres, élagage et taille de haies en Isère et alentours.
Aucun cookie, aucune ressource tierce : polices et scripts sont hébergés avec le site.

Adresse du site : https://lkhservice.com (hébergé par GitHub Pages ; l'ancienne adresse https://lkhservice849-cpu.github.io/Mon-site/ y renvoie une fois le domaine activé).

Réglages DNS du domaine chez le registraire : quatre enregistrements A sur le domaine nu (`@`) vers 185.199.108.153, 185.199.109.153, 185.199.110.153 et 185.199.111.153, et un enregistrement CNAME `www` vers `lkhservice849-cpu.github.io.` Le fichier `CNAME` à la racine du dépôt (contenu : `lkhservice.com`) active le domaine sur GitHub Pages ; cocher ensuite « Enforce HTTPS » dans Settings → Pages.

## Pages

| Fichier | Contenu |
|---|---|
| `index.html` | Accueil : ouverture « LKH Service » avec image qui s'agrandit, diaporama des services, grille des services, étapes, réalisations, maquette 3D, secteur |
| `realisations.html` | Avant / après en exemples (photos d'illustration, lieux différents) en attendant les photos de chantiers |
| `services.html` | Liste des services + questions fréquentes |
| `service-*.html` | Une page par service (5) : détail et bon à savoir |
| `tarifs.html` | Fonctionnement du devis (aucun prix affiché) |
| `a-propos.html` | Présentation et engagements |
| `zone.html` | Secteur d'intervention + vérification par code postal |
| `contact.html` | Formulaire de demande de devis |
| `mentions-legales.html`, `politique-confidentialite.html`, `cgv.html`, `accessibilite.html` | Pages légales |
| `404.html` | Page d'erreur |

- `assets/css/style.css` : styles. Les couleurs, polices et espacements sont des variables en haut du fichier (fond beige `#f6f0e9`, texte brun `#3f3932`, accent vert forêt `#2f4a3a`)
- `assets/js/main.js` : menu, ouverture, diaporama, apparitions au défilement, comparateurs, formulaire
- `assets/js/scene.js` : maquette 3D interactive de l'accueil (canvas, sans bibliothèque). Réglages possibles par attributs `data-yaw`, `data-t`, `data-zoom`, `data-target`, `data-static` (rendu d'images fixes).
- `assets/img/photos/` : photos libres de droits (banque d'images Pexels, licence Pexels : usage commercial gratuit, attribution non obligatoire). Elles illustrent les métiers et ne représentent pas des chantiers de LKH Service (mention dans les mentions légales). Pour mettre une photo à vous à la place, gardez le même nom de fichier et les mêmes proportions.
- `assets/img/photos/avant-apres/` : paires avant/après d'illustration (Pexels), au format 4:5 (900 × 1125), nommées `haies-avant.webp`, `haies-apres.webp`, etc.
- `assets/fonts/` : Archivo (texte et titres) et Fraunces (logo), licence SIL OFL

## Reste à compléter

- **Médiateur de la consommation** (obligatoire pour la clientèle de particuliers, art. L.612-1 du Code de la consommation) : nom, adresse et site dans `mentions-legales.html` et `cgv.html` (zones surlignées en jaune).
- **Photos de chantiers** : les paires avant/après (accueil, page Réalisations, pages services) sont des exemples où l'avant et l'après ne montrent pas le même lieu. Pour mettre vos chantiers, remplacer les fichiers de `assets/img/photos/avant-apres/` par vos photos (même nom, format portrait 4:5), puis retirer la mention « Exemple en photos d'illustration » dans le générateur.
- **Avis clients** : aucun pour l'instant ; à ajouter quand de vrais avis seront disponibles.

## Formulaire de devis

Sans serveur : le formulaire vérifie les champs puis ouvre la messagerie du visiteur avec un e-mail rédigé vers `lkhservice849@gmail.com`.
Un service peut être présélectionné par l'adresse : `contact.html?service=abattage#devis`.
