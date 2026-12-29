# Les Chalets Gourmands : site vitrine

Site statique d'une page (Astro) pour la pizzeria au feu de bois de Loisin (74).

## Prérequis

- Node.js 22 ou plus récent
- `npm install` une première fois

## Commandes

| Commande          | Rôle                                                 |
| ----------------- | ---------------------------------------------------- |
| `npm run dev`     | Serveur local avec rechargement : http://localhost:4321 |
| `npm run build`   | Génère le site final dans `dist/`                    |
| `npm run preview` | Sert le contenu de `dist/` pour vérifier le build    |

## Informations du commerce et photos

- `src/data/business.json` : nom, URL du site, téléphone, adresse, GPS, prix, communes et liens externes. Un lien laissé vide (`""`) n'est pas affiché.
- Liens Google à renseigner : `links.googleMaps` (fiche) et `links.googleReview` (« Laisser un avis »). La section avis reste masquée tant que `googleReview` est vide.
- `src/pages/mentions-legales.astro` : informations légales de l'éditeur et de l'hébergeur.
- Photos : `src/assets/photos/pizza-signature.jpg` (haut de page et image de partage) et `chalet-pizza.jpg` (section « Nous trouver à Loisin »). Pour en changer, remplacez le fichier en gardant son nom, puis adaptez le texte `alt` dans `src/pages/index.astro`. Le build les convertit en AVIF et WebP.

> Le nom, l'adresse, le téléphone et les horaires doivent rester **identiques au caractère près** à la fiche Google Business.

## Modifier la carte : `src/data/menu.json`

- **Ajouter une pizza** : ajouter un objet dans `pizzas`.
  ```json
  { "nom": "Montagnarde", "prix": 16.00, "base": "crème fraîche", "ingredients": ["crème fraîche", "mozzarella", "tomme", "jambon cru"] }
  ```
  - `prix` est un nombre avec un point (`16.00` ou `16.5`). Il est affiché « 16,00 € ».
  - `base` vaut `"tomate"` ou `"crème fraîche"`. Elle détermine la rubrique où la pizza apparaît.
  - `"en_chausson": true` (facultatif) ajoute l'étiquette « en chausson ».
- **Retirer une pizza** : supprimer son objet. Attention à la virgule entre deux objets : il en faut une entre chaque objet, mais pas après le dernier.
- **Desserts, suppléments** : même principe, dans `desserts` et `supplements`.
- **Planche, cuisine créole** : dans `autres` (un bloc par rubrique ; `detail` et `note` sont facultatifs).
- **Gluten, origine des viandes, allergènes** : texte `mentions`.
- Les pizzas s'affichent dans l'ordre du fichier.

## Modifier les horaires : `src/data/hours.json`

Une ligne par jour, avec la liste des créneaux d'ouverture au format `"HH:MM"` :

```json
"jeudi":  [["11:30", "14:00"], ["17:30", "21:30"]],
"lundi":  []
```

- `[]` signifie que la pizzeria est fermée ce jour-là. La mention « Ouvert 7 jours sur 7 » disparaît alors automatiquement.
- Les horaires du tableau et ceux des données structurées Google (JSON-LD) sont générés à partir de ce fichier. Il n'y a rien d'autre à modifier.
- Le jour courant est mis en avant dans le navigateur, à l'heure de Paris.

Après chaque modification : `npm run build`, puis redéployer.

## Déployer

### Automatique (GitHub Actions)

Chaque `git push` sur `main` construit le site et l'envoie chez o2switch en FTPS (`.github/workflows/deploy.yml`). Suivi dans l'onglet **Actions** du dépôt ; relance manuelle avec **Run workflow**.

- Accès : secrets GitHub `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD` (compte FTP cPanel limité au dossier du site). Jamais dans le code.
- Envoi avec `lftp` (`mirror --reverse`). Rien n'est supprimé côté serveur : une page retirée du site doit aussi être effacée à la main dans le gestionnaire de fichiers.
- `FTP_SERVER` : utiliser le nom du serveur o2switch (`xxxx.o2switch.net`), dont le certificat TLS est valide.
- Revenir en arrière : `git revert <commit>` puis `git push`.

### Manuel chez o2switch (secours)

1. `npm run build`, puis compresser le **contenu** de `dist/` (fichier `.htaccess` compris) :
   `cd dist && zip -r ../site-a-deployer.zip . && cd ..`
2. cPanel → **Gestionnaire de fichiers** → dossier du domaine `leschaletsgourmands.fr` (souvent `public_html/`) → vider l'ancien contenu → **Charger** le zip → clic droit → **Extraire**.
3. cPanel → **SSL/TLS Status** : vérifier que le certificat (AutoSSL) couvre `leschaletsgourmands.fr` et `www.leschaletsgourmands.fr`. Le `.htaccess` redirige tout vers `https://www.`.

Variante en ligne de commande (après avoir autorisé son IP dans cPanel → **Autorisation SSH**) :
`rsync -av --delete dist/ identifiant@serveur.o2switch.net:public_html/`

### Autres hébergeurs

Le site est 100 % statique : il suffit de publier le **contenu** du dossier `dist/`.

1. Renseigner le vrai domaine dans `src/data/business.json` (`url`).
2. `npm run build`
3. Envoyer le contenu de `dist/` à la racine du site, selon l'hébergeur :
   - **Netlify / Cloudflare Pages / Vercel** : connecter le dépôt Git avec la commande de build `npm run build` et le dossier de publication `dist`, ou glisser-déposer `dist/` dans Netlify Drop.
   - **Hébergement mutualisé (OVH, o2switch…)** : copier le contenu de `dist/` dans `www/` ou `public_html/` par FTP/SFTP, par exemple avec `rsync -av --delete dist/ user@serveur:www/`.
   - **Serveur perso (nginx)** : `root` pointé vers le dossier, avec `try_files $uri $uri/ =404;`.
4. Renseigner l'hébergeur dans les mentions légales.

### Après la mise en ligne

- Ajouter l'URL du site dans la fiche Google Business Profile.
- Déclarer le site dans [Google Search Console](https://search.google.com/search-console) et soumettre `https://votre-domaine/sitemap.xml`.
- Valider les données structurées avec le [test des résultats enrichis](https://search.google.com/test/rich-results).

## Choix techniques

- **Aucun cookie** : pas de carte Google intégrée (un simple lien « Itinéraire ») et aucun outil de statistiques, donc aucun bandeau cookies n'est nécessaire.
- **Deux petits scripts inline** : `index.astro` met en avant le jour courant dans les horaires ; `roulette.astro` (page `/roulette/`, sans pied de page, avec une vraie roue) tire une pizza au hasard parmi celles de `menu.json`, sans donnée à maintenir en plus. Sans JavaScript, la page de la roulette renvoie vers la carte.
- **Style** : « affiche » (aplat rouge), tokens dans `src/styles/global.css`, avec un thème sombre automatique.
- **Polices auto-hébergées** (`@fontsource-variable`) : Jost pour les titres, Source Sans 3 pour le texte.
- `sitemap.xml` et `robots.txt` sont générés par `src/pages/sitemap.xml.ts` et `src/pages/robots.txt.ts`. Toute nouvelle page `.astro` est ajoutée automatiquement au sitemap.
- Lighthouse mobile, mesuré en local : 99 en Performance, 100 en Accessibilité, Bonnes pratiques et SEO.
