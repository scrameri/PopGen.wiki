## Arguments
```
df              input data.frame, with variables to plot on (x,y) axes, as well as variables to map as spider, colors and labels
x               df column name of variable on x axis [DEFAULT: 1st variable in df]
y               df column name of variable on y axis [DEFAULT: 2nd variable in df]
flipx           if TRUE, will invert the x axis (useful for ordination axes from PCA etc.) [DEFAULT: FALSE]
flipy           if TRUE, will invert the y axis (useful for ordination axes from PCA etc.) [DEFAULT: FALSE]
xlab            x axis label [DEFAULT: variable name]
ylab            y axis label [DEFAULT: variable name]
spiderlab       spider factor label [DEFAULT: variable name]
collab          color factor label [DEFAULT: variable name]
spiderfac       df column name of variable used to add spider graphs [DEFAULT: NULL]
spider          if TRUE, will add spider graph [DEFAULT: TRUE if spiderfac not NULL]
spider.size     width of spider lines [DEFAULT: 1]
spider.alpha    transparency of spider lines [DEFAULT: 0.8]
colfac          df column name of variable used to map colors to [DEFAULT: same as spider variable]
points          if TRUE, will draw sample points [DEFAULT: TRUE]
point.size      size of sample points [DEFAULT: 3]
point.alpha     transparency of sample points [DEFAULT: 1]
palette.spider  color palette for spider [DEFAULT: adegenet::funky]
palette.col     color palette for samples points [DEFAULT: same as spider color palette]
labelfac        df column name of sample labels variable [DEFAULT: rownames(df)]
labels          if TRUE, will draw repulsive point labels (needs ggrepel package) [DEFAULT: FALSE]
label.size      size of sample labels [DEFAULT: 2.5]
max.overlaps    passed to ggrepel::geom_text_repel: Exclude text labels that overlap too many things [DEFAULT: 10000]
plot            if TRUE, will print the ggplot [DEFAULT: TRUE]
```
  
## Details
```
The arguments x, y, spiderfac, colfac and/or labelfac can also be given as vectors rather than
variable names. This is especially useful if a variable to be mapped onto the plot is not
contained in the data.frame df. However, in such cases, the arguments xlab, ylab, spiderlab,
and/or collab must be given.
  
The color palettes can be specified as functions or vectors of valid colors.
```

