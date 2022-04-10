## Description
Visualize frequency pie charts on a map using repelled coordinates.
  
## Arguments
```
df            Input data.frame with one row per individual, containing variables specified
              with <var.pies>, <var.pop>, <var.lon>, and <var.lat>.
var.pies      Column name in <df> with group identifier (e.g. haplogroup).
var.pop       Column name in <df> with coordinate / population identifier. DEFAULT: "pop"
var.lon       Column name in <df> with longitude. DEFAULT: "x"
var.lat       Column name in <df> with latitude. DEFAULT: "y"
map           Object of class c("sf", "data.frame") used as map background. DEFAULT: empty map.
xlim          X axis limits. By default, range(x) + c(-1,1) * 0.1*range(x).
ylim          Y axis limits. By default, range(y) + c(-1,1) * 0.1*range(y).
repel.pie     Repulsion factor for pies, passed to fontsize argument of repel::repel_text()
col.pies      Vector of pie segment colors. Must be of the same length as the number of groups.
alpha.pie     Transparency for pie colors. 0 = transparent ; 1 = opaque.
size.pie      Size for pies.
size.segment  Linewidth of segments connecting lon/lat and repelled pie centers.
col.segment   Color of segments connecting lon/lat and repelled pie centers.
size.label    Size of pie labels.
nudge.label.x Amount of pie label nudging in x direction.
nudge.label.y Amount of pie label nudging in y direction.
plot          Whether to print the pie chart.
legend.label  Group factor legend title.
legend.pos    Legend position.
```

## Details

## Value
A `list` with the following elements:

```
- dpie data.frame with and input data aggregated by group, computed pie chart proportions,
       repelled coordinates, and overlap statistics.
- df   input data.
- p    ggplot object.
```

## References
- https://github.com/slowkow/ggrepel/issues/24
- https://github.com/hms-dbmi/repel
