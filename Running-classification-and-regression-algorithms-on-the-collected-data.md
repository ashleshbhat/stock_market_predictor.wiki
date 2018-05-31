# Explanations for Algorithms used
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

## Results
* Confusion Matrix:

`[[85 58]`

` [22 26]]`

* Accuracy:  0.58
* Precision Score:  0.56
