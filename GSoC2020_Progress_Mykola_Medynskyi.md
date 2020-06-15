# Extending DIEF
## Description
DBpedia is a crowd-sourced community effort to extract structured content from the various Wikimedia projects which is publicly available for everyone on the Web. This project will improve the DBpedia extraction (https://github.com/dbpedia/extraction-framework) process which is continuously being developed by community with citations, commons and lexemes information.
## Mentors
* Beyza Yaman
* Sebastian Hellmann
* Julio Hernandez

## Proposal
[my proposal](https://docs.google.com/document/d/1sGo8PuM00COH_modEOzzCGyZ9Y_IB5b3Nes8sFdRIog/edit?usp=sharing)

## Progress

### Bonding period
On bonding period I tried to rewrite Wikidata extractors using the last version of Wikidata Toolkit library and made pull request with those changes [https://github.com/dbpedia/extraction-framework/pull/628](https://github.com/dbpedia/extraction-framework/pull/628) . I also added some configurations for Wikidata Lexeme extractor that will be developed during Coding Period

### Week 1 (June 1 - June 8)
I found and fixed a mistake in my update of Reference Extractor. The problem was that Wikidata Reference Extractor extracted only statements from Items' pages, ignoring Properties's statements after my update. But I have fixed it by splitting extraction function on two methods and checking by namespace from what type of Wikidata page statements have to be extracted. And I also added some more pages to wikidata minidump.

### Week 2 (June 8 - June 15)
I have implemented first version of Lexeme Extractor that extracts data from lemmas and forms.