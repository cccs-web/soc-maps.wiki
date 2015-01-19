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

