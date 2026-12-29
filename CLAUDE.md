# Chofl — règles pour Claude

## Architecture

Le site est entièrement statique, hébergé sur Vercel. Trois pages publiques :

- `index.html` — l'outil principal (analyse de fichier côté client)
- `avis.html` — formulaire de retour Formspree, chargé dans un `<iframe>` depuis `index.html`
- `mentions-legales.html` — mentions légales

## Règles absolues

### Content-Security-Policy et sandbox
Ne jamais supprimer ni assouplir les balises `<meta http-equiv="Content-Security-Policy">` présentes dans chaque page, ni l'attribut `sandbox` de l'iframe dans `index.html`. Ces réglages font partie de la promesse faite à l'utilisateur : le fichier de salariés ne quitte jamais son ordinateur.

### Pas de scripts ni de polices externes
Ne jamais ajouter de script externe, d'outil d'analyse (analytics), de pixel de suivi, ni de police chargée depuis un CDN. Les polices sont embarquées en data URI.

### Sauvegardes Git
Ne jamais supprimer le tag `site-v1` ni la branche `ancien-site` sur GitHub. Ils contiennent l'ancienne version du site.

## Flux de travail

- Toujours travailler sur une nouvelle branche, jamais directement sur `main`.
- Montrer les changements (diff lisible) avant tout commit sur `main`.
- Ne jamais fusionner dans `main` sans accord explicite.

## Langue

Tout le texte visible sur le site est en français.
