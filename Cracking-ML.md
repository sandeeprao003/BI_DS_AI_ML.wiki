Best solution is achieved using ensemble of well-tuned individual models along with feature engineering
Two parts needs to be focused. 
* Feature Engineering
* Ensemble modeling

Ensemble Concepts: 
* Averaging
* Majority Vote (Max Vote)
* Weighted average

Ensemble Techniques: 
* BRAGGING (Bootstrap Aggregating) -> Goal is to Reduce Variation. 
   Ex:Random Forest uses this concept and goes step ahead by randomly choosing a subset of feature and sample to make the splits while training

* BOOSTING -> Sequential Technique. The following Algorithm will be trained to residual of the first Algorithm thus give higher weights to those observations that were poorly predicted to the previous model. This is focused on reducing BIAS and Boosting is prone to over-fitting. So parameter tuning becomes crucial to avoid over-fitting. 
   Ex:XGBoost, GBM, ADABOOST, etc

* STACKING: Stacking multiple layer of ML models.Each Models passes its prediction to top model above and top layer model takes decision based on output of models below it. The two criteria for selecting the model are two: 
      - 1: Individual Models fulfills particular accuracy criteria 
      - 2: Model Predictions of individuals are not highly co-related with predictions of other models
   The top model model can also be replaced with simpler formula like Averaging, Majority vote, Weighted Average.

Ensemble Models can be used to capture Linear and simple as well Non-linear complex relationships in the data. 

Implementing Ensemble model using CARET Package in R-Studio: (Classification and Regression Training). This package provides uniform interface for Data splitting, Pre-processing, Feature Selection, Variable importance Estimation. 
* CARET mainly used for Supervised Learning. 

R- Studio Setup: 
* Install CARET in RStudio using the command:  install.packages("caret", dependencies = c("Depends", "Suggests"))
* Downloaded packages are in 'C:\Users\Sandeep Rao\AppData\Local\Temp\RtmpiQGHzi\downloaded_packages’ folder












References: 
* https://www.analyticsvidhya.com/blog/2017/02/introduction-to-ensembling-along-with-implementation-in-r/
