**Note:** ce document n'est plus d'actualité, plusieurs modifications ont changé complétement ce schema de droits.

## Spécifications générales

Les droits d'accès sont spécifiés par l'image suivante :

![](https://user-images.githubusercontent.com/657716/44792792-fb114780-aba4-11e8-83c2-b44f2585ba6f.jpg)

## Compléments

* For the "Rest of the wiki" column, for Guest, instead of implementing no view right by default, the strategy used on the old wikidemarches was preserved, which gave view rights to guest by default on pages, in order to ensure access to code pages.
* Then, the elements brought on the wiki by the fusion with main wiki and wikidemat wiki were specifically handled from the pov of the guest rights: Demarches, Ministeres, Publics, ... etc (brought from the wikidemat wiki) and Users and groups (brought from the main wiki).
* Also, an evaluation of the differences between main wiki and wikidemarches subwiki was done in order to evaluate what other standard XWiki distribution pages will be available to guest as a result of the fusion, and 2 extensions were identified to be uninstalled: Sandbox and Help (Center) Application.
* XWikiAllGroup has delete right on Demarches.WebHome and descendants
* only XWikiAdminGroup has update and delete rights on Demarches.Code and descendants
* Restriction des droits de modification sur les espaces publics, ministères, directions, événements uniquement aux admins
* Droit pour les utilisateurs connectés de modifier des avis. En revanche seuls les administrateurs peuvent modifier 'Avis.WebHome' ainsi que 'Avis.Code.*' et 'Avis.Admin.*'.
