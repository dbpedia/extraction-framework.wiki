# NEW DBPEDIA ABSTRACT EXTRACTOR
## Description

DBpedia provides monthly releases produced by the DBpedia Extraction Framework. They are composed of various data artifacts that mainly stem from the wiki dumps. However, some of them also rely on API calls for rendering dynamic contents, which is the case of the DBpedia abstracts. The large amount of data requested from APIs couldn't be extracted entirely within a month today. We suggest solving this issue by a strategy composed of four steps: - a study based on the data recorded during the last abstract extraction - the test and implement the use of the TextExtracts extension and the improvement the error management - the reduction the number of possible calls - the integration into the framework of the possibility to appeal to more than one API Each step of the project will be developed into a new dedicated GitHub branch of the DBpedia extractor framework, which could be documented and used for working on the project. 

* Link to the project seed : https://forum.dbpedia.org/t/developing-a-new-dbpedia-abstract-extraction-gsoc2022/1620
* Link to the proposal : https://summerofcode.withgoogle.com/media/user/8129e10aed83/proposal/d8mMiYASojjvUVPv.pdf
* Project Tracker : https://docs.google.com/spreadsheets/d/1kMGiDM71Qz4cZNdw86UfpqIDR6dIrieeeOV8b3PimQk/edit#gid=1703594761

## Mentors
* Mykola Medynskyi
* Marvin Hofer
* Dimitris Kontokostas

## My working fork and the associated branch
https://github.com/datalogism/extraction-framework/tree/gsoc-celian


### Bonding period 
* intiate a working space : github fork + wiki preparation
* first play with Wikimedia on docker > https://github.com/datalogism/mediawiki_docker
* First meeting : 8<sup>th</sup> June 


### Week 1 (June 19 - June 24)
* Kick-off meeting : How to compare it / Metrics repports 
   * Focus on English and French chapter
   * Find a solution for avoiding data traffic jam
   * Using Marvin for testing 

* Done during the week :
   * reading documentation on first Mykola/Marvin exploration of the problem [1](https://docs.google.com/document/d/12U0NfCY7XnDEILWj77VmbzvQ_p0zeBmz1lC5AoIcVuA/edit) / [2](https://docs.google.com/document/d/1axWgx9jYe-I_r9ph2Hc7g4poT1LIxI9JaGVy_mKnU04/edit#heading=h.e4bntefey66n) 
   * test to extract with Marvin Framework 

#### Test of Mykola/Marvin summary 

* Parralel benchmark :  

| extractor | parallel-process | time | nb pages |
|-----------|------------------|------|----------|
| nif       | 1                | 539  | 300      |
| plain     | 1                | 228  | 300      |
| nif       | 2                | 540  | 300      |
| plain     | 2                | 230  | 300      |
| nif       | 3                | 565  | 300      |
| plain     | 3                | 248  | 300      |
| nif       | 4                | 568  | 300      |
| plain     | 4                | 230  | 300      |
| nif       | 1                | 532  | 400      |
| plain     | 1                | 240  | 400      |
| nif       | 2                | 531  | 400      |
| plain     | 2                | 228  | 400      |
| nif       | 3                | 522  | 400      |
| plain     | 3                | 240  | 400      |
| nif       | 4                | 558  | 400      |
| plain     | 4                | 281  | 400      |

=> parallelizing it is useless !

* On all the dataset for el, sh, ro ,tr : 

| extractor | parallel-process | time |
|-----------|------------------|------|
| nif       | 1                | 9h   |
| plain     | 1                | 3h40 |
| nif       | 2                | 3h55 |
| plain     | 2                | 3h   |
| nif       | 4                | 4    |
| plain     | 4                | 3h38 |

=> Seem to be faster but is it giving more data ??
 
### Week 2 (June 27 - July 01)
* Monday : GSOC Meeting 2 
* Creation of a script for creating test set of pages based on clickstream for a given lang : https://github.com/datalogism/extraction-framework/blob/gsoc-celian/dump/src/test/bash/create_custom_sample.sh
* First TestSuite development for testing abstract extraction : https://github.com/datalogism/extraction-framework/blob/gsoc-celian/dump/src/test/scala/org/dbpedia/extraction/dump/ExtractionTestAbstract2.scala

#### First results :

| test_name                                          | lang | nb failed | nb pages | time   | type  |
|----------------------------------------------------|------|-----------|----------|--------|-------|
| htmlAbstract_baselist_fr_en_es_it_de_pt2022-07-01  | de   | 2         | 0        | 1.7    | html  |
| htmlAbstract_baselist_fr_en_es_it_de_pt2022-07-01  | fr   | 3         | 0        | 1.1    | html  |
| htmlAbstract_baselist_fr_en_es_it_de_pt2022-07-01  | it   | 1         | 0        | 1.1    | html  |
| htmlAbstract_baselist_fr_en_es_it_de_pt2022-07-01  | es   | 1         | 0        | 1.12   | html  |
| htmlAbstract_baselist_fr_en_es_it_de_pt2022-07-01  | en   | 23        | 4        | 1.5    | html  |
| htmlAbstract_baselist_fr_en_es_it_de_pt2022-07-01  | pt   | 1         | 0        | 0.32   | html  |
| plainAbstract_baselist_fr_en_es_it_de_pt2022-07-01 | de   | 2         | 0        | 0.3    | plain |
| plainAbstract_baselist_fr_en_es_it_de_pt2022-07-01 | fr   | 3         | 0        | 0.3    | plain |
| plainAbstract_baselist_fr_en_es_it_de_pt2022-07-01 | it   | 1         | 0        | 0.2    | plain |
| plainAbstract_baselist_fr_en_es_it_de_pt2022-07-01 | es   | 1         | 0        | 0.2    | plain |
| plainAbstract_baselist_fr_en_es_it_de_pt2022-07-01 | en   | 23        | 4        | 0.4    | plain |
| plainAbstract_baselist_fr_en_es_it_de_pt2022-07-01 | pt   | 1         | 0        | 0.2    | plain |
| htmlAbstract_en_top1000                            | en   | 988       | 12       | 14     | html  |
| plainAbstract_en_top1000                           | en   | 998       | 2        | 13     | plain |
| htmlAbstract_en_top100                             | en   | 90        | 10       | 3      | html  |
| plainAbstract_en_top100                            | en   | 100       | 0        | 1      | plain |
| plainAbstract_fr_top100                            | fr   | 99        | 1        | 2      | plain |
| plainAbstract_fr_top1000                           | fr   | failed    | failed   | failed | plain |

### Week 3 (July 03 - July 11)

#### Docker media wiki 
* https://github.com/datalogism/mediawiki_docker > Ok 
* But could be very long on large wiki > "English wikipedia" need 6months for being loaded ....

#### Abstract extraction test logs : 
   * output line by lines 
   * count nb of FailedIOException / FailedOutOfMemoryError / FailedNullPointerException

#### Change of sample strategy : 
* from the most views pages to the least views 
* Results are the same > extraction failed after the first 10% wikipages

#### Open a talk with Wikimedia community : 

* https://www.mediawiki.org/wiki/Topic:Wypyihe84x1a1okt :

=> Can we have a view of the current rate limit ? NO

=> Are the differents MediaWiki Api endpoint share the same limits ? YES

=> Is the https://en.wikipedia.org/api/rest_v1/ API a best solution ? YES

#### Solving the parsing error obtained by the big mini-dump extraction 
=>  javax.xml.stream.XMLStreamException: ParseError at [row,col]:[517851,1]" Message: expected <title>, found <page>
=> It was caused by specials characters in URIs

* First tests on requests parameters : using retry-after / max lag / User agent & gzip options 

### Week 4 (July 11 - July 17)

#### Done 


* Romanian mediawiki clone :  
  * management of problem due to original language parameter error > NEED TO BE "RO" 
  * Problem concerning Campaigns extension : 
``` 
MWUnknownContentModelException from line 203 of /var/www/html/includes/content/ContentHandlerFactory.php: The content model 'Campaign' is not registered on this wiki.
See https://www.mediawiki.org/wiki/Content_handlers to find out which extensions handle this content model.
#0 /var/www/html/includes/content/ContentHandlerFactory.php(272): MediaWiki\Content\ContentHandlerFactory->validateContentHandler('Campaign', NULL)
#1 /var/www/html/includes/content/ContentHandlerFactory.php(191): MediaWiki\Content\ContentHandlerFactory->createContentHandlerFromHook('Campaign')
#2 /var/www/html/includes/content/ContentHandlerFactory.php(97): MediaWiki\Content\ContentHandlerFactory->createForModelID('Campaign')
#3 /var/www/html/includes/import/WikiImporter.php(1317): MediaWiki\Content\ContentHandlerFactory->getContentHandler('Campaign')
#4 /var/www/html/includes/import/WikiImporter.php(1069): WikiImporter->getContentHandler('Campaign')
#5 /var/www/html/includes/import/WikiImporter.php(1093): WikiImporter->makeContent(Object(Title), '13601906', Array)
#6 /var/www/html/includes/import/WikiImporter.php(994): WikiImporter->processRevision(Array, Array)
#7 /var/www/html/includes/import/WikiImporter.php(927): WikiImporter->handleRevision(Array)
#8 /var/www/html/includes/import/WikiImporter.php(743): WikiImporter->handlePage()
#9 /var/www/html/maintenance/importDump.php(354): WikiImporter->doImport()
#10 /var/www/html/maintenance/importDump.php(286): BackupReader->importFromHandle(Resource id #759)
#11 /var/www/html/maintenance/importDump.php(130): BackupReader->importFromFile('/var/data/dumps...')
#12 /var/www/html/maintenance/doMaintenance.php(108): BackupReader->execute()
#13 /var/www/html/maintenance/importDump.php(359): require_once('/var/www/html/m...')
#14 {main}

``` 
* I added the 2 following parameters : 
   * I needed to fix universal config max lag / User agent

* test of new API 


### Week 5 (July 18 - July 22)

#### Test of the REST API 

* I created a [script](https://github.com/datalogism/extraction-framework/blob/gsoc-celian/GSOC%20external%20ressources/scripts/test_RestAPI.py) that call the RESTAPI on the main dataset that i created by following the guidelines and more specifically the rate limit
* I recorded the results [here](https://raw.githubusercontent.com/datalogism/extraction-framework/gsoc-celian/GSOC%20external%20ressources/scripts/rest_api_data.json) 
* I aggregated them [here]() : in a nutshell > we got almost everything but we receive some disambiguisation errors (only type of error recorded) > Pb related to [redirect pages](https://www.mediawiki.org/wiki/Help:Redirects) parameter ? 

#### LOG OF API ANSWERS

* I created a dedicated log appender [here](https://github.com/datalogism/extraction-framework/blob/gsoc-celian/dump/src/test/resources/log4j.properties), this one is logging into the *logdir* path definded log file composed of json rows, one for each call

#### Comparison of max-lag and user-agent parameters

* First lesson learn : we need to give a user-agent header param > not really a good new because depending of our calling process we can be banished. 

#### ISSUES : 

* plain abstract problem : we have only a part of the process that are found in the stat for plain abstract 
    * Reason : we cannot run together both test on plain and HTML without causing it...

#### Mediawiki experiments

* Romanian wiki : 
   * Id of page given in dump are not the same than the id in the original wiki
   * By runing the 1000 sample i freeze my app
   * I got 100% success rate on 100 page BUT... i deleted it by mistake (shame on me)

* Some fact arround the wikiclone : 
   * The abstract is generally not victim of it but : Wikipedia is loading external data from Wikidata in Infoboxes [here a romanian example](https://ro.wikipedia.org/wiki/28787_Peterpinko) and also in Wikibase models [As Authority control one](https://en.wikipedia.org/wiki/Template:Authority_control)
   * As mentioned in [this page](https://www.wikidata.org/wiki/Wikidata:How_to_use_data_on_Wikimedia_projects) : this is not possible to get it from a mediawiki clone, for getting it we must also mirroring wikidata ....
 
* Using the Mediawiki only as parser :
   * Only load Modules (ns 828) and templates (ns 10) into the mediawiki and use it for parsing wikicode !
   * For Romanian it took less than 2h for Fr it seems to be less than a day (not finished to load)
   * Find [here](https://github.com/datalogism/extraction-framework/tree/gsoc-celian/GSOC%20external%20ressources/API_answer) some API answers
   * And [here](https://github.com/datalogism/extraction-framework/blob/gsoc-celian/GSOC%20external%20ressources/scripts/test_wikicode_parser.py)  the request shape 
   

### Week 6 (July 18 - July 22)
### First Evaluation: 25<sup>th</sup> July




