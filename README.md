# Site Outils

Une collection d'outils pratiques gratuits, 100 % côté navigateur. Aucune donnée n'est envoyée sur un serveur.

## Comment démarrer

1. **Ouvrez** `index.html` en double-cliquant dessus, ou
2. Glissez le fichier dans votre navigateur (Chrome, Firefox, Edge…).

Le site fonctionne entièrement en local. Aucune installation, aucun serveur requis.

## Outils disponibles

| Outil | Description |
|---|---|
| 📱 Générateur de QR code | Créez un QR code à partir de texte, URL, Wi-Fi, e-mail ou vCard (téléchargement PNG/SVG) |
| 🖼️ Convertisseur d'images | Convertissez JPG, PNG, WebP avec redimensionnement, qualité ajustable et téléchargement ZIP |

## Structure du projet

```
site-outils/
├── index.html          # Page d'accueil
├── README.md
├── .gitignore
├── .nojekyll
├── robots.txt
├── sitemap.xml
├── assets/
│   ├── style.css       # Styles partagés
│   ├── app.js          # Logique commune
│   ├── favicon.svg     # Icône du navigateur
│   └── lib/            # Bibliothèques tierces (qrcode, jszip)
└── outils/
    ├── qr-code/
    └── convertisseur-image/
```

## Mise en ligne

### GitHub Pages (recommandé)

1. Créez un nouveau dépôt sur GitHub.
2. Poussez ce projet :
   ```
   git init
   git add .
   git commit -m "Premier commit"
   git branch -M main
   git remote add origin https://github.com/karlbiboccia-alt/site-outils.git
   git push -u origin main
   ```
3. Dans les paramètres du repo → **Pages** → sélectionnez la branche `main` / `gh-pages`.
4. Votre site est en ligne à `https://karlbiboccia-alt.github.io/site-outils/`.

### Netlify

Glissez-déposez le dossier racine sur [app.netlify.com/drop](https://app.netlify.com/drop).

### Cloudflare Pages

1. Connectez votre dépôt GitHub à Cloudflare Pages.
2. Branche principale : `main`.
3. Commande de build : aucune.
4. Répertoire racine : `/`.

Toutes ces solutions sont **gratuites** pour un usage personnel.

## Développement

Ajoutez un nouvel outil en créant un dossier sous `/outils/` avec un `index.html`. Les chemins vers les ressources doivent être relatifs : `../../assets/style.css`, `../../assets/app.js`, etc. Le nouveau lien est à ajouter dans le tableau `TOOLS` de `assets/app.js`.
