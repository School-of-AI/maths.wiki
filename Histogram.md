### Histogram

A histogram is an accurate representation of the distribution of numerical data.   
  It is an estimate of the probability distribution of a continuous variable (quantitative variable).  
  The bins are usually specified as consecutive, non-overlapping intervals of a variable.  
  The bins (intervals) must be adjacent, and are often (but are not required to be) of equal size.


***
In Python:
```
import matplotlib.pyplot as plt

x = [1,1,2,2,2,2,2,3,3,3,4,4,5]
_ = plt.hist(x, bins=5)
_ = plt.xlabel('numbers')
_ = plt.ylabel('count')
plt.show()
```

![Histogram](https://github.com/School-of-AI/maths/blob/master/wiki/images/statistics/histogram.png)
In R:
```
x <- c(1, 1, 2, 2, 2, 2, 2, 3, 3, 3, 4, 4, 5)

hist(x, xlab="numbers", breaks=5)
```

Refs:
1) https://en.wikipedia.org/wiki/Histogram
2) https://www.mathsisfun.com/data/histograms.html