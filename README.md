# PACk IA PME, landing « patron de PME »

Page statique (HTML et CSS, aucun script, aucun cookie, aucun service tiers), publiable par GitHub Pages.

## Avant de passer en ligne publique
1. Retirer `<meta name="robots" content="noindex, nofollow">` de `index.html`, `mentions-legales/index.html` et `confidentialite/index.html`.
2. Remplacer `Disallow: /` par `Allow: /` dans `robots.txt` (ou supprimer le fichier).
3. Vérifier l'adresse du siège sur l'extrait Kbis (le certificat Qualiopi mentionne une autre commune).
4. Relire les prix, la garantie et les chiffres d'études.

## Fichiers
- `index.html` : la page. `mentions-legales/`, `confidentialite/`, `404.html`.
- `assets/` : logo, favicon, photo de Pierre, certificat Qualiopi, police Atkinson Hyperlegible (licence OFL).


## Redirection vers claudets.fr (18 décembre 2026)

Décision de Pierre le 18 décembre 2026 : une seule offre en ligne, sur https://claudets.fr/. Chaque page de ce site renvoie vers la page équivalente de claudets.fr (meta refresh, URL canonique, noindex, paramètres UTM conservés). L'ancien contenu reste dans l'historique Git.
