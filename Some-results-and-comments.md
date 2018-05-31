# Algorithms and results
## Classification
In order to do classification we first created a new column called `Action` in the data set in order to have a target to classify for. Our target has two possible values (`Put` and `Call`):
* `Put`: Recommendation to that the stock will go down and one should get a `put option`.
* `Call`: Recommendation to that the stock will go up and one should get a `call option`.

> [More information regarding Call and Put Options in an investment context](https://www.investopedia.com/exam-guide/cfa-level-1/derivatives/options-calls-puts.asp)

We have used the Random Forest Classifier. The function can be found in the file `DataAnalysis.py`:
```python
def training_classification(file, k=5):
    # print (stockData.info())
    stockData = load_file(file, "timestamp")
    stockData.set_index('timestamp',inplace=True)
    stockData = stockData.dropna()
    # drop the columns open, high and low
    stockData.drop("open", axis=1, inplace=True)
    stockData.drop("high", axis=1, inplace=True)
    stockData.drop("low", axis=1, inplace=True)
    stockData.drop("dividend amount", axis=1, inplace=True)
    stockData.drop("firstDiffAbs", axis=1, inplace=True)
    stockData.drop("firstDiff_%", axis=1, inplace=True)
    stockData.drop("volume", axis=1, inplace=True)
    stockData.drop("ROC_2", axis=1, inplace=True)

    # save features to X
    X = stockData.drop("Action", axis=1)
    # X = X.drop("timestamp", axis=1)
    # save target to Y - in our case the Action to do (Put/Call)
    Y = stockData["Action"].copy()

    # split into training and test set
    Xtrain, Xtest = train_test_split(X, test_size=0.2, random_state=k)
    Ytrain, Ytest = train_test_split(Y, test_size=0.2, random_state=k)
    
    print(Xtrain.info())
    print(Xtest.info())
    
    model = RandomForestClassifier()
    # train the model
    model.fit(Xtrain, Ytrain)
    # test the model
    Yp = model.predict(Xtest)

    # create confusion matrix
    CM = confusion_matrix (Yp, Ytest)
    print (CM)
    accur = metrics.accuracy_score(Ytest,Yp)
    precision = metrics.precision_score(Ytest,Yp, average="macro")
    print ("Accuracy: ",accur,"\nPrecisionScore: ", precision)
```

### Classification Results

* Confusion Matrix:

|    Action        | Put           | Call|
| -------------               |:-------------:              | -----:           |
| Put      | 85 | 58 |
| Call     | 22 | 22 |

* Accuracy:  0.58
* Precision Score:  0.56


## Final Result Comparison of Mean Squared Error
| Regression Algorithm        | Input parameters 1           | Input parameters 2|
| -------------               |:-------------:              | -----:           |
| Random Forest      | 4.63 | 4.99 |
| Linear Regression      | 4.766     | 4.73   |
| Ridge Regression       | 4.766 | 4.73|
| Support Vector Machine |   866.04    | 1524.60    |

## Input Parameter
We tried regression with two different input parameters the first one being a basic and second one with more
### Input parameters 1
Some of the Basic Parameters used

|parameter name |detail|
|--- | --- |
|`n-1`|      price 1 week ago|
|`m_avg_5`  |average price of last 5 weeks|
|`max_10`   |maximum price of last 10 weeks|
|`min_10`   |minimum price of last 10 weeks|
|`score`    |advance sentiment analysis score|
|`pos_simple`  |basic sentiment analysis positive score |
|`neg_simple`  |basic sentiment analysis negative score|


### Input parameters 2
Extra parameters used over the previous

|parameter name |detail|
|--- | --- |
|`n-2`|price of 2 weeks ago|
|`n-3`|price of 3 weeks ago|
|`n-4`|price of 4 weeks ago|
|`n-5`|price of 5 weeks ago|
|`diff%-1| percentage difference of price between 1 week and 2 weeks ago| 



# Individual Results
## Random Forest Regression
### Input parameters 1
![Regression Result](https://github.com/ashleshbhat/stock_market_predictor/blob/master/Plots%20for%20Wiki/random_forest-1_1.png)
![scatter plot](https://github.com/ashleshbhat/stock_market_predictor/blob/master/Plots%20for%20Wiki/random_forest-2_1.png)

### Input parameters 2
![Regression Result](https://github.com/ashleshbhat/stock_market_predictor/blob/master/Plots%20for%20Wiki/random_forest-1_2.png)
![scatter plot](https://github.com/ashleshbhat/stock_market_predictor/blob/master/Plots%20for%20Wiki/random_forest-2_2.png)

## Linear Regression and Ridge
### Input parameters 1
![Regression Result](https://github.com/ashleshbhat/stock_market_predictor/blob/master/Plots%20for%20Wiki/linear_regression-1_1.png)
![scatter plot](https://github.com/ashleshbhat/stock_market_predictor/blob/master/Plots%20for%20Wiki/linear_regression-2_1.png)

### Input parameters 2
![Regression Result](https://github.com/ashleshbhat/stock_market_predictor/blob/master/Plots%20for%20Wiki/linear_regression-1_2.png)
![scatter plot](https://github.com/ashleshbhat/stock_market_predictor/blob/master/Plots%20for%20Wiki/linear_regression-2_2.png)

## Support Vector Machines
### Input parameters 1
![Regression Result](https://github.com/ashleshbhat/stock_market_predictor/blob/master/Plots%20for%20Wiki/svm-1_1.png)
![scatter plot](https://github.com/ashleshbhat/stock_market_predictor/blob/master/Plots%20for%20Wiki/svm-2_1.png)

### Input parameters 2
![Regression Result](https://github.com/ashleshbhat/stock_market_predictor/blob/master/Plots%20for%20Wiki/svm-1_2.png)
![scatter plot](https://github.com/ashleshbhat/stock_market_predictor/blob/master/Plots%20for%20Wiki/svm-2_2.png)


