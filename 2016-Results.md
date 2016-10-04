##October 3, 2016
Running through the last models, it was noticed that the `cloudCover` was not auto populating from DarkSky.net, which resulted in unnecessary rows containing `NULL` in them being taken from the analysis. When that was corrected the following are the new baseline matrices. The cut-off points to obtain the baseline confusion matrices for 2016 were RF=100 and GBM = 1000.

###2016 Preliminary Confusion Matrices:

* Consensus Matrix = All 3 predicting TRUE
* Democratic Matrix = Any 2 of 3 models predicting TRUE

[Consensus / 33.3%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 1106          | 14 / 2.81%   |
| Actual True   | 129           | 7 / 5.14%    |

[Democratic / 15.2%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 809           | 329 / 28.9%  |
| Actual True   | 77            | 59 / 43.4%   |

[Singular / 12.4%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 383           | 755 / 66.3%  |
| Actual True   | 37            | 107 / 78.7%  |

[SVC Model / 8.9%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 872           | 266 / 23.4%  |
| Actual True   | 110           | 26 / 19.1%   |

[RF Model / 12.6%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 546           | 592 / 52.0%  |
| Actual True   | 51            | 85 / 62.5%   |

[GBM Model / 14.9%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 880           | 258 / 22.7%  |
| Actual True   | 74            | 62 / 44.9%   |

***
###Combination Matrices:

The GBM model in the preliminary matrices seems to be performing at a higher rate than the other 2 models.  This could be confirmed further by looking at the combination of all 3 matrices:

[RF and GBM / 19.7%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 954           | 184 / 16.2%  |
| Actual True   | 91            | 45 / 33.1%   |

[SVC and GBM / 16.9%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 1079          | 59 / 5.2%    |
| Actual True   | 124           | 12 / 8.8%    |

[SVC and RF / 5.3%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 998           | 150 / 13.2%  |
| Actual True   | 120           | 16 / 11.7%   |

[Weighted Democratic / 19.2%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 927           | 211 / 18.5%  |
| Actual True   | 86            | 50 / 36.8%   |



***



##September 27, 2016
There are now 3 models for predicting [Random Forest (RF), Gradient Boosting (GBM), and Supporting Vector (SVC)]. Using those 3 models we have come up with the confusion matrices using the 2016 data to predict what the 2016 season would have looked like if we were using the models. The cut-off points to obtain the preliminary confusion matrices for 2016 were RF=4.8 and GBM = 7.01. 

The measures from the matrices that will be used to determine a desirable model will be: false-positive rate (FPR), and the true-positive rate(TPR) and precision. An example matrix with the measures is shown below:

[Matrix Name/ Precision]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | TN            | FP / FPR     |
| Actual True   | FN            | TP / TPR     |

* FPR = FP/(FP+TN)
* TRP = TP/(TP+FN)
* PRECISION = TP/(TP+FP)

***

[2015 Matrix/ 44.8%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 1302          | 16 / 2.31%   |
| Actual True   | 187           | 13 / 6.5%    |

In the end, the 2015 matrix is the standard that will hopefully be improved upon in the future.

***
###2016 Preliminary Confusion Matrices:

* Consensus Matrix = All 3 predicting TRUE
* Democratic Matrix = Any 2 of 3 models predicting TRUE

[Consensus / 6.7%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 591           | 14 / 2.31%   |
| Actual True   | 38            | 1 / 2.56%    |

[Democratic / 9.9%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 541           | 64 / 10.6%   |
| Actual True   | 32            | 7 / 17.9%    |

[Singular / 7.0%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 286           | 319 / 52.7%  |
| Actual True   | 15            | 24 / 61.5%   |

[SVC Model / 5.2%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 329           | 276 / 45.6%  |
| Actual True   | 24            | 15 / 45.6%   |

[RF Model / 7.8%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 558           | 47 / 7.8%    |
| Actual True   | 35            | 4 / 10.2%    |

[GBM Model / 14.9%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 531           | 74 / 12.2%   |
| Actual True   | 26            | 13 / 33.3%   |

***
###Combination Matrices:

The GBM model in the preliminary matrices seems to be performing at a higher rate than the other 2 models.  This could be confirmed further by looking at the combination of all 3 matrices:

[RF and GBM / 14.3%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 587           | 18 / 3.0%    |
| Actual True   | 36            | 3 / 7.7%     |

[SVC and GBM / 8.7%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 563           | 42 / 6.9%    |
| Actual True   | 35            | 4 / 10.3%    |

[SVC and RF / 5.3%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 573           | 36 / 5.3%    |
| Actual True   | 37            | 2 / 5.1%     |

The combination matrices demonstrate a couple of things. First, the GBM combines well with the other models to create higher FPR than TPR. Second, the RF and SVC do not combine well.  With this knowledge, a matrix where you combine the combination matrices that contain the GBM and then stay away the SVC/RF combination model (weighted democratic model) should be better than the preliminary democratic model. 

[Weighted Democratic / 11.5%]

|               | Predict False | Predict True |
|---------------|---------------|--------------|
| Actual  False | 559           | 46 / 7.6%    |
| Actual True   | 33            | 6 / 15.4%    |

The weighted democratic model overall performs better than the preliminary democratic model.

In general, the precision is lacking in all of the matrices that have been researched. Increasing precision is the goal for the future models.
***

***
