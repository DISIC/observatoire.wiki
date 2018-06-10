The following installation instructions explain how to install the project from the code of this repository.
This project is built to run on top of XWiki Standard , version 9.11.3 - see http://www.xwiki.org .

# Build

Build the code of this repo using maven (set up as explained in http://dev.xwiki.org/xwiki/bin/view/Community/Building/#HInstallingMaven ), with 

`mvn clean install`

then use the built artefacts to install as described under.

# Installation 

## WAR setup

XWiki standard war, version 9.11.3, which can be downloaded from here: http://maven.xwiki.org/releases/org/xwiki/platform/xwiki-platform-web/9.11.3/ .

The following additional settings are required by the project:
* Apply patch to fix [XWIKI-15307](https://jira.xwiki.org/browse/XWIKI-15307):
  * Clone XWiki platform: `git clone git@github.com:xwiki/xwiki-platform.git`
  * Checkout tag 9.11.3: `git checkout xwiki-platform-9.11.3`
  * Create a branch: DINSICDEMA-9.11.3
  * In this branch, cherry-pick the following commit: [6f8defa1fc77933baafa4368d907005a04094194](https://github.com/xwiki/xwiki-platform/commit/6f8defa1fc77933baafa4368d907005a04094194)
  * Build xwiki-platform-oldcore: `mvn clean install -DskipTests=true`
  * Build xwiki-platform-legacy/xwiki-platform-legacy-oldcore/
  * You will get xwiki-platform-legacy-oldcore-9.11.3.jar ready to be deployed

Deploy the excel plugin in WEB-INF/lib as follows:
* download the excel plugin jar from http://maven.xwiki.org/releases/org/xwiki/contrib/xwiki-plugin-excel/1.1/xwiki-plugin-excel-1.1.jar and copy it in WEB-INF/lib
* download jxl plugin from https://repo1.maven.org/maven2/net/sourceforge/jexcelapi/jxl/2.6.12/jxl-2.6.12.jar and copy it in WEB-INF/lib
* add ",com.xpn.xwiki.plugin.excel.ExcelPlugin" at the end of the value of xwiki.plugins in xwiki.cfg
* make sure the server is restarted after this operation


## Wikis (initial creation of wikis)

### Main wiki
* Install the XWiki Standard Flavor on the main wiki on first launch of the war. Create an administrator account called "Admin" during this installation.

### Subwikis

#### Demat wiki

Create a new subwiki, with the following parameters:
* Pretty name: Wiki Dématérialisation
* Wiki id: wikidemat
* Description: empty
* Flavor / template: XWiki Standard Flavor Sub Wiki, v 9.11.3
* Owner: the Admin user created during the creation of the main wiki
* User scope: Only global users
* Membership type: Only an admin can invite users
* Members: empty

### Wikidemarches

Create a new subwiki, with the following parameters:
* Pretty name: Wiki Démarches
* Wiki id: wikidemarches
* Description: empty
* Flavor / template: XWiki Standard Flavor Sub Wiki, v 9.11.3
* Owner: the Admin user created during the creation of the main wiki
* User scope: Only global users
* Membership type: Only an admin can invite users
* Members: empty

## Wikis (installation of the project)

### Main wiki

* no action

### Wikidemat wiki

Required extensions (to install from Administration -> Extensions):
* XWiki Livetable Excel Export Macro, version 1.8.2 (extension id: `org.xwiki.contrib:xwiki-livetable-excel-export-macro`)
  * TODO: check need of setup of excel plugin in xwiki.cfg
* Navigation block macro, version 1.0 (extension id: `ludovic:navigation-block-macro`)
* UIN Script Service (for creating new identifiers from the Demarches creation form): `org.xwiki.contrib:api-uin-scriptservice` version 1.1
* Job macro: `org.xwiki.contrib:macro-job` version 1.1.1

Custom code

First install:
* Using Administration->Content->Import, import the artifact `xwiki-dinsic-wikidemarches-wikis-wikidemat-<version>.xar`

Upgrade from a previous version of this project:
* Using Administration->Content->Import, import the artifact `xwiki-dinsic-wikidemarches-wikis-wikidemat-<version>.xar`
* Manually remove from the wiki the pages that were deleted from the repo since the last install

### Wikidemarches wiki

* XWiki Livetable Excel Export Macro, version 1.8.2 (extension id: org.xwiki.contrib:xwiki-livetable-excel-export-macro) - TODO: check need of setup of excel plugin in xwiki.cfg - TODO: check it's ok to let any user 
download the list of procedures (demarches)
* UIN Script Service (for creating new Avis): `org.xwiki.contrib:api-uin-scriptservice` version 1.1
* Ratings API extension `org.xwiki.platform:xwiki-platform-ratings-api` version 9.11.3

Custom code

First install:
* Delete the french translation of the Main.WebHome page, as follows:
  * Go to wiki administration
  * Enable multilanguage, setup english and french as available languages
  * Save
  * Go on the main page, in french language, and manually change the url the delete action URL with parameter ?language=fr (/xwiki/bin/delete/Main/WebHome?language=fr)
  * Confirm delete, accept to delete pages from default extensions
* Using Administration->Content->Import, import the artifact `xwiki-dinsic-wikidemarches-wikis-wikidemarches-<version>.xar`


Upgrade from a previous version of this project:
* Using Administration->Content->Import, import the artifact `xwiki-dinsic-wikidemarches-wikis-wikidemarches-<version>.xar`
* Manually remove from the wiki the pages that were deleted from the repo since the last install

One time operation: Initial data publication

* Publish data from wikidemat to wikidemarches: go to wikidemat:Publications.WebHome and run each Publication task



