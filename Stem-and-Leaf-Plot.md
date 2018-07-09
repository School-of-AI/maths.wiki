### Stem and Leaf Plot

A stem and leaf plot is a way of summarizing a set of data measured on an interval scale.  
  It is often used in exploratory data analysis to illustrate the major features of the distribution of the data in a convenient and easily drawn form.  
  A stem and leaf plot is similar to a histogram but is usually a more informative display for relatively small data sets (<100 data points).  
  It provides a table as well as a picture of the data and from it we can readily write down the data in order of magnitude, which is useful for many statistical procedures.

________________________________________________________________________________________________________________

Example : 35, 42, 38, 57, 2, 24, 27, 36, 45, 60, 38, 40, 40, 44, 1, 44, 48, 84, 38, 20, 4, 2, 48, 58, 21

`# Sorted -> 1, 2, 2, 4, 20, 21, 24, 27, 35, 36, 38, 38, 38, 40, 40, 42, 44, 44, 45, 48, 48, 57, 58, 60, 84`

0 | 1224

1 | 

2 | 0147

3 | 56888

4 | 00244588

5 | 78

6 | 0

7 | 

8 | 4


***
In **Python** :
```
import stemgraphic
import pandas as pd
from jupyterthemes import jtplot
jtplot.style()

x = [35, 42, 38, 57, 2, 24, 27, 36, 45, 60, 38, 40, 
     40, 44, 1, 44, 48, 84, 38, 20, 4, 2, 48, 58, 21]

y = pd.Series(x)
fig, ax = stemgraphic.stem_graphic(y)
```

In **R**:

```
x <- c(35, 42, 38, 57, 2, 24, 27, 36, 45, 60, 38, 40, 40, 44, 1, 44, 48, 84, 38, 20, 4, 2, 48, 58, 21)

stem(x, scale = 2)

```

Refs:
1) http://www.stat.yale.edu/Courses/1997-98/101/stem.htm
2) https://www.rosettacode.org/wiki/Stem-and-leaf_plot#Python
3) https://www.youtube.com/watch?v=OaJXJduRiIE&t=301s