# Panier Malin

Application web mobile installable (PWA), pensée pour centraliser les listes de courses, les recettes, les offres, le cashback et le portefeuille de fidélité.

## Lancer l'application

Le projet est un site statique : il ne nécessite pas de serveur applicatif pour les fonctions locales. Il doit toutefois être servi en HTTPS pour l'installation PWA et le service worker (GitHub Pages convient).

1. Publier le contenu du dépôt sur GitHub Pages depuis **Settings → Pages**.
2. Ouvrir l'URL GitHub Pages dans Safari sur iPhone.
3. Utiliser **Partager → Sur l'écran d'accueil** pour installer Panier Malin.

Le manifeste PWA est fourni par `manifest.webmanifest`. Le service worker `sw.js` met en cache la coque de l'application afin de permettre l'ouverture hors connexion après un premier chargement réussi. Les photos hébergées sur des sites externes et les liens partenaires nécessitent toujours une connexion.

## Données et confidentialité

Les listes, favoris, cartes et suivis enregistrés par le prototype sont conservés dans le stockage local du navigateur (`localStorage`). Ils ne sont pas synchronisés entre plusieurs appareils et ne constituent pas une sauvegarde cloud. Effacer les données du navigateur peut les supprimer.

Aucun identifiant bancaire ni mot de passe de service partenaire n'est demandé. Les offres et services qui ne disposent pas d'une intégration officielle restent des liens externes ou des suivis manuels ; ils ne doivent pas être considérés comme des connexions automatiques.

## Structure

- `index.html` : interface et logique principale actuellement utilisée.
- `styles.css` : feuille de style partagée.
- `manifest.webmanifest` : configuration PWA.
- `sw.js` : cache de l'application pour l'ouverture hors connexion.
- `app.js` : ancien prototype de calcul panier conservé dans le dépôt ; il n'est pas chargé par la page principale actuelle.

## Limites fonctionnelles connues

- L'assistant utilise les recettes et raccourcis locaux ; il n'est pas connecté à un modèle d'IA.
- Les prix, catalogues et promotions ne sont pas récupérés automatiquement auprès des enseignes.
- Le cashback et les programmes partenaires restent des démarches manuelles / liens vers leurs plateformes.
- La lecture automatique des tickets de caisse (OCR) n'est pas intégrée.
- Les données sont locales à l'appareil et au navigateur.
