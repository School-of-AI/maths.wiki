**Standard Deviation σ**

The Standard Deviation is a measure of how spread out numbers are.

Formula - square root of the Variance

Variance - The average of the squared differences from the Mean.

The "Population Standard Deviation": ![standard-deviation-population-formula](https://github.com/School-of-AI/maths/blob/master/wiki/images/statistics/standard-deviation-population-formula.gif)

The "Sample Standard Deviation": ![standard-deviation-sample-formula](https://github.com/School-of-AI/maths/blob/master/wiki/images/statistics/standard-deviation-sample-formula.gif)

***

```
"""
Python 2.7.6
"""
from __future__ import division
from math import sqrt


def cal_standard_deviation(numbers, sample=False):
    """
    Sample: True/False
    """
    N = len(numbers)
    mean = sum(numbers)/N
    variance = sum((i-mean)**2 for i in numbers)
    if sample:
        N -= 1
    standard_deviation = sqrt(variance/N)
    return standard_deviation

cal_standard_deviation([10, 20, 30, 40, 50])              # returns -> 14.1421356237
cal_standard_deviation([10, 20, 30, 40, 50], sample=True) # returns -> 15.8113883008 
```
Or using NumPy

```
import numpy as np
# Population
np.std(numbers)
# Sample
np.std(numbers, ddof=1)
```
***

Refs:
1) https://www.mathsisfun.com/data/standard-deviation.html