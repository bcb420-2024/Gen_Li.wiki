<img width="355" alt="Screenshot 2024-01-22 at 2 10 16 PM" src="https://github.com/bcb420-2024/Gen_Li/assets/90350002/115f3e22-98f1-4af0-a630-5c5821830ee4">
<img width="675" alt="Screenshot 2024-01-22 at 2 12 58 PM" src="https://github.com/bcb420-2024/Gen_Li/assets/90350002/1bdc2941-978e-461c-a36d-d6cb7322fed3">
<img width="385" alt="Screenshot 2024-01-22 at 2 19 09 PM" src="https://github.com/bcb420-2024/Gen_Li/assets/90350002/a09f799c-8f82-45fe-84d1-8f97da54e28e">
<img width="420" alt="Screenshot 2024-01-22 at 2 25 09 PM" src="https://github.com/bcb420-2024/Gen_Li/assets/90350002/8d40b3ba-fdd8-42e9-ad65-cfb5ff9fdef9">
<img width="588" alt="Screenshot 2024-01-22 at 2 31 55 PM" src="https://github.com/bcb420-2024/Gen_Li/assets/90350002/1eca930e-570f-4aa8-9f46-8cef25766ae4">
<img width="702" alt="Screenshot 2024-01-22 at 2 41 57 PM" src="https://github.com/bcb420-2024/Gen_Li/assets/90350002/82f7fc35-d7a7-4c0f-ac36-c0ec0e68e912">
<img width="686" alt="Screenshot 2024-01-22 at 11 21 45 AM" src="https://github.com/bcb420-2024/Gen_Li/assets/90350002/f1cfa86d-0d3b-4cff-b086-ad19226c4494">
<img width="661" alt="Screenshot 2024-01-22 at 11 44 04 AM" src="https://github.com/bcb420-2024/Gen_Li/assets/90350002/8dea6b27-55b8-4425-88cc-b1e0d028af91">
<img width="482" alt="Screenshot 2024-01-22 at 11 59 31 AM" src="https://github.com/bcb420-2024/Gen_Li/assets/90350002/884073ac-b324-4880-b68c-19a90258d894">
<img width="342" alt="Screenshot 2024-01-22 at 12 02 38 PM" src="https://github.com/bcb420-2024/Gen_Li/assets/90350002/604c81aa-c781-4e48-939e-f9b7a13ed045">
<img width="706" alt="Screenshot 2024-01-22 at 12 03 38 PM" src="https://github.com/bcb420-2024/Gen_Li/assets/90350002/bbd59811-77cf-4c26-a71b-ee826421df55">
<img width="716" alt="Screenshot 2024-01-22 at 12 08 59 PM" src="https://github.com/bcb420-2024/Gen_Li/assets/90350002/93a35701-6589-44e7-829f-a75100ac3b13">
<img width="781" alt="Screenshot 2024-01-22 at 12 10 51 PM" src="https://github.com/bcb420-2024/Gen_Li/assets/90350002/0be2245c-fa85-484e-bfb2-ab35d282fc17">
<img width="418" alt="Screenshot 2024-02-13 at 7 04 37 PM" src="https://github.com/bcb420-2024/Gen_Li/assets/90350002/4db59993-8527-4133-b5fc-890da6a3dc11">
<img width="457" alt="Screenshot 2024-02-13 at 7 05 29 PM" src="https://github.com/bcb420-2024/Gen_Li/assets/90350002/8067e809-5378-4e80-bcda-b20562a923a2">







When create dataframe, remember to set stringsAsFactors = FALSE
[[Screenshot 2024-01-22 at 11 21 45 AM]]



**Write an R expression that returns all gene names from myIDs that begin with a number.**
myIDs\$name\[grep(myIDs\$name, pattern = \"^\[0-9\]")]

\^\[0-9] is not the same thing as \[\^\0-9].  Inside the square brackets it means "Not".  Outside the square brackets it means "starts with".

\[^0-9] this regular expression will match every name as it doesn't specify position.  It just needs to have at least one character that is not a number

**Write an R expression that returns all gene names from  myIDs** **for which both UniProt ID and RefSeq ID are available.**
myIDs\$name \[which(!is.na(myIDs\$uID) & !is.na(myIDs$refID))]

single & performs bitewise comparison, it returns the vector \[T, T, T, F...], && performs the whole object comparison, like compare !is.na(myIDs\$uID) and !is.na(myIDs$refID), the boolean value of their as a whole, which is a logic operator

The single ampersand operator (&) evaluates both sides of the operator before arriving at its answer.

The double ampersand operator (&& – also known as the conditional-AND operator) evaluates the RightHandSide only if the LHS  is true. It short-circuits the evaluation so it doesn’t have to evaluate the RHS if it doesn’t have to.
![[Screenshot 2024-01-22 at 11.44.04 AM.png]]

**Write an R expression that returns all gene names which have expression greater than 20 in at least one condition**
myIDs\$name\[which(myIDs\$ctrl >20 | myIDs$stim > 20)]

The single operators are "vectorized" (ie. for a given row they check two individual values at a time) whereas the doubled operators short-circuit and only check the first values.

**Write an R expression that adds a column of expression changes as fold changes (i.e. log-ratio) values to the myIDs data frame.**
![[Screenshot 2024-01-22 at 11.59.31 AM.png]]

**You type** install.packages("stringr") **into the RStudio console, since you want to use the** str_pad()**function. But when you then type** str_pad("DIVMTQSPSS", 15)**, you get the error:** Error in str_pad("DIVMTQSPSS", 15) : could not find function "str_pad"**. What happened, how do you fix this?**
![[Screenshot 2024-01-22 at 12.02.38 PM.png]]


Given:
**seq <- "mssyfvnsfcgrypngpdyqlhnygdhssvseqfrdsasmhsgrygygyngmdlsvgrsg"**
What is one way this string representation of a sequence can be split into a vector of single characters?
![[Screenshot 2024-01-22 at 12.03.38 PM.png]]
strsplit() by default returns a list
unlist() converts list to vector


![[Screenshot 2024-01-22 at 12.08.59 PM.png]]

**Write a command to return all names of proteins shorter than 2,000 residues.**


**Write a command that retrieves all distinct species in tf.**
![[Screenshot 2024-01-22 at 12.10.51 PM.png]]


**Write a command to return all names of proteins shorter than 2,000 residues.**
![[Screenshot 2024-01-22 at 2.10.16 PM.png]]



**Write a command to return the number of proteins longer than "Hoxa5".**
![[Screenshot 2024-01-22 at 2.12.58 PM.png]]


**Given:
 x <- 6:1
For each of the below check true** for the R commands that give the result 3.5.

x is a vector that c(6,5,4,3,2,1)
![[Screenshot 2024-01-22 at 2.19.09 PM.png]]
all have the results 3.5
x\[] means all elements in the vector
x\[c(-1, -6)] remove element at 1 and 6
x\[c(2,2,5,5)] return the elements at 2 and 5 twice

![[Screenshot 2024-01-22 at 2.25.09 PM.png]]



**Describe an abstraction to represent protein – protein interactions**
A graph/network with protein as the nodes, interactions as edges between them.


**Given the R code:  
x <- matrix(c(0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89), byrow=FALSE, ncol = 3, nrow = 4)  
... what is the ouput of:**

![[Screenshot 2024-01-22 at 2.31.55 PM.png]]

**x\[ , 2]** --> 3 5 8 13
**x\[nrow(x), ncol(x)]** --> 89
**x\[as.integer(TRUE), TRUE]** --> x\[1, TRUE] --> 0 3 21 (TRUE here means the entire row)


![[Screenshot 2024-01-22 at 2.41.57 PM.png]]

No, since its default value is FALSE, it is better to write the name of the parameter. even though it is the default parameter it is always better form to specify the variables, especially variables that will change the value so drastically.


**We often encounter the idiom x <- unlist(strsplit(mySeq, "")). Why does strsplit() need unlist? Couldn’t it just return a vector?**

it could just return a vector but the idea behind the string split is that it's it's multi functional. So  it returns the list because it wants to be able to work with multiple data types and not just vectors. And it makes it more powerful.


```R
numbers <- c(16, 20, 3, 5, 9, 100, 200, 300)
head(numbers) #show six elements
tail(numbers)
head(numbers, 3)
tail(numbers, 4)

number <- sample(1:20, 6)
```


if you specify e.g. the number 2 in your code, it is stored as a floating point number. But if the numbers are generated e.g. from a range operator as in 1:2 they are integers
```
a <- 7
b <- 6:7
str(a)             # num 7
```

```
##  num 7
```

```
str(b)             # int [1:2] 6 7
```

```
##  int [1:2] 6 7
```

```
a == b[2]          # TRUE
```

```
## [1] TRUE
```

```
identical(b[2], a) # FALSE ! Not identical! Why?
```

```
## [1] FALSE
```

```
                   # (see the str() results above.)
```

```
# If you need to be sure that a number is an
# integer, write it with an "L" after the number:
c <- 7L
str(c)             # int 7
```

```
##  int 7
```

```
identical(b[2], c) # TRUE
```

```
## [1] TRUE
```


Create a vector and list its contents and length:

```
f <- c(1, 1, 3, 5, 8, 13, 21)
f
```

```
## [1]  1  1  3  5  8 13 21
```

```
length(f)
```

```
## [1] 7
```

all elements of a vector must be of the same type. If they are not, they are silently(!) coerced to the most general type (which is often character).
```R
# trying to get a vector with mixed types ...
(mixed_type <- c(1, 2.0, "3", TRUE))  
```

```
## [1] "1"    "2"    "3"    "TRUE"
```

```R
class(mixed_type)
```

```
## [1] "character"
```



```R
myVec <- c(1, 1, 3, 5, 8, 13, 21, 34, 55, 89)
myVec[1:4] # 1 1 3 5
myVec[4:1] # 5 3 1 1
```

The seq() function is a flexible, generic way to generate sequences:
```R
seq(from=2, to=6, by=2) # 2 4 6

myVec[seq(2, 6, 2)] # 1 5 13

```

since a scalar is a vector of length 1
```R
5[1] # 5
```

Negative indices omit elements:
- using an index vector with negative indices
```R
# If elements of index vectors are negative integers,
# the corresponding elements are excluded.
a <- -(1:4) # Note that this is NOT the same as -1:4, is -1 -2 -3 -4
myVec[a] # Here, the first four elements are omitted from myVec[]
# 8 13 21 34 55 89
myVec[-((length(myVec)-3):length(myVec))] # Here, the last four elements are omitted
```


```R
(1:20)[c(TRUE, FALSE)]  # odd numbers, but how and why?
##  [1]  1  3  5  7  9 11 13 15 17 19
```


If the vector has named elements, vectors of names can be used exactly like index vectors:
```
summary(myVec)
```
```
##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
##    1.00    3.50   10.50   23.00   30.75   89.00
```

```
summary(myVec)[3]
```

```
## Median 
##   10.5
```

```
summary(myVec)["Median"]
```

```
## Median 
##   10.5
```

Extending vectors:
```
x <- 1:3
x[4] <- 4 # or x <- c(x, 4)
```
You can add to any index you would like. R will fill the intermediary spots with NA

```
x[7] <- 7; x
```

```
## [1]  1  2  3  4 NA NA  7
```

R can do vector calculation directly：
```R
myVec <- c(1,2,3,4)
myVec + 1 # 2,3,4,5
log(myVec)
myVec * 2
# for two vectors with same length, can multiply or divide them directly
```

create matrix：
```R
a <- 1:12
dim(a) <- c(2,6)
a
```
```
##      [,1] [,2] [,3] [,4] [,5] [,6]
## [1,]    1    3    5    7    9   11
## [2,]    2    4    6    8   10   12
```

```
dim(a) <- c(4,3)
a
```

```
##      [,1] [,2] [,3]
## [1,]    1    5    9
## [2,]    2    6   10
## [3,]    3    7   11
## [4,]    4    8   12
```

As an alternative to dim(), matrices can be defined using the matrix() or “glued” together from vectors by rows or columns, using the rbind() or cbind() functions respectively:
```
( a  <- 1:4 )
```

```
## [1] 1 2 3 4
```

```
( b  <- 5:8 )
```

```
## [1] 5 6 7 8
```

```
( m1 <- rbind(a, b) )
```

```
##   [,1] [,2] [,3] [,4]
## a    1    2    3    4
## b    5    6    7    8
```

```
( m2 <- cbind(a, b) )
```

```
##      a b
## [1,] 1 5
## [2,] 2 6
## [3,] 3 7
## [4,] 4 8
```

```
( m  <- cbind(m2, c = 9:12) )  # naming a column "c" while cbind()'ing it
```

```
##      a b  c
## [1,] 1 5  9
## [2,] 2 6 10
## [3,] 3 7 11
## [4,] 4 8 12
```


Dataframe
retrieve one row/column:
```R
plasmidData["pBR322", ]
plasmidData[2, ]

plasmidData[, "pB2"]
plasmidData[, 3]
```
remove one row/column:
```R
plasmidData[-2, ]
plasmidData[, -3]
```

rbind()/cbind() could also be applied to the data frame as well:
```R
#from scratch
plasmidData <- rbind(plasmidData, 
                     data.frame(Name = "pMAL-p5x", Size = 5752,
                                Marker = "Amp",Ori = "pMB1",
                                Sites = "SacI, AvaI, ..., HindIII",
                                stringsAsFactors = FALSE))
```



Lists are created with the list() function, which works similar to the c() function for vectors. Components are accessed through their index in double square brackets, or through their name, using the “$” operator, if the name has been defined. Here is an example:

all kinds of R objects can go into a list: characters, booleans, any kind of numeric data, even functions - AND they can have different size.

```R
pUC19 <- list(size=2686, marker="ampicillin", ori="ColE1", accession="L01397", BanI=c(235, 408, 550, 1647) )
```

```
pUC19[[1]]
```

```
## [1] 2686
```

```
pUC19[[2]]
```

```
## [1] "ampicillin"
```

```
pUC19$ori
```

```
## [1] "ColE1"
```

```
pUC19$BanI[2]
```

```
## [1] 408
```

```
plasmidDB <- list()
plasmidDB[["pUC19"]] <- pUC19
lapply(plasmidDB, function(x) { return(x$ori) })
```

```
## $pUC19
## [1] "ColE1"
```

#### Subsetting and filtering R objects
We can select rows or columns by index or by names
```R
plasmidData[, 2]
plasmidData[, "Name"]
plasmidData$Name
```

```R
plasmidData$Name[plasmidData$Ori != "ColE1"]
```
plasmidData$Ori != “ColE1” is a logical expression, it gives a vector of TRUE/FALSE values

```R
plasmidData$Name[plasmidData$Size > 3000]
```

The function order() is used to return values (index) that are sorted. Remember this: not sort() but order().

```R
order(plasmidData$Size)
```

```
## [1] 1 3 2
```

```R
plasmidData[order(plasmidData$Size), ]
```

grep() matches substrings in strings and returns a vector of indices:
```R
grep("Tet", plasmidData$Marker)
# mat subtring Tet in the plasmidData$Marker, and return the index of strings
```

```R
plasmidData[grep("Tet", plasmidData$Marker), ]
plasmidData[grep("Tet", plasmidData$Marker), "Ori"]
```

```
( x <- sample(1:10) )
```

```
##  [1]  5  4  9  7  8  6  3  1 10  2
```

```
x[4] <- 99
x
```

```
##  [1]  5  4  9 99  8  6  3  1 10  2
```

```
( x <- x[order(x)] )
```

```
##  [1]  1  2  3  4  5  6  8  9 10 99
```

We need to talk about conditional expressions that test for more than one condition for a moment, things like: “if this is true OR that is true OR my birthday is a Sunday this year …”. To join logical expressions, R has two distinct sets of operators:

- or | and ||,
    
- and & and &&.

**| is for “or” and & is for “and”. But what about && and ||?**

The single operators are “vectorized” whereas the doubled operators short-circuit.

This means if you apply the single operators to a vector, you get a vector of results:

```
x <- c(1, 3, 5, 7, 11, 13, 17)
x > 3 &  x < 17 # FALSE FALSE  TRUE  TRUE  TRUE  TRUE FALSE: all comparisons
```

```
## [1] FALSE FALSE  TRUE  TRUE  TRUE  TRUE FALSE
```

```
x [x > 3 &  x < 17]  #  5  7 11 13
```

```
## [1]  5  7 11 13
```

whereas this stop at the first FALSE

```
x > 3 && x < 17 # FALSE:
```

```
## Warning in x > 3 && x < 17: 'length(x) = 7 > 1' in coercion to
## 'logical(1)'
```

```
## [1] FALSE
```

The vectorized version is usually what you want, e.g. for subsetting, as above. But it is usually not the right way in control structures: there, you usually want never to evaluate unnecessary expressions. Chained “OR” expressions can be aborted after the first TRUE is encountered, and chained “AND” expressions can be aborted after the first FALSE. Which is what the double operators do.

no error: length test is TRUE so is.na() never gets evaluated

```
x <- numeric()

if (length(x) == 0 || is.na(x)) { print("zero") }  # .
```

```
## [1] "zero"
```

whereas this throws an error, because is.na() is evaluated even though x has length zero.

```
if (length(x) == 0 |  is.na(x)) { print("zero") }  
```
**Bottom line: always use || and && in control structures.**

The ifelse() function deserves special mention: its arguments work like an if / else construct …
```R
ifelse(runif(1) > 0.5, "pickles", "cucumbers") #If first condition TRUE return pickles， FAlSE return cucumbers

set.seed(27); ifelse(runif(10) > 0.2, "caution", " to the wind") #it’s vectorized! You can apply it to a whole vector of conditions
```


```
( v5 <- seq(exp(1), pi, length.out = 5) )
```

```
## [1] 2.718282 2.824110 2.929937 3.035765 3.141593
```

```
( v2 <- seq(exp(1), pi, length.out = 2) )
```

```
## [1] 2.718282 3.141593
```

```
( v0 <- seq(exp(1), pi, length.out = 0) )
```

```
## integer(0)
```

```R
for (i in 1:length(v0)) {
  print(v0[i])
}
```
actually we don't want output here, since v0 is empty, we can't have for (i in 1:0) {}
```
## [1] NA
## integer(0)
```

**seq_along() builds a vector of indices over its argument.**

```
seq_along(v5)
```

```
## [1] 1 2 3 4 5
```

```
seq_along(v0)
```

```
## integer(0)
```

```
for (i in seq_along(v5)) {
  print(v5[i])
}
```

```
## [1] 2.718282
## [1] 2.82411
## [1] 2.929937
## [1] 3.035765
## [1] 3.141593
```

```
for (i in seq_along(v0)) {
  print(v0[i])
}
# No output!
```
