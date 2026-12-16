# Publier le Simulateur DJU COSTIC sur GitHub Pages

Ce guide explique comment mettre en ligne votre fichier `simulateur-dju-costic.html` via **GitHub Pages** afin d'obtenir une URL publique accessible depuis n'importe quel navigateur.

## 1. Créer un dépôt sur GitHub

1. Connectez-vous sur [github.com](https://github.com) et cliquez sur **New repository** (ou le bouton **+** en haut à droite).

2. Donnez un nom à votre dépôt, par exemple `simulateur-dju-costic`.

3. Choisissez la visibilité **Public** (nécessaire pour GitHub Pages gratuit sur un compte standard).

4. Cliquez sur **Create repository**.

## 2. Ajouter votre fichier HTML à la racine du dépôt

1. Renommez votre fichier en **`index.html`** (ou conservez `simulateur-dju-costic.html` : si vous le nommez `index.html`, l'URL principale pointera directement dessus).

2. Sur la page de votre nouveau dépôt GitHub, cliquez sur **Add file** > **Upload files**.

3. Glissez-déposez votre fichier `index.html` (et ce `README.md` si vous le souhaitez), puis cliquez sur **Commit changes**.

## 3. Activer GitHub Pages

1. Dans votre dépôt, ouvrez l'onglet **Settings** (en haut).

2. Dans le menu latéral gauche, cliquez sur **Pages** (sous *Code and automation*).

3. Dans la section **Build and deployment** > **Source**, sélectionnez **Deploy from a branch**.

4. Sous **Branch**, choisissez **`main`** (ou `master`) et le dossier **`/ (root)`**, puis cliquez sur **Save**.

5. Patientez 1 à 2 minutes : GitHub déploie le site et affiche l'adresse de publication sous la forme :
   `https://<votre-identifiant>.github.io/<nom-du-depot>/`

## 4. Comment mettre à jour la page GitHub existante ?

### Méthode A : directement sur le site GitHub (sans ligne de commande)

1. Ouvrez votre dépôt sur GitHub et cliquez sur le fichier **`index.html`** (ou `simulateur-dju-costic.html`).

2. Cliquez sur l'icône **crayon** (*Edit this file*) en haut à droite du fichier (ou revenez à la racine du dépôt et cliquez sur **Add file** > **Upload files** pour déposer la nouvelle version avec le même nom de fichier).

3. Remplacez le contenu par la nouvelle version du code (ou validez l'import du nouveau fichier).

4. En bas de page, saisissez un court message de validation (ex. *Mise à jour recalcul instantané station*) et cliquez sur **Commit changes**.

5. Patientez environ 1 à 2 minutes : GitHub Pages relance automatiquement le déploiement.

### Méthode B : via Git en local (si vous avez cloné le dépôt)

1. Placez le fichier mis à jour dans le dossier local de votre dépôt.

2. Ouvrez un terminal dans le dossier du dépôt et exécutez :

```
git add index.html
git commit -m "Mise à jour du simulateur DJU COSTIC"
git push

```

3. Vérifiez l'avancement du déploiement dans l'onglet **Actions** de votre dépôt GitHub.

### Vérifier que la nouvelle version est bien affichée

* Ouvrez l'URL GitHub Pages (`https://<votre-identifiant>.github.io/<nom-du-depot>/`).

* Si l'ancienne version apparaît encore, effectuez un rechargement forcé (**`Ctrl + F5`** sous Windows/Linux ou **`Cmd + Shift + R`** sur Mac) ou testez dans une fenêtre de navigation privée pour contourner le cache du navigateur.

## 5. Vérifier dans le navigateur : blocage CORS ou authentification ?

Lorsque vous lancez un appel direct vers `https://public-api.meteofrance.fr/public/DPClim/v1/...` depuis une page web (sans proxy/backend intermédiaire), vous pouvez distinguer un blocage **CORS** d'un problème d'**authentification** en suivant ces étapes :

1. **Ouvrir les outils développeur :** appuyez sur `F12` (ou clic droit > **Inspecter**) et ouvrez les onglets **Console** et **Réseau** (*Network*).

2. **Déclencher l'action dans l'application** (par exemple *Charger les stations (API)* ou *1. Commander & récupérer auto*), puis observez la requête vers `public-api.meteofrance.fr`.

3. **Identifier un blocage CORS :**

   * Dans la **Console**, vous voyez un message mentionnant `CORS policy`, `Access-Control-Allow-Origin` ou `Failed to fetch` / `TypeError: NetworkError` sans réponse HTTP exploitable côté JavaScript.

   * Dans l'onglet **Réseau**, la requête peut apparaître en rouge ou bloquée (`(blocked:cors)` ou statut vide/échec réseau), parfois après une requête `OPTIONS` (preflight).

   * Cela signifie que le navigateur bloque la lecture de la réponse cross-origin, même sans proxy/backend dédié côté serveur.

4. **Identifier un problème d'authentification ou de droits (`401` / `403`) :**

   * La requête aboutit jusqu'au serveur Météo-France et renvoie un code HTTP **`401`** (*Non autorisé*) ou **`403`** (*Accès interdit*), souvent visible dans l'onglet **Réseau** et dans le bandeau d'erreur de l'application.

   * Vérifiez alors que le token est bien copié en entier, que l'en-tête `apikey` est renseigné, que l'abonnement à *Données publiques de climatologie* est actif sur votre compte et que la durée de validité de la clé n'a pas expiré.

## 6. Points de vigilance importants

* **Sécurité de la clé API Météo-France :** le simulateur stocke la clé API par profil utilisateur dans le `localStorage` du navigateur de chaque visiteur. N'écrivez **jamais** votre clé API en dur dans le code HTML avant de la pousser sur GitHub.

* **Accès direct à l'API DPClim depuis un navigateur :** selon la politique CORS de l'API Météo-France, l'appel direct depuis une page hébergée sur GitHub Pages ou Google Sites peut être bloqué ou nécessiter un relais (comme Google Apps Script) si vous ne souhaitez ni proxy externe ni manipulation manuelle de fichiers CSV. Le jeu de démonstration intégré et l'import CSV restent disponibles dans tous les cas.

* **Mises à jour :** dès que vous modifiez `index.html` sur GitHub, une nouvelle publication se lance automatiquement en quelques instants.
