## Description
Select a subset of samples from a spatial data.frame, such that **populations** in the data set are **equally represented** and making sure that the selected samples have a **minimum distance** to the next selected sample, either based on ellipsoid distances between samples or an ecological resitance map (**TransitionLayer**). Sampling can further be controlled using a **quality** criterion and threshold.
 

## Usage
```
thin.sampling(df, lon, lat, fac, t.layer, id = rownames(df),
              actel = FALSE, dist_thresh = 1E04, proj4string = CRS("+init=epsg:4326"),
              max = 5, criterion = NULL, criterion_thresh = NULL,
              minimize = FALSE, verbose = TRUE)
```

## Arguments
```
# Required
df            data.frame with lon, lat, fac columns.
lon/lat       name of column in df with longitude (lon) / latitude (lat).
fac           name of column in df with grouping factor (will be converted to factor).

# Optional
t.layer       TransitionLayer as outputted from actel::transitionLayer. If NULL, the euclidean distances between individuals is taken.
id            name of column in df with sample identifyer [DEFAULT: rownames(df)].
actel         passed to actel::distancesMatrix.
dist_tresh    distance threshold in meters. Only a single sample out of a group of samples with distance < dist_thresh is selected [DEFAULT: 10000].
proj4string   projection string of class CRS-class [DEFAULT: long/lat WGS84 = EPSG 4326].
max           maximum number of samples selected per group.
criterion     name of column in df with criterion to choose from multiple individuals [DEFAULT: NULL = no criterion, in which case the maximum distance is used].
criterion_thresh numeric threshold. Samples will be selected by taking this criterion into account.
minimize      if TRUE, will prioritize/select samples with a small value of criterion. If FALSE [DEFAULT], will prioritize/select samples with a large value of criterion.
verbose       if TRUE, will print progress to screen.
```


## Details
If < `max` samples are available in a group, all samples are selected regardless of `dist_tresh` and `criterion_thresh`.

## Value
A list with the following components:
```
- selected        List with one element per group, with samples passing criterion_thresh and dist_thresh, except if < max samples exist.
- strict          List with one element per group, with samples passing criterion_thresh and dist_thresh (may be less than max per group)
- pass_criterion  List with one element per group, with samples passing criterion_thresh.
- distant         List with one element per group, with samples passing dist_thresh.
```

## Examples
```
library(raster)
library(actel)

# create transition map (r.border is a raster)
t.layer <- transitionLayer(r.border, directions = 16)

# thin sampling such that max 5 per Species are selected, with distance > 1E04 and missingness < 20
res <- thin.sampling(t.layer = t.layer, df = df, max = 5, fac = "Species",
                     lon = "LongitudeDecimal", lat = "LatitudeDecimal",
                     dist_thresh = 1E04, criterion = "missingness", minimize = TRUE, 
                     criterion_thresh = 20)

```