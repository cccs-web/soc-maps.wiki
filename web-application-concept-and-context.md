## CCCS Web Map Publishing Application&mdash;A Discussion of Current Challenges and Possible Future Directions


**!!!!CONCEPT!!!!** 


A platform that allows you to easily create, upload, publish and embed your maps into your website.

After that is in place we can switch our focus to providing some rich interactions for on the fly queries.



### Progress-To-Date

**ALERT:** CCCS' work to develop an application to publish maps is occurring in two silos.  We wish to change this so that CCCS' development efforts [led by @pwhipp] is integrated directly with those of [Kartoza](github.com/kartoza). This issue is addressed briefly here, and in more detail under separate cover.

---


**Status Report: Kartoza**

[Kartoza Pty](github.com/kartoza) has provided CCCS with a stack of OpenSource software bundled as a [Docker](https://www.docker.com/) application. This software stack responds to the following CCCS concerns: 

- presenting data for consumption in a web browser;

- allowing maps to be simultaneously broadcast over the network; this is accomplished by creating parallel software environments that communicate over assigned ports

- allowing users to load in data from designated repositories; this is accomplished via custom 'import' scripts being authored and maintained by @NyakudyaA

Upon a period of review of the Docker application bundle, CCCS has asked to discontinue efforts for Docker integration [01 December 2014]. Our reasons are as follows:

1. CCCS has a limited grap of many aspects for the Docker-based set-up.  Firstly, it is unclear to us exactly what our 'Docker application' "is".  The set-up scripts suggest that we're running not one "CCCS" application, but instead a "CCCS-bundle" comprised of a suite of individual Kartoza docker applications, each wrapping a pre-configured application entity (e.g. postgreSQL, QGIS Server. Looking through the scripts, we can see how certain configuration options are being passed into Docker, but it is hard to evaluate and learn from how different application are configured to communicate with one another.  For example, Paul has been struggling to identify how, within docker, the system is configured to pass data manipulated with QGIS to present data layers to the browser. CCCS would like more direct access and exposure to the application system architecture, and to communicate with applications directly rather than via a docker layer.

2. The aspect of scripting data loading into the Docker-embedded database is also somewhat troublesome from CCCS' perspective. Scripting the psql data import means maintaining bundles of import scripts, each of which must be assiduously tracked kept up-to-date in order for the script to work.  The is a level of maintenance that we cannot afford in the long term (though using our current scripts for tutorials and examples is fine; these scripts can be periodically updated as long as appropriate cautions declared to end users.)

3. CCCS has also had some difficulty learning how to interact with data via Docker.  We are unsure how to point the Docker application to the specific *.qgis file that we wish to server (it is hard coded into the loader?).  Do we have to re-load the docker app each time we make a change to the qgis file in the source repo?  How is docker referencing a source repo outside of its own container?  Via ssh / html paths?  What happens when these paths change?

4. CCCS also asked to stop Docker-related development due to concerns for the large size of each Docker app (or, app suite). Each of CCS Docker repositories is rather large in size.  [%%% NOTE SIZES %%%] While this is managable from the standpoint of sharing a development environment for web mappers (allowing them to see how the web mapping application presents data), it makes less sense other CCCS purposes, such as serving multiple maps for consumption on the site.  With only a few maps online, we'd quickly start incurring unnecessary costs for excessive utilization of storage space.


In addition to the integrated software package, Kartoza has also been leading efforts to help get QGIS server (or any wms-based project) to show in our Django-based website. Toward this end, Kartoza [@timlinux and @ismailsunni] wrote a simple django application: [django-wms-client](https://github.com/kartoza/django-wms-client) to facilitate  publication of QGIS Server (or any [WMN](http://en.wikipedia.org/wiki/Web_Map_Service)-based project) as a django app that can be embeded into any other django project (e.g. [Mezzanine CMS](http://mezzanine.jupo.org/)).​ This wms-client is currently configured as a standalone project (mainly for testing). For django itegration,  Kartoza proposes publishing the app to pypi and then provide instructions for deploying and running it as a django app that can be embeded into any other django project (e.g. [Mezzanine CMS](http://mezzanine.jupo.org/)).

[NOTE: Deployment within Django is achieved by adding django-wms-client to INSTALLED_APPS, doing a django sync / migration and then ​adding in your maps using the django admininistration panel. An overview of django-wms-client functionality is provided in the [README](https://github.com/kartoza/django-wms-client/blob/develop/README.md).]

@ismailsunni has been charged with testing django-wms-client integration wtih mezzanine. Kartoza has pledged to come back with more details of best practice on how to directly embed maps into your CMS documents.


**Status Report: CCCS**

CCCS wishes to continiue our work to develop a python-centric software stack and deployment framework. Bundling of software and services will occur using the Django web framework. Our maping software application should be deployable as a Django module.

@pwhipp has been working to ascertain out the Kartoza software stack and to and re-create it in the context of the Django web framework [see notes above concerning our challenges of the Docker set-up].  From my understanding, Paul's efforts include getting QGIS server to work under [nginx](http://nginx.org/) [a task related to the server's internal configuration](https://github.com/cccs-web/core/tree/master/deploy/production).

From's his work, Paul's interpretation of the currently-available wms clients for consuming [QGIS Server](http://www.qgis.org/en/site/about/features.html?highlight=server#qgis-server) [namely 
[QGIS-Web-Client](https://github.com/qgis/QGIS-Web-Client) and [django-wms-client](https://github.com/kartoza/django-wms-client)] is that each is intended to serve a single *`.qgs` file. [*A brief aside*: Paul submitted a pull request to django-wms-client that brings its requirements up to date so that it can be installed more easily. THis includes a bug fix to address [issue # 27](https://github.com/kartoza/django-wms-client/issues/27).]

CCCS is still exploring how to present different maps for consumption to individual web pages (or map viewing frames).  We have been working on the assumption that it would be 'best' (or at least, 'possible') to serve multiple qgs projects without needing a separate server running for each one (i.e., per the methods descibed in Tim's 2012 blog entry, with the challenge for Django-integration being that the [QGIS Server](http://www.qgis.org/en/site/about/features.html?highlight=server#qgis-server) wont serve other *.qgs files even if we clone the wms-client for each.

Tim has clarified that QGIS server presents a series of QGIS projects using the standard web services : [Web Mapping Service](http://en.wikipedia.org/wiki/Web_Map_Service) (WMS) and [Web Feature Service](http://en.wikipedia.org/wiki/Web_Feature_Service) (WFS). These services can be consumed by various clients including [OpenLayers](http://openlayers.org/) and [Leaflet](http://leafletjs.com/). The WFS specification allow one to ask for available layers to and selectively display all or a subset thereof.​ Tim also explained that each [QGIS-Web-Client](https://github.com/qgis/QGIS-Web-Client) can serve only a single QGIS project (i.e. a `*.qgs` file) due to how the web client is tied into the specific QGIS project it renders.

Tim also clarified that his concept for web publication architecture did not include the QGIS web client.  He noted that our initial discussions were centered around using a 'pure' OpenLayers3 or Leaflet implementation with some added 'extras' for managing layer ordering. This is the underlying logic in the development of the [django-wms-client](https://github.com/kartoza/django-wms-client). Following this approach, CCCS would publish your projects via QGIS server and then register those projects in the django-wms-client app, which would then deliver them as a Leaflet (or Openlayers) project. Tim notes that the app already does a decent job of service discovery when you point it to a WMS [URL](http://en.wikipedia.org/wiki/Uniform_resource_locator).



### (Possible) Future Directions

To carry our web application development work forward, we need to establish and agree upon team workflow and and production pipelines.  From there, we need to provide a functional demonstration / "proof-of-concept" and then to extend our supporting documentation. 

The following are CCCS' considerations of the two options Tim presented for future web application development:

**Option 1**

To use QGIS Web Client as the platform for map delivery we would need to update the [QGIS-Web-Client](https://github.com/qgis/QGIS-Web-Client) to automatically generate and deploy WMS client configuration files. @timlinux recommends against this approach. The QGIS Web Client, Tim explains, is a 'heavy' app that essentially trying to replicate a read only experience of the original desktop QGIS project. Though it does have one nice feature in that it supports pdf 'print' generation on the server side which will be difficult to otherwise replicate.

**Option 2**

We further extend the wms-client to a) allow the inclusion of multiple WMS services into a single map and b) provide a legend widget where layers can be drag-dropped to reorder them and checkbox hidden / show.

This is my preferred way as it is generic (e.g. not tied in to QGIS project files).

---

CCCS has also identified a third potential option.  We would appreciate any insights you have into the application.


## CCCS' Considerations, Usage Scenarios, and Usability Priorities

There is, however, a feature of QGIS that allows one to embed layers and groups from other projects and therefore to effectively bypass this issue by creating numerous small projects [each focused on a particular theme (e.g. infrastructure)] and then nesting these projects on an ad hoc basis.

With this approach you can 'pick and mix' different thematic elements into a master project and then publish that master project. There is an added benefit in that you have a canonical instance of each layer that propagates its changes into all projects where it is embedded.





Once that is done, I'll be able to import existing QGIS projects and generate the required OL presentations of the maps.

Once that is in place we would like to come back to you to define further requirements - we can add capabilities like map querying, dynamic overlays, layer switchers, whatever you need basically - ideally we would do this in a generic and re-usable way.


## Related Discussions:

 
### Integration of Team Development Efforts

CCCS originally envisioned that the `/cccs-web/soc-maps/` repository would be used for map application development, with work from the 'soc-maps' repository being ported into the `/cccs-web/core/` in much the same way as our other application modules.

Paul's work is  currently occurring under the ['staging'](https://github.com/cccs-web/core/commits/staging) branch of `/cccs-web/soc-maps/`.

I would appreciate if Paul could contribute some clarification for why we chose a different path.


### Repository Management and Version Control

A discussion on data repository management and version control can be found [here]().


 ing. This is where GeoGig comes in (which Admire is now working on as a follow on to his initial work doing data ingestion from shapefiles into PostGIS). So each time your datasets change we should be able to commit that change, much like a geospatial git repository - with feature level diffs.



