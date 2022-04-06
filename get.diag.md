## Description
Identify variables with diagnostic value, as indicated by the *True Positive Rate* and *False Positive Rate*, to distinguish between levels of a grouping factor `fac`.

## Usage
```
get.diag(df, fac, level = nlevels(fac)-1, verbose = TRUE, quantitative = FALSE,
         min.tpr = 0.8, thresh = NULL, max.thresholds = 1000)
```

## Arguments
```
# Required
df             a data.frame. Qualitative variables should be coded as bindary dummy variables, not factors.
fac            grouping factor (same length as nrow(df))

# Optional 
level          grouping level. 1 only searches diagnostic features in a single group, nlevels(fac)-1
               [default] considers all possible combinations of grouping factor levels.
verbose        whether to be verbose during compuations [default: TRUE].
quantitative   if TRUE, all variable are assumed to be quantitative (rather than a mix of 
               quantitative and binary dummy variables).
min.tpr        minimum true positive rate.
thresh         set a variable threshold (useful for genetic allele tables: thresh = 2 for fixed homozygote)
max.thresholds if there are more than <max.thresholds> unique values in a quantitative variable,
               <max.thresholds> thresholds are computed and used.
``` 

## Value
a `data.frame` with the following components:

```

FACTOR    grouping factor (e.g. species)
NLEVELS   number of grouping factor levels (e.g. number of species)
LEVEL     grouping level (equal to the length of GROUP)
GROUP     group (e.g. single species, or group of species) for which a VARIABLE is diagnostic
VARIABLE  diagnostic character (state)
THR       threshold (1 for qualitative character states, any number for quantitative characters)
STATE     whether the GROUP has frequently a high (≥) or low (<) value for a VARIABLE
FREQ      frequency of character state VARIABLE in GROUP
MISS      percentage of missing data in VARIABLE
TPR       true positive rate (proportion of individuals of a given group
          showing a given character state)
FPR       false positive rate (proportion of individuals excluding a given group
          showing that character state)
```
