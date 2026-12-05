# BookFinder

BookFinder est un site français de découverte de livres, réalisé en HTML, CSS et JavaScript sans dépendances de compilation. Il comprend une bibliothèque de démonstration (30 fiches fictives), la recherche multi-critères, les filtres par genre, les favoris persistants, le thème clair/sombre, les fiches de livres, les pages d’information et un formulaire compatible avec Netlify Forms.

> **Données de démonstration :** les titres, auteurs, descriptions, années et notes du catalogue sont fictifs. Ils illustrent les fonctions du site et ne sont pas des informations bibliographiques vérifiées.

## Installation locale

Aucune installation de paquet n’est requise. Depuis la racine du projet, démarrez un serveur statique, par exemple :

```bash
python3 -m http.server 8000
```

Puis ouvrez <http://localhost:8000>. Le catalogue, la recherche, les filtres, les fiches, les favoris et le thème fonctionnent en local. Le formulaire utilise toutefois le service de soumission Netlify : un serveur local simple ne peut pas transmettre les messages et affichera une explication au lieu de simuler un succès.

## Déploiement sur Netlify

1. Importez ce dépôt dans Netlify ou connectez le dépôt GitHub `VaroxCompanie/bookfinder`.
2. Pour un site statique sans build, laissez la commande de build vide et définissez le répertoire de publication sur `.` (la racine). Le fichier `netlify.toml` contient déjà ces paramètres.
3. Déployez le site. Netlify détecte le formulaire HTML nommé `contact` grâce à `data-netlify="true"`. Vérifiez que la détection des formulaires est activée dans les paramètres Netlify, puis redéployez après toute modification du formulaire. Les messages apparaîtront dans la section Forms du tableau de bord Netlify.
4. Configurez un domaine et remplacez l’adresse `bonjour@bookfinder.example` ainsi que les coordonnées d’éditeur fictives dans les pages et mentions légales avant publication.

Aucune clé API ni service externe de catalogue n’est utilisé. Les favoris et le thème sont enregistrés dans le stockage local du navigateur. Les formulaires ne doivent pas recevoir de données sensibles. Consultez les paramètres Netlify en vigueur pour les modalités de conservation et de notification des soumissions.

## Fonctionnalités

- Recherche dans les titres, auteurs, genres et descriptions.
- Filtres rapides par genre et menu de filtre, tri par titre, auteur, année et note.
- Fiches de recommandation et favoris conservés sur l’appareil.
- Thème clair/sombre mémorisé.
- Formulaire accessible avec champs requis, validation d’adresse e-mail, erreurs et confirmation explicite.
- Pages d’à-propos, contact, conditions d’utilisation, confidentialité, mentions légales et politique cookies intégrées à la page.
- Mise en page responsive, navigation clavier, structure sémantique et métadonnées sociales.

## Modifier le catalogue

Les fiches sont définies dans le tableau `books` au début de `app.js`. Chaque entrée contient un identifiant unique, titre, auteur, genre, année, note de démonstration, description et couleurs de couverture. Ajoutez, modifiez ou supprimez les objets de ce tableau. Les genres et les filtres sont construits automatiquement.

## Publication et conformité

Les pages légales contiennent une base illustrative, pas un avis juridique. Complétez identité et coordonnées de l’éditeur, adresse, informations de l’hébergeur et pratiques réelles de conservation des messages. Faites vérifier les informations légales et la conformité applicable à votre activité avant publication. Le lien canonique fourni dans `index.html` est à remplacer si le site utilise un autre domaine.

## Vérifications conseillées

Après déploiement, vérifier une recherche combinant mot-clé et genre, l’ouverture d’une fiche, l’ajout et le retrait d’un favori, le changement de thème, chaque ancre légale, ainsi qu’un envoi réel du formulaire via Netlify. Tester également sur écran mobile et ordinateur. Les tests de soumission nécessitent le site déployé sur Netlify.
