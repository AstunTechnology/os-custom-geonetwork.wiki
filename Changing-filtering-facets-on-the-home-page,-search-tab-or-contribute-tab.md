# Overview

The various filtering facets ("Browse by" and "Resource Type" on the home page, or the facets on the left-hand side of both the search and contribute tabs) are defined in [config-summary.xml](https://github.com/AstunTechnology/custom-geonetwork/blob/os-310x/web/src/main/webapp/WEB-INF/config-summary.xml), with the actual values defined by what's in the lucene index. It is possible to change the order of the facets, which tab they appear on, and their display labels, quite easily. Adding new facets (such as the OS NGD) is a more complex process. Changing the actual values shown for each facet is also more complex as it involves changing how terms are indexed.

Note that in general any changes to the filtering facets, or homepage restyling will require clearing the JS and Formatter caches in Admin Console -> Tools. Changes to the index, such as adding a new term, will require reloading the index configuration and re-indexing, also in Admin Console -> Tools.

**If the change doesn't seem to "take", eg you see URIs rather than term labels in the facet or the homepage, then GeoNetwork needs to be restarted.**

## Basic changes

**... to facet order, which tab they are displayed on, and their display labels**

The basic definitions of facets are in [config-summary.xml](https://github.com/AstunTechnology/custom-geonetwork/blob/os-310x/web/src/main/webapp/WEB-INF/config-summary.xml). They are defined in the facets section, and then added to either of the `summaryTypes` sections, where `details` equates to the search tab and `manager` to the contribute tab.

A facet has three mandatory attributes:
* Name- the unique name for this facet
* indexKey- the name of the key in the lucene index to be used for the values
* label- a key for a display label in [en-custom.json](https://github.com/AstunTechnology/os-custom-geonetwork/blob/main/geonetwork/catalog/locales/en-custom.json)

There are a number of optional attributes:
* localised- should this value be multi-lingual if the catalog is configured for it
* classifier- if the facet is hierarchical (more later) what is the name of the classifier in [config-spring-geonetwork.xml](https://github.com/AstunTechnology/custom-geonetwork/blob/os-310x/web/src/main/webResources/WEB-INF/config-spring-geonetwork.xml)

In the summaryType definition, each facet is represented as an item with the following attributes (only facet is mandatory):
* facet- the name for the facet as defined in the facets section
* max- the maximum number of values to show
* sortBy- value for string or numValue for number
* sortOrder- sort in ascending or descending order
* translator- how to convert URIs to text labels

The order that the facets are displayed in, and the tab that they are displayed on, is dictated entirely by this file.

**Thesaurus updates**

These can be done by deleting the old thesaurus in admin -> classification systems, and uploading a replacement. Since the thesaurus name is used in the Citation Identifier it's important that the new thesaurus has the same file name as the old one.

Formatting considerations:

* The `rdf:Description rdf:about` URI should not contain the # symbol
* The `skos:prefLabel` should be human-readable as this is used as the display label in the GeoNetwork UI

It may be necessary to re-index the catalog after a change.


## Home Page changes

After defining the facet that you wish to use as a "Browse by" option, then note the facet name, and label, as defined above.

Follow the example elements for ngdKeywords below to add an additional title radio button to [home.html](https://github.com/AstunTechnology/custom-geonetwork/blob/os-310x/web-ui/src/main/resources/catalog/views/default/templates/home.html):

```
<h4>
          <span data-translate="">browseBy</span>
          <span
            data-ng-show="(searchInfo.facet['inspireThemes'].length > 0 && searchInfo.facet['topicCats'].length > 0) || 
            (searchInfo.facet['inspireThemes'].length > 0 && searchInfo.facet['ngdKeywords'].length > 0) || 
            (searchInfo.facet['topicCats'].length > 0 && searchInfo.facet['ngdKeywords'].length > 0)">
            <label data-ng-show="searchInfo.facet['inspireThemes'].length > 0">
              <input type="radio" name="browse" value="inspire" data-ng-model="browse"/>
              <span data-translate="">inspireThemes</span>
            </label>
            <label data-ng-show="searchInfo.facet['topicCats'].length > 0">
              <input type="radio" name="browse" value="topics" data-ng-model="browse"/>
              <span data-translate="">topicCats</span>
            </label>
            <label data-ng-show="searchInfo.facet['ngdKeywords'].length > 0">
              <input type="radio" name="browse" value="ngdKeyword" data-ng-model="browse"/>
              <span data-translate="">ngdKeywords</span>
            </label>
          </span>
          <label
            data-ng-show="searchInfo.facet['inspireThemes'].length > 0 && searchInfo.facet['topicCats'].length == 0 && searchInfo.facet['ngdKeywords'].length == 0"><span
            data-translate="">inspireThemes</span></label>
          <label
            data-ng-show="searchInfo.facet['topicCats'].length > 0 && searchInfo.facet['inspireThemes'].length == 0 && searchInfo.facet['ngdKeywords'].length == 0"><span
            data-translate="">topicCats</span></label>
          <!-- extra browse by label for NGD theme" -->
          <label
            data-ng-show="searchInfo.facet['ngdKeywords'].length > 0 && searchInfo.facet['topicCats'].length == 0 && searchInfo.facet['inspireThemes'].length == 0"><span
            data-translate="">ngdKeywords</span></label>  
        </h4>
```
In the div with class row below, use the following example to add the span where the values will actually appear:

```
<span data-ng-repeat="(key, facet) in searchInfo.facet['ngdKeywords']"
                data-ng-show="browse === 'ngdKeyword'"
                class="col-xs-12 col-sm-6 col-md-4 chips-card">
            <div class="badge-result badge-result-topic clearfix">
              <a class="pull-left clearfix"
                title="{{facet['@label']}}"
                role="link"
                data-ng-href="#/search?facet.q=ngdKeyword%2F{{facet['@name'] | encodeURIComponent | encodeURIComponent}}">
                <span class="badge-icon badge-result-topic pull-left">
                  <i class="fa fa-3x fa-table gn-icon gn-icon-{{facet['@label']}}"></i>
                </span>
                <span class="badge-text pull-left">
                  <span class="gn-icon-label">{{facet['@label']}}</span>
                </span>
              </a>
              <span class="badge pull-left">{{facet['@count']}}</span>
            </div>
          </span>
```

The icons used for each value are defined in the section above with `gn-icon-{{facet['@label']}}`. Therefore each facet value must be have a definition in [gn-icons.less](https://github.com/AstunTechnology/custom-geonetwork/blob/os-310x/web-ui/src/main/resources/catalog/style/gn_icons.less), with a variable that relates to an icon uniCode from fontawesome v4.4. To add a new icon, get its code from https://www.fontawesomecheatsheet.com/ (ensuring it's from v4.4 or earlier) and then find the correct variable from https://github.com/FortAwesome/Font-Awesome/blob/4.x/less/variables.less.

The end result is something like this, where `@fa-var-university` maps to icon `University` with uniCode `f19c`:

`.gn-icon-AdministrativeAndStatisticalUnits:before {content: @fa-var-university }`

To match INSPIRE theme colours, [here is the reference css](https://github.com/AstunTechnology/custom-geonetwork/blob/os-310x/web-ui/src/main/resources/catalog/style/inspire/iti.css)

## Adding an entirely new facet

Before you can define an entirely new facet (compared to editing an existing one, as outlined above) it must be added to the lucene index. This is done on a per-profile basis, and is defined in [index-fields/default.xsl](https://github.com/AstunTechnology/iso19139.gemini23/blob/3.10.x/src/main/plugin/iso19139.gemini23/index-fields/default.xsl). In general the iso19139-based profiles inherit the definition from iso19139 but additional terms can be added to the index definition for any profile, for example:

```
<xsl:import href="../../iso19139/index-fields/default.xsl" />

   <xsl:template mode="index"
      match="gmd:MD_Keywords[gmd:thesaurusName/gmd:CI_Citation/
                  gmd:title/gco:CharacterString='Ordnance Survey NGD vocabulary']/
                  gmd:keyword[normalize-space(gco:CharacterString) != '']">
      <Field name="ngdKeyword" string="{string(normalize-space(gco:CharacterString))}" store="true" index="true"/>
  </xsl:template>
```
Note the `normalize-space` function, which ensures that errant carriage-returns, line-endings and spaces are not added to the index. 

**Note also that the title of your Thesaurus, as entered in records, MUST match the title above or the record will not be added to the index.**

The next step is to add a classifier, which determines how the thesaurus terms are displayed in the search facet. The various options are set out in https://github.com/geonetwork/core-geonetwork/wiki/201411HierarchicalFacetSupport.

New classifiers must be added to [config-spring-geonetwork.xml](https://github.com/AstunTechnology/custom-geonetwork/blob/os-310x/web/src/main/webResources/WEB-INF/config-spring-geonetwork.xml), and look like this:

```
<bean id="ngdKeywordClassifier"
        class="org.fao.geonet.kernel.search.classifier.TermUri" lazy-init="true">
    <constructor-arg name="finder" ref="ThesaurusManager"/>
    <constructor-arg name="conceptScheme" value="http://os.uk/vocabularies/ngd"/>
  </bean>
```
The facet can then be defined in config-summary.xml, as outlined above, like this:

```
<facet name="ngdKeyword" label="ngdKeywords"
           indexKey="ngdKeyword"
           classifier="ngdKeywordClassifier"/>
```
Then it can be added into either the search facet or the contribute facet like so:

```
<item facet="ngdKeyword"
            translator="term:http://os.uk/vocabularies/ngd"/>
```

## Some useful reference pages

* https://github.com/metadata101/iso19139.rndt/issues/29
* https://github.com/geonetwork/core-geonetwork/wiki/201411HierarchicalFacetSupport

# Changes needed in GeoNetwork 4.x

In GeoNetowrk 4.x the indexing is happening dynamically so as long as the thesaurus is loaded correctly, the facets can be added as needed on the home page or in amongst the filtering facets on the Search and Contribute Board pages.

## Thesaurus updates

A user with Administrator privileges can add a new Thesaurus into the catalog like so:

* navigate to Admin Console > Classification systems > Thesaurus
* select `From local file` from the **Add thesaurus** button
* set the `Thesaurus type` to **Theme**, `Origin` to **external** and upload the relevant thesaurus file by clicking (or dropping it on) the green `Choose or drop files here` button

## Home page changes

As long as the thesaurus is loaded in the catalog, adding the facet to the Home page can be done from the `Admin console > Settings > User interface` page by adding the following block of code to the `Home page > Facets configuration` sub-section:

```
  "th_os-ngd_tree.default": {
    "terms": {
      "field": "th_os-ngd_tree.default",
      "size": 100,
      "order": {
        "_key": "asc"
      },
      "include": "[^^]+^?[^^]+"
    }
  },
```

## JSON translation changes

In order for the facet name to appear correctly on the Home page you will need to add the following to the `en-custom.json` file:

```
"facet-th_os-ngd_tree": "OS National Geographic Database"
```