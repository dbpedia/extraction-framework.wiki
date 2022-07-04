# NEW DBPEDIA ABSTRACT EXTRACTOR
## Description

DBpedia provides monthly releases produced by the DBpedia Extraction Framework. They are composed of various data artifacts that mainly stem from the wiki dumps. However, some of them also rely on API calls for rendering dynamic contents, which is the case of the DBpedia abstracts. The large amount of data requested from APIs couldn't be extracted entirely within a month today. We suggest solving this issue by a strategy composed of four steps: - a study based on the data recorded during the last abstract extraction - the test and implement the use of the TextExtracts extension and the improvement the error management - the reduction the number of possible calls - the integration into the framework of the possibility to appeal to more than one API Each step of the project will be developed into a new dedicated GitHub branch of the DBpedia extractor framework, which could be documented and used for working on the project. 

* Link to the project seed : https://forum.dbpedia.org/t/developing-a-new-dbpedia-abstract-extraction-gsoc2022/1620
* Link to the proposal : https://summerofcode.withgoogle.com/media/user/8129e10aed83/proposal/d8mMiYASojjvUVPv.pdf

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

## Test of Mykola/Marvin summary 

* ** Parralel benchmark ** :  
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


### Week 2 (June 27 - July 01)
* Monday : GSOC Meeting 2 
* Creation of a script for creating test set of pages based on clickstream for a given lang : https://github.com/datalogism/extraction-framework/blob/gsoc-celian/dump/src/test/bash/create_custom_sample.sh
* First TestSuite development for testing abstract extraction : https://github.com/datalogism/extraction-framework/blob/gsoc-celian/dump/src/test/scala/org/dbpedia/extraction/dump/ExtractionTestAbstract2.scala

### Week 3 (June 27 - July 01)
### Week 4 (July 04 - July 08)
### Week 5 (July 11 - July 15)
### Week 6 (July 18 - July 22)
### First Evaluation: 25<sup>th</sup> July




