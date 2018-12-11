Pour créer un lien vers le formulaire d'avis d'une démarche, l'URL à utiliser est l'URL de la démarche, de la forme:

```https://nosdemarches.gouv.fr/Demarches/<id de la démarche>```

Cette URL peut être obtenue de la barre d'adresse du navigateur de la page de la démarche en question (telle que retrouvée par le moteur de recherche).

## Paramètres

2 paramètres sont disponibles: ```nd_mode``` et ```nd_source```, qui peuvent être ajoutés à l'URL de la démarche ainsi:

* ```nd_mode``` 
  * contient la réponse pré-remplie à la question "Comment avez-vous fait cette démarche ?". Si ce paramètre est présent, la question "Comment avez-vous fait cette démarche ?" ne sera pas affichée à l'utilisateur et la valeur de ce paramètre sera stockée comme réponse.
  * valeurs possibles: ```en-ligne-entièrement``` , ```en-ligne-partiellement```, ```autrement```
    * **Note**: les valeurs doivent être encodées dans l'URL.  E.g. ```nd_mode=en-ligne-enti%C3%A8rement```
* ```nd_source```
  * contient un identifiant de la source des avis utilisateurs et permet ensuite, au traitement des avis, de regrouper les avis provenant d'une source précise. La source sera stockée avec chaque avis, les avis provenant des utilisateurs qui accèdent directement nosdemarches.gouv.fr ayant une source vide
  * valeurs possibles: toute valeur est acceptée. 
    * **Note**: la valeur doit être encodée dans l'URL, si elle contient des caractères spéciaux (des caractères avec accents, des caractères réservés - voir aussi https://fr.wikipedia.org/wiki/Percent-encoding ) E.g. pour la source "démarches-simplifiées" le paramètre sera ```nd_source=d%C3%A9marches-simplifi%C3%A9es```

## Exemple

Pour créer un lien vers la démarche "Attestation d'accessibilité pour un établissement recevant du public (ERP) conforme" avec la source "démarches-simplifiées" et la réponse "En ligne, jusqu'au bout" pré-remplie pour la question "Comment avez-vous fait cette démarche ?", l'URL sera composée de:

* url de la démarche: ```https://nosdemarches.gouv.fr/Demarches/1799```
* paramètre "nd_mode" mis à "en-ligne-entièrement" : ```nd_mode=en-ligne-enti%C3%A8rement```
* paramètre "nd_source" mis à "démarches-simplifiées" : ```nd_source=d%C3%A9marches-simplifi%C3%A9es``` 

En assemblant tout, cf. règles d'écriture d'URLs, on obtient: 

[https://nosdemarches.gouv.fr/Demarches/1799?nd_mode=en-ligne-enti%C3%A8rement&nd_source=d%C3%A9marches-simplifi%C3%A9es](https://nosdemarches.gouv.fr/Demarches/1799?nd_mode=en-ligne-enti%C3%A8rement&nd_source=d%C3%A9marches-simplifi%C3%A9es)
