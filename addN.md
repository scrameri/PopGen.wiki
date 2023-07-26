## Description
Create a vector that is equivalent to an imput vector but with added total count per unique value.

## Usage
```
addN(x,  N.char = "n=", brackets.char = "()", sep = " ")
```

## Arguments
```
# Required
x             imput vector (various classes)

# Optional
N.char        character used to name the count. [DEFAULT: "n="]
brackets.char character used as brackets around the count. [DEFAULT: "()"]
sep.          character used as spacing before the count. [DEFAULT: " "]
```

## Details
`brackets.count = ""` will give no brackets, `brackets.count = "[)" will give unequal brackets.`

## Value
A vector of class `character`

## Examples
```
data(iris)
source("https://raw.githubusercontent.com/scrameri/PopGen/main/src/addN.R")
addN(iris$Species)
```  


 
