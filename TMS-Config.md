## Configure Google Maps TMS layer:

### Google Maps Streets
1. Create a new catalog:
 * Name: tms-services
 * Type: Local Folder
 * Path: /data/sites/gisclient-3/config/gdal_tms/
2. Create a new layergroup:
 * Name: gmap-street
 * Service type: Google
 * Layers: roadmap
3. Create a new layer:
 * Name: gmap-street-wms
 * Type: raster
 * Catalog: tms-services
 * Table: gmap-street-wms.xml
 * SRID: 3857

### Google Maps Satellite
1. Create a new catalog:
 * Name: tms-services
 * Type: Local Folder
 * Path: /data/sites/gisclient-3/config/gdal_tms/
2. Create a new layergroup:
 * Name: gmap-satellite
 * Service type: Google
 * Layers: satellite
3. Create a new layer:
 * Name: gmap-sat-wms
 * Type: raster
 * Catalog: tms-services
 * Table: gmap-sat-wms.xml
 * SRID: 3857

### Google Maps Terrain
1. Create a new catalog:
 * Name: tms-services
 * Type: Local Folder
 * Path: /data/sites/gisclient-3/config/gdal_tms/
2. Create a new layergroup:
 * Name: gmap-terrain
 * Service type: Google
 * Layers: terrain
3. Create a new layer:
 * Name: gmap-terrain-wms
 * Type: raster
 * Catalog: tms-services
 * Table: gmap-terrain-wms.xml
 * SRID: 3857

## Configure OpenStreetMap TMS layer:

1. Create a new catalog:
 * Name: tms-services
 * Type: Local Folder
 * Path: /data/sites/gisclient-3/config/gdal_tms/
2. Create a new layergroup:
 * Name: osm
 * Service type: Google
 * Layers: osm
3. Create a new layer:
 * Name: osm-wms
 * Type: raster
 * Catalog: tms-services
 * Table: osm-wms.xml
 * SRID: 3857