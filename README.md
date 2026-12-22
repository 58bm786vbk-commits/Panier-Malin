# Panier Malin

Application web mobile installable (PWA), pensée pour centraliser les listes de courses, les recettes, les offres, le cashback et le portefeuille de fidélité.

## Lancer l'application

Le projet est un site statique : il ne nécessite pas de serveur applicatif pour les fonctions locales. Il doit être servi en HTTPS pour l'installation PWA et le service worker (GitHub Pages convient).

1. Publier le contenu du dépôt sur GitHub Pages depuis **Settings → Pages**.
2. Ouvrir l'URL GitHub Pages dans Safari sur iPhone.
3. Utiliser **Partager → Sur l'écran d'accueil** pour installer Panier Malin.

Le manifeste est fourni par `manifest.webmanifest`. Le service worker `sw.js` met en cache la coque de l'application afin de permettre l'ouverture hors connexion après un premier chargement réussi. Les photos hébergées sur des sites externes et les liens partenaires nécessitent toujours une connexion.

## Fonctions locales présentes

- Navigation mobile à cinq onglets : Accueil, Courses, Menus, Avantages et Profil. L'écran Menus regroupe le catalogue de recettes et l'assistant local.
- Listes de courses avec ajout, coche, suppression, filtres (tout / à acheter / acheté), quantités, prix unitaires et estimation du total.
- Catalogue de recettes avec recherche par nom, note et ingrédients, portions ajustables, fiches de préparation et favoris.
- Planificateur de sept repas hebdomadaires, personnalisables individuellement, avec génération d'une liste d'ingrédients regroupés par produit et unité.
- Ajout des ingrédients d'une recette à la liste, avec filtrage temporaire des ingrédients ajoutés.
- Tirage des menus sans répétition avant d'avoir parcouru le catalogue ; le début du cycle suivant évite les quatre derniers plats.
- Assistant local : recherche de recettes par ingrédients, résumé de la liste et accès aux offres. L'historique est conservé sur l'appareil.
- Suivi manuel des étapes avant / après les courses et des gains.
- Export et restauration d'une sauvegarde locale JSON couvrant les clés de stockage Panier Malin, sans toucher aux autres données du navigateur.
- Cartes de fidélité et portefeuille de cartes cadeaux avec masquage du code dans la liste et affichage à la demande.
- Liens vers les catalogues des enseignes et les plateformes de cashback.

## Données et confidentialité

Les listes, favoris, cartes, historiques et suivis sont conservés dans le stockage local du navigateur (`localStorage`). Ils ne sont pas synchronisés entre plusieurs appareils et ne constituent pas une sauvegarde cloud. Effacer les données du navigateur peut les supprimer.

Aucun identifiant bancaire ni mot de passe de service partenaire n'est demandé. Les plateformes de cashback et les enseignes s'ouvrent sur leurs sites officiels : les demandes, achats et validations sont effectués manuellement par l'utilisateur.

## Structure

- `index.html` : interface et logique principale actuellement utilisée.
- `styles.css` : feuille de style partagée.
- `manifest.webmanifest` : configuration PWA.
- `sw.js` : cache de l'application pour l'ouverture hors connexion.
- `app.js` : ancien prototype de calcul panier conservé dans le dépôt ; il n'est pas chargé par la page principale actuelle.

## Limites fonctionnelles connues

- L'assistant est un assistant local à règles et recherche dans le catalogue ; il n'est pas connecté à un modèle d'IA.
- Le planificateur propose des idées issues du catalogue ; il ne connaît pas les préférences, allergies ou contraintes alimentaires tant qu'elles ne sont pas ajoutées manuellement.
- Les prix, catalogues et promotions ne sont pas récupérés automatiquement auprès des enseignes.
- Le cashback et les programmes partenaires restent des liens et démarches manuelles ; aucune connexion directe aux comptes n'est effectuée.
- La lecture automatique des tickets de caisse (OCR) n'est pas intégrée.
- Les cartes cadeaux sont stockées localement ; le solde doit être mis à jour manuellement. Le code affiché n'est pas un code-barres généré.
- Les données sont locales à l'appareil et au navigateur ; aucune synchronisation multi-appareils n'est disponible. Une sauvegarde JSON peut être exportée depuis Profil puis restaurée sur un appareil compatible. Le fichier contient les informations personnelles saisies dans l'application (notamment les cartes) et doit être conservé de façon privée.
- Les photos de recettes ne sont disponibles que pour une partie du catalogue et sont chargées depuis des hébergeurs externes.
