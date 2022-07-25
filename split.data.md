## Description
Divide a `data.frame` into a training set (for model fitting / training), a test set (for model evaluation), and a new set (with additional samples which are not used for model fitting but may be used to evaluate the model on completely new data).

This function allows to specify stratification variables, such that specific rows in the input `data.frame` are not split into different sets (useful e.g. for individual identifier variables), or conversely, that different rows tend to be split into different sets.

The function further allows to specify the percentage of rows that should be allocated to the training vs. the test set, the minimum number of samples per retained grouping factor level, and also allows to specify grouping factor levels that should be entirely removed from consideration.


## Usage
```
split.data(X, fac, group = NULL, by = NULL, SplitRatio = 2/3, 
           nmin = 1, drop = NULL, verbose = TRUE) {
```

## Arguments
```
# Required
X           data.frame      complete dataset to be split by rows
fac         factor          grouping factor of X (can also be a character vector, or a column name of X)

# Optional
group       character       (optional) column name of X denoting a grouping variable. Rows of the same grouping variable cannot be split into different sets. Often, this variable contains an identifyer for individuals, in cases where there are multiple samples per individual. If NULL, rows will be split randomly into a training and test set.
by          character       (optional) column name of X denoting stratification variable. Rows of the same stratification variable tend to be split into different sets.
SplitRatio  numeric         desired ratio of samples in training set
nmin        numeric         minimum number of rows per grouping factor level (if group=NULL) or per group (if group!=NULL) in order to keep that grouping factor level in training and test sets
drop        character       character string denoting unwanted classes (levels of <fac>), which will not appear in the training or test sets but which will be retained in the new set (see value)
verbose     logical         if TRUE, will print summary messages
```


## Details


## Value
A list with the following components:
```
- Xtrain  # training set (for model fitting / training)
- Xtest   # test set (for model validation / evaluation)
- Xnew    # new set (additional samples with dropped classes, including classes that do not meet <nmin> and therefore do not appear in the training or test sets)
  
- Ytrain  # training grouping factor
- Ytest   # test set grouping factor
- Ynew    # new set grouping factor

- args    # list of split.data() arguments used

- summary # data.frame giving a summary of proportions that have eventually been assigned to the training and test sets, for each grouping factor level
```

## Examples
```
data(iris)
source("https://raw.githubusercontent.com/scrameri/PopGen/main/src/split.data.R")
dtraintest <- split.data(X = iris, fac =  "Species", SplitRatio = 0.65)
```  


 
