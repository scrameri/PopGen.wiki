## Description
Create an interactive *leaflet* map straight from a *SpatialPointsDataFrame* object (sp package), and specify directly which variables should be used for layering and color-coding the resulting map.


## Usage
```
get.leaflet(sp, map.layers = NULL, idfac = NULL, colorfac = NULL, color.palette = NULL,
            layerfac = NULL, popup = NULL, link = NULL, linkbase = "https://tropicos.org/Specimen/",
            radius = 4, weight = 4, opacity = 1, fillOpacity = 0.6, jitter.amount = 0,
            providers = c("OpenStreetMap.Mapnik","Esri.WorldImagery","Esri.WorldTopoMap","Esri.WorldGrayCanvas"),
            draw.polygons = FALSE, exclude.area = TRUE, country_map = NULL,
            export_shp = TRUE, write_shp = FALSE,
            alpha = 1, buff.alpha = 0.1, method.range = "alpha.hull",
            buff_width = 0.1, method.less.than3 = "arbitrary",
            write_results = FALSE, file.name = "EOO.results",
            show.progress = FALSE, print = TRUE)
```

## Arguments
```
# Required
sp          spatialPointsDataFrame

# Optional
map.layers    list of data map layers. Each list element is a character vector of the form 
              c(<name of SpatialPolygonsDataFrame object>,
                <name of SpatialPolygonsDataFrame@data variable>,
                <name of the color palette function>).
              The respective R objects need to be available and will be accessed using get(<name of object>).
idfac         character denoting point label variable in sp@data. If NULL, will be set to ID=rownames(sp@data).
colorfac      character denoting point color variable in sp@data. If NULL, will be set to CLASS="Unknown".
color.palette character vector with colours used to distinguish <colorfac>.
layerfac      character denoting overlayGroups factor variable in sp@data. If NULL, will be set to LAYER=CLASS.
popup         character vector denoting point variables in sp@data used for popups. If NULL, will be set to c(idfac,colorfac,layerfac). The idfac is omitted if draw.polygons=TRUE.
link          character denoting variable in sp@data with database specimen identifyer.
linkbase      character containing the complete URL to an online database specimen entry, except for the last bit contained in <link>.
radius        numeric giving the size of points drawn.
weight        numeric giving the width of lines around points or polygons drawn.
opacity       numeric [0,1] giving the opacity of points/polygon lines drawn.
fillOpacity   numeric [0,1] giving the opacity of points/polygon areas drawn.
jitter.amount numeric >= 0 giving the amount of jitter added to precise geolocations, to prevent overlaps. Useful if several points have identical coordinates.
providers     character vector indicating background maps to integrate. See ?addProviderTiles for links to lists of available maps.
draw.polygons boolean. If TRUE, will draw polygons around <colorfac> levels rather than individual points.
exclude.area  boolean. If TRUE, will use country_map and prevent polygons from extending country or coastline borders.
country_map   SpatialPolygonsDataFrame containing the physical borders for drawn polygons. 
export_shp    See ?ConR::EOO.computing for the following arguments passed on to that function.
write_shp
alpha
buff.alpha
method.range
buff_width
method.less.than3
write_results
file.name
show.progress
print         boolean. If TRUE, will print the map, otherwise invisibly return it.
```


## Details
Use `get.leaflet()` in combination with `get.sp()` to quickly create a SpatialPointsDataFrame object from an input `data.frame` (see example).

## Value
An annotated interactive leaflet map. Can be saved as standalone .html using e.g. htmlwidgets::saveWidget().

## Examples
```
library(spData)
source("https://raw.githubusercontent.com/scrameri/PopGen/main/src/get.leaflet.R")
sp <- get.sp(spData::wheat, geovars = c("lon","lat"))
get.leaflet(sp, colorfac = "yield", color.palette = heat.colors(100, rev = TRUE))

```

