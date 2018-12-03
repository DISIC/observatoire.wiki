## Mode non authentifié

### Suggestions de recherche

Je saisis un mot clé dans la barre de recherche. J'obtiens une liste de suggestions associées à ce mot clé. Exemple : "naissance". NB : tant que le mot complet n'est pas saisi, il est normal de n'avoir aucune suggestion.

### Recherche par mot clé d'événement de vie ou de public

Je soumets à la recherche le mot clé "conflit". Je dois obtenir plus d'une centaine de résultats : sont affichées toutes les démarches associées à l'événement de vie "Je fais face à un litige / à un conflit".

### Soumission de nouvelle démarche

J'effectue une recherche. Je peux cliquer sur "Ajouter une démarche manquante". La démarche soumise apparaît avec un fond strié. Je peux soumettre un avis associé à cette nouvelle démarche. D'autres personnes peuvent soumettre un avis relatif à cette démarche, auquel cas un message d'avertissement leur est affiché.

### Téléchargement du tableau des démarches

En cliquant sur le bouton "Tableau de bord" je peux visualiser le tableau des démarches et télécharger celui-ci au format CSV compatible Microsoft Excel.

### Soumission d'avis

Je consulte une démarche. Je peux soumettre un avis relatif à cette démarche.

### Soumission d'avis relatif à la démarche "France Connect"

Si je soumets un avis relatif à la démarche "France Connect", seuls le premier et le dernier écran du formulaire me sont présentés : je peux seulement donner mon avis global sur la démarche.

### Soumission d'avis multiples pour une même démarche

Je consulte une démarche. Je soumets un avis via le premier écran du formulaire (éventuellement en ajoutant un paramètre dans l'URL, par exemple "?nd_source=service-public.fr"). Je reviens sur le premier écran du formulaire en utilisant le bouton "Page précédente" de mon navigateur (et éventuellement je recharge la page). Les nouvelles réponses fournies ne doivent pas créer un nouvel avis mais mettre à jour l'avis existant (dés lors qu'il s'agit effectivement de la même démarche et de la même session). Cf ticket #288.

### Soumission d'avis relatifs depuis plusieurs onglets

J'ouvre deux onglets dans mon navigateur, correspondant à deux pages de démarches distinctes. Je soumets un avis pour chaque démarche, mais de façon intriquée : j'avance d'une étape dans un formulaire, puis d'une étape dans l'autre, etc. jusqu'au dernier écran.

Résultat attendu : les avis relatifs à chacune des deux démarches sont bien pris en compte tels que soumis, il n'y a pas d'entrecroisement des valeurs.

### Consultation des avis associés à une démarche

Une fois identifié, je me rends sur la page d'une démarche. Plusieurs onglets sont disponibles : celui de présentation de la démarche, celui de présentation des avis associés à cette démarche, celui de soumission d'un nouvel avis et celui des statistiques d'avis.

Exemple : sélectionner une démarche présente sur la page d'accueil.

### Téléchargement des avis associés à une démarche

Depuis l'onglet "Tous les avis", je peux télécharger au format CSV la liste des avis associés à la démarche courante.

### Statistiques d'avis

Si je calcule les statistiques à partir du fichier CSV téléchargé, j'obtiens les mêmes résultats que les statistiques affichées dans l'onglet "Tous les avis".

## Mode authentifié simple

### Pré-filtrage du tableau des démarches

Une fois identifié, je clique sur le bouton "Démarches" de la page d'accueil. Le tableau des démarches doit être pré-filtré sur les directions auxquelles j'appartiens.

### Ajout de commentaires à une démarche

Une fois identifié, je peux ajouter des commentaires à une démarche.

### Partage d'une démarche par mail

Une fois identifié : depuis la page d'une démarche, je peux partager un lien vers la page de la démarche en cliquant sur le bouton en haut à droite, sous-menu "Partager par mail".

### Suppression d'une démarche

Une fois identifié, je peux supprimer une démarche.

### Téléchargement du tableau de tous les avis

Depuis la page "/Avis/", je peux télécharger la liste de tous les avis en cliquant sur le bouton "Export Excel". Si et seulement si je suis administrateur, le fichier contient la colonne des e-mails saisis par les internautes.

### Édition d'avis

Une fois identifié, depuis la page d'un avis, je peux éditer cet avis et le réaffecter à une autre démarche via un champ de suggestion permettant une recherche parmi les démarches existantes.

### Protection de l'accès aux profils utilisateurs

Si et seulement si je suis identifié, je suis autorisé à accéder aux profils des utilisateurs enregistrés.

## Mode administrateur

### Masquage des boutons d'actions sur la page de recherche

Les boutons d'actions de la page de recherche ('Main.Search') ne sont affichés qu'aux administrateurs qui sont en plus "utilisateurs avancés".

### Accès restreint en modification aux données ministères, directions, publics, événements

Une fois identifié, si je ne suis pas administrateur, je ne peux pas modifier les données ministères, directions, publics, événements.

## Navigateurs

### Tests de navigateurs

- Tests IE. 
- Compatibilité navigateurs assurée par la version XWiki utilisée : Chrome: 63/64, Firefox: 57/58, Edge: 16, IE: 11. Il faut s'assurer que les développements spécifiques effectués sur la version de base n'apportent pas d'incompatibilité avec ces version. Chrome, Firefox et Edge ne devraient pas poser de problème, en revanche il est possible que IE en pose.

