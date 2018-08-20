These instructions explain how to install wikidemarches (nosdemarches), versions 2.x.

This project is built to run on top of XWiki Standard , version 9.11.3 - see http://www.xwiki.org .

# Build

Build the code of this repo using maven (set up as explained in http://dev.xwiki.org/xwiki/bin/view/Community/Building/#HInstallingMaven ), with 

`mvn clean install`

then use the built artefacts to install as described under.

# Installation 

## Migration from 1.x (if necessary)

If this is the first install of the 2.x version and it is an upgrade of an 1.x version, follow the [Migration instructions 1.x -> 2.0](https://github.com/DISIC/wikidemarches/wiki/Migration-instructions-from-1.x-to-2.0) before following the instructions under.

## WAR setup

XWiki standard war, version 9.11.3, which can be downloaded from here: http://maven.xwiki.org/releases/org/xwiki/platform/xwiki-platform-web/9.11.3/ .

The following additional settings are required by the project:

* Deploy XWiki to the webapps/ROOT instead of webapps/xwiki and modify WEB-INF/xwiki.cfg 
  * Uncomment xwiki.webapppath=
  * Uncomment xwiki.defaultweb=Main
  * Configure xwiki.showviewaction=0
  * Configure xwiki.usepath=0
  * Configure xwiki.authentication.cookiedomains=wikidemarches.xwiki.com,jenotemademarche.gouv.fr
  * Install [urlrewrite.xml](https://github.com/DISIC/wikidemarches/blob/97aaad62de22f826be08e4c3727f9727f57fac6d/web/src/main/webapp/WEB-INF/urlrewrite.xml) in WEB-INF

* Deploy `xwiki-platform-legacy-oldcore-DINSICDEMA9.11.3-b55fe5c5c2fb453bb4154999f94de7e014b7fa58.jar` as follows:
  * Checkout `xwiki-platform-legacy-oldcore-DINSICDEMA9.11.3-b55fe5c5c2fb453bb4154999f94de7e014b7fa58.jar` from the bin folder of the wikidemarches git repository
  * Copy and paste this jar into the WEB-INF/lib folder of the webapp
  * Remove `xwiki-platform-legacy-oldcore-9.11.3.jar` from the same folder
  * Restart the server (once the operation below is done as well)

* Deploy the excel plugin in WEB-INF/lib as follows:
  * download the excel plugin jar from http://maven.xwiki.org/releases/org/xwiki/contrib/xwiki-plugin-excel/1.1/xwiki-plugin-excel-1.1.jar and copy it in WEB-INF/lib
  * download jxl plugin from https://repo1.maven.org/maven2/net/sourceforge/jexcelapi/jxl/2.6.12/jxl-2.6.12.jar and copy it in WEB-INF/lib
  * add ",com.xpn.xwiki.plugin.excel.ExcelPlugin" at the end of the value of xwiki.plugins in xwiki.cfg
  * make sure the server is restarted after this operation

## Wikis

### Main wiki

* Delete the french translation of the Main.WebHome page, as follows: 
  * Go to wiki administration
  * Enable multilanguage, setup english and french as available languages
  * Save
  * Go on the main page, in french language, and manually change the url the delete action URL with parameter ?language=fr (/xwiki/bin/delete/Main/WebHome?language=fr)
  * Confirm delete, accept to delete pages from default extensions
  * Restore the wiki in French language only
* Import xwiki-dinsic-wikidemarches-wikis-wikidemarches-1.2-SNAPSHOT.xar
* Delete Demarches.Code.HomeSheet
* Copy wikidemat:Demarches.WebHome (and children) to xwiki:Demarches.WebHome
* Copy wikidemarches:Ministeres,Directions,Publics,Evenements to xwiki
* Import Demarches.Code.* from xwiki-dinsic-wikidemarches-wikis-wikidemarches-1.2-SNAPSHOT.xar (it has been erased by the copy of wikidemat:Demarches.WebHome) without importing the following pages: DemarchesSheet, WikiDemarchesSkin, WikiDemarchesTranslations
* Merge Demarches.Code.Skin (wikidemat) and Demarches.Code.WikiDemarchesSkin (wikidemarches)
* XWiki Livetable Excel Export Macro, version 2.0 (extension id: org.xwiki.contrib:xwiki-livetable-excel-export-macro)
* UIN Script Service (for creating new Avis): org.xwiki.contrib:api-uin-scriptservice version 1.1
* Merge the 2 DemarcheSheets from wikidemat and wikidemarches
* Remove the Menu Demarches.Code.Menu
* Remove Demarches.Code.Skin
* Open Sans font as webjar: Using advanced search, install the following extension org.webjars.bower:open-sans version 1.1.0
* remove all Demande.*
* remove Demarches.0
* remove Demarches.Code.Translations (all translations moved to Demarches/Code/WikiDemarchesTranslations)
* remove Demarches.Code.NewDemarcheHandler
