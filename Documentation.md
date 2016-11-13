
<a name="h25-1"></a>

# The DBpedia Information Extraction Framework

<a name="p27582-1"></a>

The DBpedia community uses a flexible and extensible framework to extract different kinds of structured information from Wikipedia. The DBpedia extraction framework is written using Scala 2.8. The framework is available from the DBpedia [Github repository](https://github.com/dbpedia/ "Outgoing link (in new window)")
(GNU GPL License). The [change log](http://wiki.dbpedia.org/Changelog?v=x0k "Change Log") may reveal more recent developments.
More recent configuration options can be found here: [https://github.com/dbpedia/extraction-framework/wiki](https://github.com/dbpedia/extraction-framework/wiki "Outgoing link (in new window)")

When the above link is 100% complete, we will remove this section.
<a name="p27582-2"></a>

For historic reasons, the documentation of the old, superseded PHP-based DBpedia extraction framework is still available [here](http://wiki.dbpedia.org/PHPframework).

<a name="p27582-3"></a>

## Contents

1. [Getting started](#h25-2)
2. [Overview](#h25-3)
3. [Core Module](#h25-4)
4. [Dump extraction Module](#h25-5)
	1. [Configuration](#h25-6)
	2. [Running the dump extraction](#h25-7)
	3. [Running Abstract Extraction](#h25-8)
5. [Step by Step Guide](#h25-9)
6. [Server Module](#h25-10)
	1. [Configuration](#h25-11)
	2. [Running the extraction server](#h25-12)

<a name="h25-2"></a>

## 1. Getting started

<a name="p27582-4"></a>

Before you can start developing, you need to take care of some prerequisites:

* **DBpedia Extraction Framework** Get the most recent revision from the [Github repository](https://github.com/dbpedia/extraction-framework "Outgoing link (in new window)").
* `git clone git://github.com/dbpedia/extraction-framework.git (read only)`
* **Java Development Kit** The DBpedia extraction framework uses Java. Get the most recent JDK from [http://java.com/](http://java.com/ "Outgoing link (in new window)").
* The DBpedia extraction framework currently requires at least Java 7 (JDK v1.7.0) for full functionality.
* You can compile and run it with an earlier JDK by deleting or blanking the following two files. (The launchers_purge-download_and_purge-extract_in the_dump_module won't work, but they are not vitally necessary.)
* `core/src/main/scala/org/dbpedia/extraction/util/Rich Path.scala`
* `dump/src/main/scala/org/dbpedia/extraction/dump/clean/Clean.scala`
* **Maven** is used for project management and build automation. Get it from: [http://maven.apache.org/](http://maven.apache.org/ "Outgoing link (in new window)"). Either Maven 2 or 3 should work.

<a name="p27582-5"></a>

This is enough to compile and run the DBpedia extraction framework. The required input files &#8212; the wikimedia dumps &#8212; will be downloaded by extractor code if configured to do so (see below).

<a name="p27582-6"></a>

If you'd like to use an IDE for coding, there are a number of options:

* [IntelliJ IDEA](http://www.jetbrains.com/idea/ "Outgoing link (in new window)") Currently the most stable IDE for developing with Scala. To get the most recent Scala Plugin get the current [early access version](http://confluence.jetbrains.net/display/IDEADEV/EAP "Outgoing link (in new window)")
and install the Scala plugin from the official repository. Please follow the DBpedia &amp; IntelliJ Quick Start Guide
* [Eclipse](http://www.eclipse.org "Outgoing link (in new window)"): Please follow the [DBpedia &amp; Eclipse Quick Start Guide](Documentation.md/Eclipse?v=ajl "Documentation / Eclipse").
* [Netbeans](http://netbeans.org "Outgoing link (in new window)") also offers a Scala plugin.
<a name="h25-3"></a>

## 2. Overview

<a name="p27582-7"></a>

The DBpedia extraction framework is structured into different modules

* **Core Module** : Contains the core components of the framework.
* **Dump extraction Module** : Contains the DBpedia dump extraction application.

<a name="p27582-8"></a>

The Live, Wiktionary, and Server modules are not necessary for running the extraction and can be disabled from the pom.xml for that use case.

<a name="h25-4"></a>

## 3. Core Module

<a name="p27582-9"></a>

![http://www4.wiwiss.fu-berlin.de/dbpedia/wiki/DataFlow.png](http://www4.wiwiss.fu-berlin.de/dbpedia/wiki/DataFlow.png "http://www4.wiwiss.fu-berlin.de/dbpedia/wiki/DataFlow.png")

<a name="p27582-10"></a>

**Components**

* [Source](http://wiki.dbpedia.org/DeveloperDocumentation/Source?v=bms "Developer Documentation / Source") : The Source package provides an abstraction over a source of Media Wiki pages.
* [WikiParser](http://wiki.dbpedia.org/DeveloperDocumentation/WikiParser?v=hdy "Developer Documentation / Wiki Parser") : The Wiki Parser package specifies a parser, which transforms an Media Wiki page source into an Abstract Syntax Tree (AST).
* [Extractor](http://wiki.dbpedia.org/DeveloperDocumentation/Extractor?v=vqu "Developer Documentation / Extractor") : An Extractor is a mapping from a page node to a graph of statements about it.
* [Destination](http://wiki.dbpedia.org/DeveloperDocumentation/Destination?v=l9g "Developer Documentation / Destination") : The Destination package provides an abstraction over a destination of RDF statements.

<a name="p27582-11"></a>

In addition to the core components, a number of utility packages offers essential functionality to be used by the extraction code:

* **Ontology** Classes used to represent an ontology. Methods for both, reading and writing ontologies are provided. All classes are located in the namespace [org.dbpedia.extraction.ontology](http://www4.wiwiss.fu-berlin.de/dbpedia/scaladoc/org/dbpedia/extraction/ontology/package.html "Outgoing link (in new window)")
* **DataParser** Parsers to extract data from nodes in the abstract syntax tree. All classes are located in the namespace [org.dbpedia.extraction.dataparser](http://www4.wiwiss.fu-berlin.de/dbpedia/scaladoc/org/dbpedia/extraction/dataparser/package.html "Outgoing link (in new window)")
* **Util** Various utility classes. All classes are located in the namespace [org.dbpedia.extraction.util](http://www4.wiwiss.fu-berlin.de/dbpedia/scaladoc/org/dbpedia/extraction/util/package.html "Outgoing link (in new window)")

<a name="p27582-12"></a>

For details about a package follow the links.

You can find the complete scaladoc [here](http://www4.wiwiss.fu-berlin.de/dbpedia/scaladoc/index.html "Outgoing link (in new window)")

<a name="h25-5"></a>

## 4. Dump extraction Module
More recent configuration options can be found here: [https://github.com/dbpedia/extraction-framework/wiki/Extraction-Instructions](https://github.com/dbpedia/extraction-framework/wiki/Extraction-Instructions "Outgoing link (in new window)").

When the above link is 100% complete, we will remove this section.
<a name="p27582-13"></a>

The framework is undergoing a lot of refactoring, and the following sections are not 100% correct. For now, you should use the 'dump' branch for bump-based extraction.

    $ git clone git://github.com/dbpedia/extraction-framework.git
    $ cd extraction-framework
    $ mvn clean install
    $ cd dump
    $ ../run download config=download.properties.file
    $ ../run extraction extraction.properties.file

<a name="p27582-14"></a>

The extraction and download property files contain many documentation comments and can be easily adapted to your needs

<a name="h25-6"></a>

### 4.1. Configuration

<a name="p27582-15"></a>

All configurations are read from a Java properties file named dump/config.properties. After a fresh checkout you will need to copy it from the .default and modify according to your needs (e.g. like removing unwanted languages to be extracted).

<a name="p27582-16"></a>

The following properties are available:

* **dumpDir** The directory where the dumps are located. The DEF expects to see subdirectories of the type &#171;
`enwiki/[date]` " inside
* **updateDumps** If true, the extraction framework will download every dump which is either missing or not up-to-date. If you want to use your own dumps or don't want the framework to update the dumps, set it to false and be sure that (uncompressed) dumps are available in `dumpDir/&lt;lang&gt;/&lt;date&gt;/&lt;lang&gt;wiki-&lt;date&gt;-pages-articles.xml`.
* **outputDir** The output directory.
* **languages** The languages of the Wikipedia dumps to be extracted.
* **extractors** The extractor classes to be used for the extraction. See [Available Extractors](http://wiki.dbpedia.org/DeveloperDocumentation/Extractor?v=vqu "Developer Documentation / Extractor"). Language specific extractors can be configured using a property of the format **`extractors.{wikiCode}`**, e.g., `extractors.en`
<a name="h25-7"></a>

### 4.2. Running the dump extraction

<a name="p27582-17"></a>

Before you can start the extraction you need to install the framework into your maven repository by running `mvn install` from the `extraction`
directory.

The dump extraction is started by running `mvn scala:run` from the directory `extraction/dump`.

<a name="h25-8"></a>

### 4.3. Running Abstract Extraction

<a name="p27582-18"></a>

Abstracts are not generated by the Simple Wiki Parser, they are produced by a local wikipedia clone using a modified mediawiki installation.

In order to generate clean abstracts from Wikipedia articles, one needs to render wiki templates as they would be rendered in the original Wikipedia instance. So in order for the DBpedia Abstract Extractor to work, a running Media Wiki instance with Wikipedia data in a database is necessary.

<a name="p27582-19"></a>

See:

[http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/extraction_framework/file/d580c99b5bbc/core/src/main/scala/org/dbpedia/extraction/mappings/AbstractExtractor.scala#l66](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/extraction_framework/file/d580c99b5bbc/core/src/main/scala/org/dbpedia/extraction/mappings/AbstractExtractor.scala#l66 "Outgoing link (in new window)")

<a name="p27582-20"></a>

[http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/file/efc0afb0faa3/abstractExtraction/README.txt](http://dbpedia.hg.sourceforge.net/hgweb/dbpedia/dbpedia/file/efc0afb0faa3/abstractExtraction/README.txt "Outgoing link (in new window)")

<a name="h25-9"></a>

## 5. Step by Step Guide

<a name="p27582-21"></a>

Extraction on Ubuntu.

<a name="p27582-22"></a>

**Internationalization**

If you leave the **updateDumps** setting to false you could download the dump you are interested with from [http://dumps.wikimedia.org/backup-index.html](http://dumps.wikimedia.org/backup-index.html "Outgoing link (in new window)"), pick the latest complete one from `&lt;lang&gt;wiki` (e.g., `itwiki`) and choose the `pages-articles.xml.bz2` one (e.g., `itwiki-20120226-pages-articles.xml.bz2`). The input file must be placed in `dumpDir/&lt;lang&gt;/&lt;date&gt;` (e.g., `/srv/dbpedia/dumps/it/201220226/itwiki-20120226-pages-articles.xml.bz2`, if `dumpDir` is `/srv/dbpedia/dumps`).

<a name="h25-10"></a>

## 6. Server Module

<a name="p27582-23"></a>

This module is intended for testing the framework.

<a name="h25-11"></a>

### 6.1. Configuration

<a name="p27582-24"></a>

There are two Scala classes that configure the parameters of the server:

* In `org.dbpedia.extraction.server.Configuration`, you can configure the possible languages and URL to the mappings wiki API. * In
`org.dbpedia.extraction.server.ExtractionManager` in the function `loadExtractor`, you can configure the extractors that should be used by the extraction server. See
[Available Extractors](http://wiki.dbpedia.org/DeveloperDocumentation/Extractor?v=vqu "Developer Documentation / Extractor").

<a name="h25-12"></a>

### 6.2. Running the extraction server

<a name="p27582-25"></a>

Before you can start the server you need to install the framework into your maven repository by running `mvn install` from the `extraction` directory.

<a name="p27582-26"></a>

The extraction server is started by running `mvn scala:run` from the directory `extraction/server`. The standard port is 9999.

<a name="p27582-27"></a>

A browser window should open in which you can specify the language and the URI that you would like to extract.