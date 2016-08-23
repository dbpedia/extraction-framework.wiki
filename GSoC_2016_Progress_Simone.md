# The Table Extractor

This project has the aim to build a module of the extraction framework with the capability of extract useful rdf formatted data from tables of a wiki page. This kind of structures are really particular: they convey data in a semi-structured way.
The first approach is to take a domain with interesting data and build a python script to retrieve them out.

## Mentors:
* Marco Fossati
* Claudia Diamantini
* Domenico Potena
* Emanuele Storti

## Project Timeline:

**08/23/2016** Last day of GSoC. Final little software and mapping fixes, added other log and data set examples. Improved DocStrings for every doc file. Readme updated. Added requirements file.

**08/21/2016** New mapping feature: once data are extracted, before automatically map them as a dbpedia resources, the Table Extractor ask directly to dbpedia if it is or not a resource. Then only actually existing resources are added to the graph as "http://dbpedia.org/resource/ResourceName". The others are added as simple Literal string 

**08/19/2016** New feature: once the extraction is finished, headers with ’no mapping rule found’ condition (refer to software features) will be reported in the Log. This means that you now can find easily if some headers are not mapped due to the lack a corresponding mapping rule. So it is simpler to increase effectiveness on a domain. 

**08/17/2016** Log improvement, now after the last resource has been analyzed a little final REPORT is printed. This report has a lot of statistics regarding general extraction values.
Here an example of final report for 'elections'-'it':
* Total # of resources collected for this topic: 52
* Total # of resources analyzed: 52
* Total # tables found : 53
* Total # tables analyzed : 53
* Total # of rows extracted: 295
* Total # of data cells extracted : 1723
* Total # of exceptions extracting data : 1
* Total # of 'header not resolved' errors : 0
* Total # of 'no headers' errors : 1
* Total # of mapping errors : 0
* Total # of 'no mapping rule' errors : 33
* Total # cells mapped : 1443
* Total # of triples serialized : 1730

**08/11/2016** - Now HtmlTableParser can find sections under which resides the table that is under analysis. Eg. In [2004_USA_presidential_election](https://it.wikipedia.org/wiki/Elezioni_presidenziali_negli_Stati_Uniti_d'America_del_2004) the table resides under section "Risultati". 
You can find some Extraction examples [here](https://github.com/dbpedia/table-extractor/tree/master/Extractions).

**08/09/2016** - Readme updated with script usage, options, folder structure and classes explanation.

**08/07/2016** - Now table which headers has a 'rowspan' > 1 are correctly parsed.  

**08/05/2016** - Added support to 'Sortable' table. A kind of fancy wiki tables which user can reorder clicking over the headers. Now the algorithm find out the section under which stands the table analyzed. It can be very useful to distinguish one table to another, and to apply different mapping rules, as I found many tables with same headers but different data meaning, depending on the section. Eg. [2016 Tourist Trophy standings](https://it.wikipedia.org/wiki/Tourist_Trophy_2016#Risultati)

**08/03/2016** - I've reformat the project folder structure. Now it contains three folders, making it simple to understand where to find sources file, resources lists, datasets and log files.

**08/02/2016** - First functioning version of html parser. It uses [lxml](http://lxml.de/ "lxml homepage") to obtain an 'etree' html object. It finds tables and other html tag nodes using [Xpath](https://en.wikipedia.org/wiki/XPath "Xpath wiki page") query language. I found that very interesting because it works directly with Html structure of a wiki page, which is the same users check out once they write down a new table, instead of a json representation of the wikitext they used, really different from the result those users controlled in their browsers.

**07/20/2016** - As already request by mentors, I changed the module interpreting arguments which now use [ArgParse](https://docs.python.org/2/howto/argparse.html "ArgParse doc"), a std 2.7 Python library.

**07/16/2016** - I realized that is too difficult to be implement correctly the 'json' approach, so I started working on a html parser that would be more usable a flexible than the json one. In fact if I want to work with other domains, I need a more sustainable solution. Please refer to tables at [this page](https://it.wikipedia.org/wiki/Elezioni_amministrative_italiane_del_2016#Riepiloghi) to have an idea of structure complexity I have to face.

**07/15/2016** - Logging : I started used a log to store infos, problems and statistics related to data extraction and all the algorithm.

**07/13/2016** - Mapper.py : new class used to map in rdf statements data extracted with tableParser. I used it with success, making possible to create the first project rdf dataset. 

**07/12/2016** - Meeting - As I arrived at the meeting without a rdf dataset, Diamantini urged me to go on with data extraction and to try the approach I used over other wiki pages topic. She helped me finding out express solutions capable of speed my project up. I don't agree with her as I found these solutions a bit useless to hit the target of the project. In the next few days I will try to complete data extraction and the mapping of this data, in order to have a rdf dataset complete.

**07/08/2016** - Despite problems with json table representation, I made out to finally reconstruct headers. See [this page](https://it.wikipedia.org/wiki/Elezioni_presidenziali_negli_Stati_Uniti_d'America_del_1984) to have an idea about which kind of structures I am analyzing. I thought it would be useful to associate different row of headers (if there is more than a row of them), as it could be used afterward to tag data cells and to make easy data mapping. I also started working on data extraction. The algorithm works on the assumption that every cell and his data are wrapped in dictionaries with anonymous tag. Eg. 
    `{u'content':
        {u'width': [u'"35%" colspan=3'],
         u'@an0': u'----'},
         u'@type': u'head_cell'},
    {u'content':
        {u'width': [u'"10%"'],
         u'@an0': u'Candidati'},
         u'@type': u'body_cell'},
    {u'content':
         {u'width': [u'"20%" colspan=2'],
          u'@an0': u'Grandi elettori'},
          u'@type': u'body_cell'},
     {u'content':
         {u'@an1': u'----',
          u'@an0': u'Voti'},
          u'@type': u'body_cell'},`
this part is only representing the first header row.

**07/04/2016** - Meeting - I set out problems encountered with tables wrapped by JSONpedia. In particular it's clear that a lot of wiki tables are full of little errors (due to the user who wrote them) which don't affect directly tables in the wiki pages, but that are transferred with JSONpedia to the json object representing the page. More than that, JSONpedia doesn't support the tables structures, so that headers aren't tagged.
Potena pointed out the possibility of changing approach using an html parser rather than a json one. He spurred me to accelerate my work as these errors could be a big problem for my project. Diamantini presented me some other possibilities. She said it would be better to go straight on with data extraction, avoiding the part of structure reconstruction, using an brute-force extractor and hard-coded mapping rules. 

**06/27/2016** - Midterm Evaluation - My work has been evaluated good and DBpedia let me continue GSoC but they pointed out a warning about my code style. I hope to upgrade my code skills during next weeks.  

**06/20/2016** - Working on a possible solution to keep trace of table structures based on the assumption that every table has to contain a number of data cells equal to the header cells. Moreover the first (the number depends) rows always represent headers, so I am trying to apply some rules to get over the problem.

**06/17/2016** - tableParser.py : I started to write down this new class, which has to parse and reconstruct the structure of JSONpedia wrapped tables.  Having some problems interpreting the structure of tables. They really depend on how users wrote them, so I am trying a general approach to find out which part of the table represents header cells and which one data. I found this help page which is useful to have an idea on different solutions adopted by users in wikipedia chapters. [Help:Table page on Wikipedia](https://en.wikipedia.org/wiki/Help:Table)

**06/15/2016** - Meeting - Discussed with mentors progresses obtained and difficulties encountered. Fossati explained to me that is more useful to concentrate efforts in dataset creation more than in code style and I agreed. I started working on the structure of tables relating to wiki pages of politics and administratives elections (it chapter, by now). Take a look at this page: [1984 USA Presidential Elections, Italian chapter](https://it.wikipedia.org/wiki/Elezioni_presidenziali_negli_Stati_Uniti_d%27America_del_1984)

**06/12/2016** - This week I have worked on the Analyzer module, on the statistics script and on the Selector. The statistics.py script now has a major update: it continues to call JSONpedia service until it gets back a useful response. Even if with this kind of concept time of execution can be really expanded, it is important to have clear results.

**06/05/2016** - Selector Module completed. It takes 2 parameters: 
- **wiki_chapter** e.g en/it/fr and so on. Default "en"
- **tag**/**where_clause** to identify a collection of resources. Default "all" that stands for all wiki pages.
Once the parameters has been tested the selector collects a list of resources and write them into a file (.txt).
I guess it is useful to keep a trace of resources found by the selector and to make tests to modules that usually would be after this one (eg. the Analyzer).

**05/28/2016** - I have found that would be a better choice to test the parameters passed to the python package, in order to be sure of quality. NEW MODULE param_test. It tests and set 2 parameters which are: the chapter of wiki considered and the query to target out a scope. The query could be either a tag (such as "soccer" for soccer players, dir for "directors", "act" for actors and so on) or a real SPARQL where statement. In the second case the user has to be sure to set a correct and useful query. 

**05/23/2016** - Start of coding - I have started by engineering the algorithm - so I have found out there would be 3 principal modules: A selector of resources, an analyzer module and a utilities module (used by the other modules). The possibility to use JSONpedia as a module is deferred, due to some incompatibilities.  If it is possible I will try later during GSoC. 

**05/22/2016** - Little Report on CB period - The CB period is already over, but it was really useful: I have been able to contact my mentors with success. They helped a lot clarifying targets and strategies. They have been available immediately since the beginning of CB period. I had to email some other community members in order to get acquainted with tools they contributed to develop. I found out they were very helpful. I really hope this type of collaboration would last during all the GSoC. My firsts impressions are very positive. Let the real work begin!  

**05/19/2016** - Second Meeting - I show the statistics result to my mentors. As I was running out of domains idea, they helped me discussing which kind of Wiki pages could have major tables number ( or tables with more interesting infos). So my first step is to evaluate these domains either in it.wiki or in en.wiki: 
- Soccer Players
- Political Elections
- Music Artist’s Discography
- Writers
- Motorsports
- Drivers of motorsports
- Basketball seasons and Players
- Statistics on Awards (eg. Oscar, Nobel, Grammy and so on)
- Actors and filmographies

**05/15/2016** - I have started a collaboration with Feddie to extend the capabilities of statistics.py. Now it has the possibility to count lists. We are working together on building up some extraction tools (extraction framework itself, JSONpedia) in order to run them from our own machines. This can be useful to edit parts of tools’ docs o maybe to make our own guide to them. 

**05/08/2016** - Later on this week I started a little python script (statistics.py) to interact with Wiki and Dbpedia’s chapter in order to do some statistics. This script, you can find it in “Table Extractor”’s repo on github, is able to show how many tables there are in a domain of Wiki pages.

**05/03/2016** - First Meeting - We started pointing out some simple rules I've to follow during the GSoC (eg. how and when I will have to report on my work). My DBpedia mentor (marfox) showed my repo page on Github.com and the possibility to maintain a “progress page” here in the extraction framework’s wiki. Therefore my mentors gave me some project goals. Then we discussed a strategy and we all agreed, as a first approach, to start analyzing some particular domains (and wiki chapters too) of interest, trying to extract relevant data immediately. 

**04/27/2016** - Contact with mentor and co-mentors. I'm really excited to know that my project is starting to catch interest from community members.

**04/22/2016** - My GSoC2016' proposal to DBpedia has been chosen! I can't wait to make first contact with community 

***

## Statistics about tables


| Scope  |Chapter| # of resources | Tables | Resources lost |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Actors  | EN  | 6621  | 3328  |6|
| Actors  | IT | 1704  | 85  |96|
| Writers  | EN | 29581 | 1690  |100|
| Writers  | IT | 1177 | 11 |2|
| Soccer Players  | EN  | 108202  | 29220  |189|
| Motorcycle Riders | IT  | 1028  | 115  | 2|
| Motorcycle Riders | EN  | 1780  | 2131  | 1|
