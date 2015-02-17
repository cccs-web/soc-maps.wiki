

## Notes on CCCS' Public GeoSpatial Data Repository


`/home/sync/cccs-maps/public` [15.0 GB]
connected with key: A3Z2MYPIVV6D6WIXLRR7H5R7QAQLMY545

`/home/sync/cccs-maps/private`  [1.5 GB]
connected with key: A2K6DCLRIJHJF2UALJJLBGXBEDNPICWTP

establish clear 'public' and 'private' bins, so that later we can separate out these repositories entirely.

I started by creating a `cccs-maps` folder in the sync directory.  Within that folder, I changed the paths a bit for clarity. We therefore now have the following:

For CCCS public websites:

`/home/sync/cccs-maps/public/`

For CCCS private websites:

`/home/sync/cccs-maps/private/`


Within the 'private' folder, we have our client projects:

`/home/sync/cccs-maps/private/abadi/`
`/home/sync/cccs-maps/private/wbn`
`/home/sync/cccs-maps/private/worldbank_russia`

I therefore moved all the shapefiles from `map-app` (which can be deleted) to reside either in `/home/sync/cccs-maps/public/` (if public) and `/home/sync/cccs-maps/private/abadi/` (if private).

I am also adding in some of the 'missing' files that Admire has been looking for.  This includes the 'raster' files from the abadi dataset: `/home/sync/cccs-maps/private/abadi/mtb_raster`, as well as loading in some US government data to CCCS public: `/home/sync/cccs-maps/public/usgs_earthexplorer` 

