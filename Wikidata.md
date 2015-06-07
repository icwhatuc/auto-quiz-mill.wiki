## Background

Wikidata provides access to structured data much like Freebase which will ultimately have its information ported over to Wikidata.  Here is an example of what their data looks like:

* [JSON](http://www.wikidata.org/w/api.php?action=wbgetentities&ids=Q95&format=json)
* [HTML](https://www.wikidata.org/wiki/Q95)
* [JSONFM](http://www.wikidata.org/w/api.php?action=wbgetentities&ids=Q95&format=jsonfm)

We can use this to transform trending searches, trending twitter topics (which can be hash-tags), facets in top NY Times articles into wikidata entities.  These entities have ids (like q95 for Google in the example above) and we can avoid duplication of entities that way.

## Relevant Endpoints

* [Get entity (google)](http://www.wikidata.org/w/api.php?action=wbgetentities&ids=Q95)
* [Search for entity (einstein)](http://www.wikidata.org/w/api.php?action=wbsearchentities&language=en&search=einstein&type=item)
* [Search for property (date of birth)](http://www.wikidata.org/w/api.php?action=wbsearchentities&language=en&search=date%20of%20birth&type=property)
* [Get a entity's property (einstein's date of birth)](http://www.wikidata.org/w/api.php?action=wbgetclaims&entity=q937&property=P569)

## Custom Modules

Requirements for our MediaWiki::Simple and MediaWiki::Simple::Entity modules are described below.

### MediaWiki::Simple

Whether we create a custom module that has the functionality we need to work with wikidata in Perl or python it should support a set of basic functionalities that are documented below.  Perl has MediaWiki::API for which we can just create a custom wrapper

#### getTopEntity($query, $opts)

* Available options should include
** raw_data : boolean - if this flag is set then return the exact response from wikidata API
** anything addition in $opts should be passed directly as parameter to the wikidata API
* Return value will be AQZ::Wikidata::Entity

#### getTopEntityName($query, $opts)

* Available options should include
** anything addition in $opts should be passed directly as parameter to the wikidata API
* Return value will be the string representing the entity name.

#### getEntities($query, $opts)

* Available options should include
** raw_data : boolean - if this flag is set then return the exact response from wikidata API
** anything addition in $opts should be passed directly as parameter to the wikidata API
* Return value should be an array of AQZ::Wikidata::Entity objects

#### getEntityByID($id, $opts)

* Available options should include
** raw_data : boolean - if this flag is set then return the exact response from wikidata API
** anything addition in $opts should be passed directly as parameter to the wikidata API
* Return value will be AQZ::Wikidata::Entity

#### getEntityNameByID($id, $opts)

* Available options should include
** anything addition in $opts should be passed directly as parameter to the wikidata API
* Return value will be the string representing the entity name.


### MediaWiki::Simple::Entity

This will be a simple representation of the entities.  It will support a list of common things we need from the entities.

#### getURL

Return an url like https://www.wikidata.org/wiki/Q95.

#### id

Return the entity id (ex: q95).

#### getProperties

Return a hash of property names as keys and the corresponding values.