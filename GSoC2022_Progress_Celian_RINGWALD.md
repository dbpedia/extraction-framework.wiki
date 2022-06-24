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


## Progress


### Bonding period 
* intiate a working space : github fork + wiki preparation
* first play with Wikimedia on docker
* First meeting : 8<sup>th</sup> June


### Week 1 (June 19 - June 24)
* Kick-off meeting : How to compare it / Metrics repports 
=> Focus on English and French chapter
=> Find a solution for avoiding data traffic jam
=> Using Marvin for testing 

=> TO DO BOARD :
*  :black_square_button: Draw UML class of Text extraction process
*  :black_square_button: [test on ro] - retry-failed_pages param changes
*  :black_square_button: [test on ro] - play with maxlag param
*  :black_square_button: [test on ro] - create user agent header
*  :black_square_button: [test on ro] - exponential strategy 
*  :black_square_button: [test on ro] - different nb of parralel thread (2 or 3 ?)
*  :black_square_button: [test on ro] - test Textracts list for abstracts 
*  :black_square_button: [test on ro] - test multi-API system
*  :black_square_button: [test on ro] - integrate new API 

=> PROBLEMS :
* first run on ro ok
* but run on text seems to have problem > not possible to unzip text archives

### Week 3 (June 27 - July 01)
### Week 4 (July 04 - July 08)
### Week 5 (July 11 - July 15)
### Week 6 (July 18 - July 22)
### First Evaluation: 25<sup>th</sup> July




