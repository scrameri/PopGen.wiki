## Description
Select a subset of samples from a spatial data.frame and ecological resitance map (**TransitionLayer**), such that **populations**
in the data set are **equally represented** and making sure that the selected samples have a **minimum distance** to the next selected sample. Sampling can further be stratified using a **quality** criterion and threshold.
 

## Usage
```
thin.sampling(t.layer, df, lon, lat, fac, id = rownames(df),
              actel = FALSE, dist_thresh = 1E04,
              max = 5, criterion = NULL, criterion_thresh = NULL,
              minimize = FALSE, verbose = TRUE)
```

## Arguments
```
# Required
t.layer          TransitionLayer as computed by actel::transitionLayer(). This defines the resistance map to calculate
                 ccologically meaningful distances.
df               data.frame with lon, lat, fac columns
lon              Name of column in df with longitude (lon) data
lat              Name of column in df with latitude (lat) data
fac              Name of column in df with grouping factor (will be converted to factor)

# Optional
id               Name of column in df with sample identifyer [DEFAULT: rownames]
actel            Passed to actel::distancesMatrix() [DEFAULT: FALSE]
dist_tresh       Distance threshold in meters. Only a single sample out of a group of samples with 
                 distance < dist_thresh is selected [DEFAULT: 10000], except if < max samples exist.
max              Maximum number of samples selected per group [DEFAULT: 5]
criterion        Name of column in df with criterion to choose from multiple individuals [DEFAULT: NULL = no criterion]
criterion_thresh Numeric threshold. Samples not meeting this threshold will not be selected, except if < max samples exist.
minimize         If TRUE, will select samples with a small value of criterion. If FALSE [DEFAULT],
                 will select samples with a large value of criterion.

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