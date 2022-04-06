## Description
Impute missing data using the class mean, global mean, or zero.

## Usage
```
impute(df, fun = c("mean","class.mean","zero"), classes = NULL, summary = TRUE) 
```

## Arguments
```
# Required
- df             data.frame with missing data

# Optional [DEFAULT]
- fun ["mean"]   function used to impute missing values. One of "mean", "class.mean", or "zero".
- classes        character or factor vector, used for fun "class.mean"
- summary        logical. If TRUE, will compute total missingness, and missingness per variable,
                 and individual.
```


## Details
The `fun = "class.mean"` method uses the class mean instead of the global mean for imputation. Therefore, missing values of samples from different classes will get a different imputation value.

If there are no non-missing samples for certain classes, the global mean is used instead.


## Value
A `list` with the following components:
```
- imputed      data.frame with no missing data
- imputation   vector (if fun %in% c("mean","zero")) or data.frame (if fun = "class.mean") documenting the imputed values.  
```

If `summary = TRUE`, also with these components:
```
- total            overall missingness.
- per.variable     missingness per variable.
- per.individual   missingness per individual.
```

## Examples
```
dmis <- data.frame(
    group = c(1:2, 1, 2),
    item_id = c(1:2, 2, 3),
    item_name = c("a", "a", "b", "b"),
    value1 = c(1, NA, 3, 4),
    value2 = 4:7
)

impute(dmis)

impute(dmis, fun = "class.mean", classes = dmis$item_name, summary = T)
```

