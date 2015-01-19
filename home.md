Thanks for visiting `/soc-maps/`&mdash;an application for the mapping of social data.

<<<<<<< HEAD
## Toward a Coherent System of Managing and Publishing Geospatial Information

### Managing Spatial Data Repositories

#### Concept

CCCS maintains a separate geospatial data repositories for publicly-available data that can be displayed on the [CCCS website](http://crossculturalconsult.com/) and distinct from data specific to each of our client projects (which typically include a mixture of of both public and proprietary data sources). CCCS' archive of publicly-available data is currently managed via ['GitHub'](https://github.com/cccs-web) <i class="fa fa-github"></i> at [/cccs-web/soc-maps/](https://github.com/cccs-web/soc-maps).

Our first, most fundamental, challenge with regard to data management related to how to store and link GIS data (and databases) to best ensure that data are appropriately managed, version-controlled, stored and shared across projects. We wish to avoid excessive and un-tracked branching of information. Related to this challenge are decisions about data storage formats. Most GIS data we receive come in the form of shapefiles. To archive these data (and to preserve along with them the associated meta-data, including 'original' file names and name of the data source), CCCS is currently using [postgreSQL](http://www.postgresql.org/).  Our idea is that using databases to manage shapefiles will also facilitate better interoperability and referential integration with other data types. Among other database applications, postgreSQL is arguably best suited for management of spatial data. The merits of the added efforts of database utilization, however, are not a matter about which CCCS is sufficiently informed at this moment in time.


#### Initial Approach and Current Standing


**Repositories and GeoSpatial Data Management**

CCCS' early development work utilized GitHub to version-control both the web mapping software application as well as the spatial data that we intended to referenced by that application: [/cccs-web/soc-maps/](https://github.com/cccs-web/soc-maps).  While this approach made it convenient for simultaneously sharing both spatial data and the applications' code base within one repository to our various developers and application users, both CCCS' IT expert, [Paul Whipp](http://www.paulwhippconsulting.com/), and our GIS consultants, [Kartoza Pty.](http://kartoza.com/), recommended against this 'combined' approach. Factors cited in their recommendations include: 1) the Git version-control system is non-optimal for management of spatial data unless it is in some plain text format like GML (geographic markup language) or CSV, 2) repository size for spatial data tends to grow too large for Git manage effectively [e.g., one tends to start encountering timeout errors when cloning and pulling larger repositories, and the system may not be able to manage any single file over 2 gigabytes in size (such as a a dump of a spatial database)].

Following the advice of our consultants, CCCS adopted an alternative system for sharing spatial data using [BTSync](https://www.btsync.com/en/).  While this approach has the advantage of allowing us to share larger-sized repositories of spatial data outside of Git, it has the disadvantage of creating parallel data sources (i.e., the shared BTSync repository on the client side and the sever-side 'production' repository.  Another disadvantage of the BTSync approach is that data are not version controlled.  We therefore view the BTSync data-management approach as a 'temporary' solution.

CCCS and Kartoza Pty have settled on using the ['GeoGig'](http://geogig.org/) platform (formerly GeoGit) for distributed version-control of shapefile data&mdash;for the vector datasets. The GeoGig software allows users to import raw geospatial data (currently from Shapefiles, PostGIS or SpatiaLite).

Kartoza has contributed some to investigating use of the GeoGig application, though CCCS has yet to receive a briefing about the particular details of this work.  Kartoza invoices to CCCS suggest that most of the work relates to embedding GeoGig into a Docker image; CCCS has requested Kartoza review of work charged for Docker-related development on the grounds that our request to stop all Docker-related development was issued prior to this work being conducted.



**Data Storage Formats**

With regard to the creation and management of geospatial data in a [postgreSQL](http://www.postgresql.org/) database format, the current standing is is as follows:

Kartoza Pty. created [scripts to load both CCCS' public geospatial data repository](https://github.com/cccs-web/soc-maps/blob/master/public_loader.sh) and [that of our clients]((http://gitlab.crossculturalconsult.com/abadi/esms-maps/blob/master/loader.sh) into postgreSQL. As introduced above, these script reference data that is currently stored in BTSync repositories.  CCCS 'public' data resides on our local machines and on the server at `/home/sync/cccs-maps/public/` [15.0 GB].  Our client projects are organized by name within the umbrella directory `/home/sync/cccs-maps/private/`.

In their current formulation, the data import scripts load shapefiles into a [postgreSQL](http://www.postgresql.org/) that is embedded within a [Docker container](https://www.docker.com/) [^1] As indicated above, CCCS has asked to eliminate Docker from our system architecture and team work flow

[**NOTE^1:** Docker is a software application that CCCS has requested be eliminated from our software application stack.]

To facilitate the movement away from Docker, CCCS dumped these databases and re-imported them directly to our server's postgreSQL database.  In this process, we renamed each database as follows:

   * [cccs_gis](https://github.com/cccs-web/soc-maps/blob/master/cccs-gis.pg_dump)

   * [abadi_gis](http://gitlab.crossculturalconsult.com/abadi/esms-maps/blob/master/abadi-gis.pg_dump) [^2]

These copies of these database dumps are available via their respective repositories (linked above). **Please verify that your databases are appropriately renamed on import.**

[NOTE^2: The Docker-oriented data import scripts for CCCS' repository appear to have worked fine. [Those for our client project](http://gitlab.crossculturalconsult.com/abadi/esms-maps/blob/master/loader.sh), by contrast, [return many errors](http://gitlab.crossculturalconsult.com/abadi/esms-maps/blob/master/error-report.txt).  It is unclear if the data we are seeing is the same as what Kartoza is seeing. Also, our client project had a record of numerous `*.lyr`.  CCCS has recently converted these to a non-proprietary format so that they can also be loaded. We raise these points here for context; they are elaborated in the [respective client project wiki]()].


#### Overcoming Challenges&mdash;Next Steps


**Toward a Revised Software Stack for GeoSpatial Repository Management**

As indicated above, CCCS would like to revise our current stack of software applications for geospatial data management. The tools we would like to use are:

1. [Git-annex](http://git-annex.branchable.com/)
2. ['GeoGig'](http://geogig.org/)
3. [postgreSQL](http://www.postgresql.org/) 


This is our current vision for a data management workflow:

1. Geospatial data is obtained from public sources and clients either as vector data [such as shapefiles] or as raster data [such as high-resolution satellite imagery]. These data are initially stored in a 'regular', non-version-controlled file system (i.e. downloaded to your local hard drive upon receiving the data).
1. Vector data are loaded into a [postgreSQL](http://www.postgresql.org/) database that is version-controlled using ['GeoGig'](http://geogig.org/)
1. Raster data are loaded into [S3](http://aws.amazon.com/s3/) and version-controlled using [git-annex](https://git-annex.branchable.com/) [NOTE: This solution may not be feasible. See further discussion, below.].

This proposed software stack and workflow *should* allow us the capacity to share and manage data without the many challenges associated with reliance on both Git and BTSync (both of which require that users download the full contents of a data repository, even if they are only interested in using a limited sub-set of that data). Use of postgresSQL and S3 have the added advantage of allowing us to free ourselves from constantly changing import scripts to account for revisions to our file directory structure.


*Next Steps for Integrating GeoGig*

With regard to moving forward with ['GeoGig'](http://geogig.org/) in particular:

CCCS needs to create separate GeoGig repositories for 'public' data and for each of our 'client' projects (focusing initially on 'abadi'. The GeoGig repositories must have their 'MASTER' branch hosted on CCCS' servers. 

CCCS progress with regard to enabling GeoGig on our server for shared team access:

   1. We installed GeoGig to our data server:<br />

		geogig@ip-10-167-186-14:/home/aaron$ geogig version

		Project Version : 1.0-beta1
		Build Time : August 14, 2014 at 17:44:46 ART
		Build User Name : Gabriel Roldan
		Build User Email : gabriel.roldan@gmail.com
		Git Branch : r1.0-beta1
		Git Commit ID : 9aae709f4f451802a09c14293c92a46372c868bd
		Git Commit Time : August 14, 2014 at 17:43:33 ART
		Git Commit Author Name : Gabriel Roldan
		Git Commit Author Email : gabriel.roldan@gmail.comG
		Git Commit Message : Set version to 1.0-beta1


   1.  We created a 'geogig' user added the appropriate the PATH variable to the user's `/bashrc` file to allow the user to call the geogig application
   1. We created a DNS entry to link traffic coming in from http://geogig.crossculturalconsult.com to our desired geogig server

**Remaining tasks** to get the GeoGig set-up "working" for our current map-production needs are:

   1. We need to configure nginx appropriately to allow us to push and pull data to each GeoGig project (this is an issue for @PaulWhipp)

   1. Once GeoGig is up on the server, we then need to import all our existing data (this is an issue for Kartoza, @timlinux).  In addition to shapefiles, [it is possible to import postgreSQL data into GeoGig](http://geogig.org/workshop/workshop.html).
   * It remains unclear to CCCS what is occurring in [the GeoGig 'import' process](http://geogig.org/docs/data/import.html).  That is: What happens if we import both a postgreSQL database as well as shapefiles?  Are each of these "objects" a unique GeoGig entity, meaning that--as with our current Git-managed repositories--the shapefiles are managed *in situ* and would remain separate and distinct from any postgreSQL database entities? Or does GeoGig re-structure the data as part of its 'import' process (such as when importing data into postgresSQL] so that neither 'source'file object is relevant to GeoGig after the initial import? If the later is the case, are the challenges of importing multiple and different PostregreSQL databases into GeoGig the same as they would be for merging databases within PostregreSQL (e.g. conflicting schema names)?  Does GeoGig allow us to re-export its data as a single postgreSQL database, or does it keep each file entity separate?

[*Tangentially related:* Is GeoGig linked to its own database back-end? To what extent does GeoGig system act as the database, and how does it version control changes to it's own database?]

IMPORTANT: With respect to the data uploaded to postgreSQL, please remember to keep track of meta-data, including the project file name. [@PaulWhipp ideally, we'd also want some for of a script that would allow us to upload shapefile data into the [document management system](https://github.com/cccs-web/docmeta).]

   1. We'll need to improve our documentation and team understanding about GeoGig database management. As the several questions raised above indicate, CCCS current understanding of how GeoGig manages data is limited. We would like to learn more about the extent to which it is possible (and recommended) to use GeoGig to manage and version-control other data (such as census data of socio-economic indicators). We should spend some time to identify and prioritize needed tutorials and coaching sessions of data management using GeoGig as our version-control system.

*Next Steps for Integrating Git-annex*

The git-annex documentation suggests that people are using it with files stored on S3 [[ex. 1](http://git-annex.branchable.com/special_remotes/S3/), [ex. 2](http://git-annex.branchable.com/tips/using_Amazon_S3/)], which can be utilized as a [VCS](http://en.wikipedia.org/wiki/Revision_control).  The challenge for our use case, I suspect, is to have raster data stored in S3 be accessible to data manipulation software such as QGIS without too much hassle (especially given that all client data must be kept private. and requiring the use of permission rules). One option that may help in this regard is to [mount S3 as a file system directory](http://juliensimon.blogspot.com/2013/08/howto-aws-mount-s3-buckets-from-linux.html). Greater investigation into the implications is needed before pursuing this option.





### CCCS Web Map Publishing Application&mdash;Concept


As CCCS makes greater use of geospatial analysis to support our work in the field of social impact assessment, we would like to have an easy way to showcasing our work.  We therefore commissioned work to on a web mapping software application that extends our Django-based web framework, which CCCS hosts at [crossculturalconsult.com](http://crossculturalconsult.com), to facilitate the production of cartographic data visualizations.

As indicated above, CCCS wishes for all work to be viewable easily within the [CCCS website](http://crossculturalconsult.com/) [https://github.com/cccs-web] as a unified "user environment" for technical writers as well as for clients.

CCCS clients have cloned versions of CCCS' data management and web-publishing infrastructure <i class="fa fa-git-square"></i> to allow for self-contained "data dumps" to be provided to clients so that they can be spun-up as unique machines. 
Private client data is managed independently and presented on cloned version of the CCCS website.  To maintain the greatest control of client data (as well as privacy with regard to our client-specific work), we managed client-project repositories on CCCS web-servers, using the 'Gitlab' software package to facilitate graphical user interface (GUI) management and of repository version-controlling.  The 'Gitlab' software also includes a wiki platform to maintain meta-level discussion of the project and file system, as well as a task "ticketing" system for raising work requests ("issues") assigning these requests, and tracking request completion.

Our second major challenge relates to how to present geospatial data in "published" formats (including publishing as text to both the web and to printed documents).


At present, we would like to engage the help of a mapping expert help us develop and deploy a web mapping application to rapidly and readily visualize geospatial information. Indicative operations include: uploading and presenting shapefiles, toggling on and off data layers, customizing colors and transparencies, ordering and editing information and data tables, and creating dynamic means of visualizing data, such as depicting relative size of village population that dynamically scale to zoom levels. Specific issues and requests will be issued via GitHub: https://github.com/cccs-web/core/. Web application development will be in the public domain, but all client data shared for this assignment is considered strictly confidential.

...


CCCS needs to present many complex annotated maps. These maps require interactive features akin to google maps where layers are shown/hidden, features are highlighted and spatial analysis may be performed.

We need to have multiple qgs projects and their datasources present as distinct, separate layered maps much as they do in QGIS desktop in a web browser. These maps will ideally be embedded in other html page content.

when clicking on 'view', the user is taken to a layered map more like the one that I believe should be presented in the QGIS-Web-Client rather than a single png tile layer of the project file.

---


1. Integrate with our current Django web environment
 * INITIAL: Leaflet / OL3
        * QUESTION:

1. Allow reproducible installation for anyone cloning our repos with limited knowledge of code
 * INITIAL: primarily through ready to run docker containers and some help docs.
 * CHANGED TO: python module, virtualenv, pip install, clear documentation

1. Load quickly on client browsers
   * Mapproxy - we would need to pretile / cache maps

1. Allow shapefiles to be easily loaded into map application
   * Using GeoNode might be better for this requirement. Otherwise we can write a shp importer for django (based on prior code of ours

1. PostgreSQL administration needs to be documente
   * Github wiki

1. Layer color
1. Layer transparency
   * SLD (Geonode) or QML (QGIS)

1. Layer order
* We would need to use a thicker client e.g. QGIS Web client or add some JS to OL3 / Leaflet to let user drag and drop layer order then generate a fresh request (but that will kille tilecachability)

1. Capability to manage files
* Again GeoNode might be better on this
        * COMMENT:  need to clarify

1. Group files into directories (helpful to toggle on- and off-views for multiple files)
* Via QGIS projects

1. Capability to support analysis
* Custom QGIS filters / Query views and WPS are options

1. Calculate distances from and between points
* WPS + Javascript

1. Capability to visualize distances (such as creating a circulate around to point to extend a certain distance, or creating a fixed line element of a specific length that can be moved and rotated like a 'measuring stick)
* WPS + Javascript

1. Facilitate custom queries such as "how far away from that airport is this house" or " show rings indicating distances at intervals of 10 meters from point, extending out 50 meters)
* WPS + Javascript

---

From the list of requirements you have I think we need to look at maybe a hybrid solution e.g. using GeoNode for user uploaded layers which will be sortable etc. and then using QGIS for the basemap which will be precached and not sortable etc. Of course that depends on how flexible we need to be with the base mapping layers.


---

The QGIS 'map' as published via QGIS server is merely a collection of WMS layers. Layers, Groups or the whole project can be referenced by http GET or POST WMS GetMap requests. e.g. this fetches a single map tile:

http://map1.tracks4africa.net/cgi-bin/mapserv?map=T4A_DHL&LAYERS=africa_as_one&TRANSPARENT=true&FORMAT=image%2Fpng&REPROJECT=true&ISBASELAYER=false&VISIBILITY=true&SERVICE=WMS&VERSION=1.1.1&REQUEST=GetMap&STYLES=&EXCEPTIONS=application%2Fvnd.ogc.se_inimage&SRS=EPSG%3A900913&BBOX=1836214.5133937,-4061164.1260133,3695163.0409562,-2960470.9189039&WIDTH=760&HEIGHT=450
So if you can construct a valid WMS request you'll get an image. Anything fancier like overlaying or interaction - that's what Leaflet and OL are for.

---





### CCCS Web Map Publishing Application&mdash;Progress-To-Date


CCCS' work to develop an application to publish maps to the web appears to be occurring in two silos:

Kartoza has been leading one effort to develop self-contained Docker applications that present *.qgis files to a web browser via custom port assignments. On December 01, 2014, CCCS requested that Karotza abandon the use of the Docker application. Our reasons for requesting movement away from Docker have to do with being unable to see and evaluate the system architecture within the app as well as concerns for the large size of each Docker app. We requested instead that all continued work occur within the context of our python-based Django web framework, with the mapping application being developed as a Django module.

Paul Whipp has been attempting to figure out the Kartoza software stack and to and re-create it in the context of the Django web framework.  This work is currently occurring under the ['staging'](https://github.com/cccs-web/core/commits/staging) branch of `/cccs-web/soc-maps/`.  From my understanding, Paul's efforts...


I got QGIS server working under Nginx but it only seems to work for a single qgs file. I need help understanding how I can get it to serve multiple qgs projects without needing a separate server running for each one (I looked at Tim's 2012 blog entry but it does not seem to help me because the server wont serve the other files even if I were prepared to clone the client for each project).

QGIS Server

qgis-web-client

django-wms-client 
submitted a pull request to django-wms-client that brings its requirements up to date so that it can be installed more easily.

[[ELABORATE]]


It remains unclear how we should be integrating our teams' work on map application development.  As noted,  CCCS had originally envisioned that the `/cccs-web/soc-maps/` repository would be used for map application development, with work from the 'soc-maps' repository being ported into the `/cccs-web/core/` in much the same way as our other application modules.  I would appreciate if Paul could contribute some clarification for why we chose a different path.

As we are beginning work that involves essentially two endpoints for mapping work, I decided to make a simple graphic showing our understanding of the division between 'public' (CCCS) and private (client) data.

CCCS works with a variety of clients.  We hope to eventually work with Kartoza to develop tools that can facilitate participatory mapping inputs.  We expect that these services can benefit a range of clients.  For example, Abadi is concerned primarily with visualizing socio-economic baseline data.  The World Bank (another client) is concerned about identifying which Indigenous Peoples groups inhabit particular regions in Russia.



---
getting the QGIS server to show in Django website

Aaron I am going to be travelling for the next few weeks. We have written a simple django application that will let you do this. @ismailsunni has joined work on this project and will support you to get it installed and running. What is your preferred approach for this? I think it will be easiest if we publish the app to pypi and then provide you with the instructions needed to deploy it in your running django project. @ismailsunni will you please take responsibility for this?

Just to be clear we built it as a complete standalone project mainly for testing, our intention was that just the wms-client app part should actually be deployed in your infrastructure (and again no need to use docker if you do not wish to).

https://github.com/kartoza/django-wms-client

---

Now that we have the basic mapping services in place, I have co-opted one of our developers, Ismail, (in cc and who hails from Yogyakarta). Last week we built a little django app that allows you to easily publish your QGIS Server (or any wms based) projects - its available at 

​https://github.com/kartoza/django-wms-client

Its usable both as a simple standalone project (mainly for testing purposes) or as a django app that you can embed into any other django project (e.g. your mezzanine CMS).​  I've added an overview of the functionality to the README there:

https://github.com/kartoza/django-wms-client/blob/develop/README.md

Ismail is going to do some work this week to test it with mezzanine integration - we will come back with more details of best practice on how to directly embed maps into your CMS documents.

Admire will be back in action later this week and at the beginning of next month and we will work to get the GeoGIG side of things implemented.

So all the pieces of the puzzle are coming together -  you will soon have a platform that allows you to easily create, upload, publish and embed your maps into your website. After that is in place we can switch our focus to providing some rich interactions for on the fly queries.

---


### CCCS Web Map Publishing Application&mdash;A Discussion of Current Challenges and Possible Future Directions


With regards to the hosting of multiple QGIS project files, I have mentioned before that there is no limitation on how many ​project files you host. Looking over the last messages from CCCS, can I surmise that what you are looking to do is host more than one QGIS project file in the context of the QGIS web client? In that case yes, it is correct the web client is limited to one project per web client instance. This is because the web client is deeply tied into the QGIS project it renders. However in our initial planning the idea was to use a feature of QGIS that allows you to embed layers and groups from other projects to bypass this issue. So in effect we would create numerous small projects, each focused on a particular theme (e.g. infrastructure), and then nest these into projects on an ad hoc basis. With this approach you can 'pick and mix' different thematic elements into a master project and then publish that master project. There is an added benefit in that you have a canonical instance of each layer that propagates  its changes into all projects where it is embedded.

I wanted to add that I had not actually thought to use the QGIS web client in your architecture - our initial discussions were centered around using a 'pure' OpenLayers3 or Leaflet implementation with some added niceties to manage layer ordering. This is the route we have been following with the wms-client django app that Ismail and myself have been building. The idea is that you would publish your projects via QGIS server and then register those projects in the wms client django app, which would then deliver them as a leaflet (or openlayers if you prefer) project. The app already does a decent job of service discovery when you point it to a WMS url, though there are plenty of things that can be done to refine it. There are two ways we can proceed here:

Option 1) If you are happy using QGIS Web Client as the platform for your map delivery, we can update the wms-client app to automatically generate and deploy the WMS client configuration files. This is not my preferred approach - the QGIS Web Client is a 'heavy' app essentially trying to replicate a read only experience of the original desktop QGIS project. Though it does have one nice feature in that it supports pdf 'print' generation on the server side which will be difficult to otherwise replicate.

Option 2) We further extend the wms-client to a) allow the inclusion of multiple WMS services into a single map and b) provide a legend widget where layers can be drag-dropped to reorder them and checkbox hidden / show. This is my preferred way as it is generic (e.g. not tied in to QGIS project files).




======

NOTES ON QGIS SOFTWARE STACK

QGIS is a tool that creates interactive map projects. The maps are presented and analysed within the QGIS tool.


​Among other functionality, correct.​

...

QGIS Server presents a single QGIS project as an image that can be presented on a web page. For CCCS purposes, this is a red herring.


​Correction - QGIS server presents a series of QGIS projects using the standard web services : Web Mapping Service (WMS) and Web Feature Service (WFS). These services can be consumed by various clients including OpenLayers, Leaflet. Within the WFS spec you can ask for available layers, and selectively display all or a subset of layers.​

...


OpenLayers (OL) is a javascript appliction that presents data from map services. It can present complex interactive maps in layers. CCCS web maps will be presented using OL3.


​Correct. Leaflet performs a similar function too.​

...

QGIS and OL are not related but they process similar data. Both deal with aggregations of maps (layers) and their associated styling.


​In terms of our architecture, QGIS Server provides a backend service, OL/Leaflet provides a client side front end to that service. They both 'speak' WMS as their interoperability layer.​


....

There are three layer aspects of interest:

Features: Vector layer features and attributes
These need to be handled using a database so that the features draw on a common CCCS set and projects may extend and modify that set over time. For this we need a single online CCCS POT for features. This POT will be a PostGIS database service.
​Yes. Though in our proposed architecture you would run two databases: one for public data, one for 'private' data.​

...

Styling: Symbology
The coloring, associated graphics and annotation of a layer. If developed in QGIS, this information needs to be represented within the PostGIS database service so that it can be transformed for appropriate presentation using OL.

​The styling can be store in the database by QGIS, but typically also resides in the .qgs project file. When using the WMS service, the styling defined on the server side is rendered into map images on the server and sent pre-styled to the client. When using the WFS service, the client (e.g. OL3) would be completely responsible for styling. Typically any more complex styling activities would be done server side.​


...


Layer Attributes
Layer visibility, extent, precedence (for ordering). If developed in QGIS, this information needs to be represented within the PostGIS database service so that it can be transformed for appropriate presentation using OL. 

​No - these are purely artifacts of the QGIS project file and or the OL/Leaflet client. For example a QGIS  project may define layers A, B, C but the WMS client may request them in order A, C, B and they will be rendered as such.

Its best to think of PostGIS as a 'smart data store' and it is not it's responsibility to do any styling of data. QGIS does have the ability to store styling information in the database, but PostGIS isn't intrinsically aware of this (it considers it to be just a stored xml document).​


...



To effectively present project data as interactive maps in browsers, CCCS needs to operate at least one map service which will supply the data to browsers running javascript that extends OL.


​Correct. In our proposed architecture you would run at least two (one for public, one for private) map services. In the OL/Leaflet client you can combine any number of these services into a single map. I would expect that over time you would actually host a number of QGIS projects, separated thematically or regionally. IMHO it is better to have a number of smaller thematic projects than one massive great big one with everything in it.​ 


...


To prepare the data for presentation, tools such as QGIS will remain very useful. However a pipeline needs to be established to migrate the QGIS features, styling and layer attributes into the form needed to serve via the map service.

​QGIS Server does this for us. It also distributes attribute data via the 'getFeatreInfo' WMS API.​

...


Legacy QGIS projects have created shapefiles. These will need to be individually handled and imported into PostGIS. New QGIS projects should be able to create PostGIS layers via a CCCS PostGIS service. This PostGIS service will be related to the Map Service making the features immediately available over the map service.

​Correct. An update to e.g. an attribute for a kabapaten made on the database would immediately be visible on refresh of the map either in terms of styling (if styling is linked to that attribute) or in terms of the raw attribute data returned to the client.​

...



I am not yet sure how/whether it can also make the styling and layer attributes available. This is a possibility which is likely to involve some PyQGIS plugin work.

​No, QGIS Server returns rendered layers according to the style rules in the QGIS project.​


...

If this sounds good so far, I need to create a working pipeline along with a functional demonstration and supporting documentation. Once that is done, I'll be able to import existing QGIS projects and generate the required OL presentations of the maps.


​So our intention with the django-wms-client app is to provide a simple connection point between a map you have published via QGIS Server (again it may be one of many you publish) and your (or any) django application.​​​ Taking a look at the screenshots in the README.md I created over here might help to clarify this.

https://github.com/kartoza/django-wms-client/blob/develop/README.md​

​Ismail is busy squaring up this django app and will post it in PyPi. From there it will be a simpled matter of adding it to your INSTALLED_APPS, doing a django sync / migration and then ​adding in your maps using the django admin panel.

Once that is in place we would like to come back to you to define further requirements - we can add capabilities like map querying, dynamic overlays, layer switchers, whatever you need basically - ideally we would do this in a generic and re-usable way.

One other thing not touched on above is data versioning. This is where GeoGig comes in (which Admire is now working on as a follow on to his initial work doing data ingestion from shapefiles into PostGIS). So each time your datasets change we should be able to commit that change, much like a geospatial git repository - with feature level diffs.


...



### Team Integration and Workflow

Another challenge that CCCS would like to resolve in the near term is the formalization of an appropriate communication protocol and team data management workflow.

Currently, Kartoza is managing CCCS-related development via a [private repository hosted on GitHub](https://github.com/kartoza/cccs).  CCCS and Kartoza agreed to this approach to allow Kartoza to use maintain regular use of their `waffle.io` '[scrum](http://en.wikipedia.org/wiki/Scrum_%28software_development%29)' workflow.  CCCS and Kartoza also agreed that CCCS would raise issues related to map application development on [/cccs-web/soc-maps/](https://github.com/cccs-web/soc-maps), and that particular stylization and customization requests for our client projects would be managed via their respective, private directories hosted on GitLabs.

---


For tasking you can file your tickets directly on the soc-maps project and view them here on waffle:

https://waffle.io/cccs-web/soc-maps

I suggest to add as many requirements as you can currently think of into the issue tracker to start with and then we will use normal SCRUM workflows to group the work into sprints and work through the issues assigned to that sprint. 

---

As discussed, we'd like all coding and development work related to extending and improving the application to occur on the CCCS-web GitHub master (https://github.com/cccs-web/soc-maps), and we will cascade this work down to our client project sites, including CCCS-Abadi (http://gitlab.crossculturalconsult.com/abadi/esms-maps).

Since we will need to discuss Abadi-specific issues from time to time, please instruct me about where these discussions should occur.  Tim noted that waffle.io doesn't connect to GitLabs, so perhaps the solution is to invite CCCS to join your private branch of the Abadi folk?

Otherwise, we will raise issues to the CCCS-web/soc-maps/ GitHub repository (https://github.com/cccs-web/soc-maps), as previously agreed.


...

Going forward, however, I was considering just developing the mapping application on GitHub.  My idea was to keep all development of the application public.  To work on the Abadi Project, we would just pull and merge changes from the CCCS website (and public map application) to the private Abadi site, where we would do the work of styling / visualizing their proprietary data.  In this way, CCCS could host publicly some of the work (like visualizing population data and public socio-economic indicators) while keeping private data private (like the locations site facilities).

This potentially means a bit of extra headache to pull into (and out of) the Abadi repository, but it would allow us to maintain a robust record of the application development process tied to the CCCS GitHub account.

---


Unfortunately, this approach has not lent itself to effective communication. The issue we assign on `/cccs-web/soc-maps` sometimes go unanswered for a long period of time. CCCS is not always aware of the questions being raised on [/kartoza/cccs/](https://github.com/kartoza/cccs/), and activity there appears to have stalled out as of early November. Our email correspondences appear to sometimes get 'lost in the mix', which appears to have resulted in work being carried out on issues that we asked be put on hold in favor of more pressing concerns.

Going forward, CCCS hopes to channel all our development discussions through `/cccs-web/soc-maps` for issues related to application development, and to our respective client project repositories (e.g. [/abadi/esms-maps/](gitlab.crossculturalconsult.com/abadi/esms/)) for client- and project- specific requests. 


===


In a previous email, Gavin raised the following:

> How would you like to handle data editing, adding new data (like demographics) etc.? I see us establishing the infrastructure and SOPs (standard operating procedures) and facilitating your being able to do it yourselves. Such a workflow might be:

> You obtain new data -> use tools incl QGIS and PostGIS to work the data into your local PostGIS database (your 'develop' branch) -> import changes into geogig once you're happy (= git add) -> commit -> push -> merge with 'master' -> export from geogig to PostGIS on the server such that the server database version that is supporting the web maps is always canonical.

> And I propose that we have a public geogig repo that maps to the PostGIS public schema and a separate, private one for the abadi schema. 

This sound very good to us, thank you. Let's please name both repos according to project, hence something like 'CCCS/soc-maps' (public) and 'Abadi/esms-maps' (private).





=======
This wiki is a place for discussing various aspects of the /soc-maps/ application module.

The page ['concept and context'](concept-and-context) elaborates the overall idea behind this application and provides a contextual summary of our current development status.

Other pages can be viewed from [this wiki's root directory](https://github.com/cccs-web/soc-maps/wiki). Specific notes on software installation are provided per application, currently for [GeoGig](GeoGig-installation) and [QGIS Server](QGIS-Server-installation); please also check out our [core web application infrastructure](https://github.com/cccs-web/) as you evaluate the module.
>>>>>>> aa7aa580df536b101484b04ef60d2f2e65f0051b

