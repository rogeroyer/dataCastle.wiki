### xgboost.XGBClassifier()

import xgboost as xgb

clf = xgb.XGBClassifier(
    base_score=0.5, 
    colsample_bylevel=1, 
    colsample_bytree=0.8, 
    gamma=0, 
    learning_rate=0.1, 
    max_delta_step=0, 
    max_depth=4,
    min_child_weight=6, 
    missing=None, 
    n_estimators=140, 
    nthread=4,
    objective='binary:logistic', 
    reg_alpha=0, reg_lambda=1,
    scale_pos_weight=1, seed=27, 
    silent=True, subsample=0.8
)

#### [infered site](http://xgboost.readthedocs.io/en/latest/python/python_api.html)
#### [infered site two](http://skyhigh233.com/blog/2016/12/03/para-tune-xgboost/)
Scikit-Learn API

Scikit-Learn Wrapper interface for XGBoost.

class xgboost.XGBRegressor(max_depth=3, learning_rate=0.1, n_estimators=100, silent=True, objective='reg:linear', booster='gbtree', n_jobs=1, nthread=None, gamma=0, min_child_weight=1, max_delta_step=0, subsample=1, colsample_bytree=1, colsample_bylevel=1, reg_alpha=0, reg_lambda=1, scale_pos_weight=1, base_score=0.5, random_state=0, seed=None, missing=None, **kwargs)

    Bases: xgboost.sklearn.XGBModel, object

    Implementation of the scikit-learn API for XGBoost regression.
        Parameters

    max_depth : int
        Maximum tree depth for base learners.
    learning_rate : float
        Boosting learning rate (xgb’s “eta”)
    n_estimators : int
        Number of boosted trees to fit.
    silent : boolean
        Whether to print messages while running boosting.
    objective : string or callable
        Specify the learning task and the corresponding learning objective or a custom objective function to be used (see note below).
    booster: string
        Specify which booster to use: gbtree, gblinear or dart.
    nthread : int
        Number of parallel threads used to run xgboost. (Deprecated, please use n_jobs)
    n_jobs : int
        Number of parallel threads used to run xgboost. (replaces nthread)
    gamma : float
        Minimum loss reduction required to make a further partition on a leaf node of the tree.
    min_child_weight : int
        Minimum sum of instance weight(hessian) needed in a child.
    max_delta_step : int
        Maximum delta step we allow each tree’s weight estimation to be.
    subsample : float
        Subsample ratio of the training instance.
    colsample_bytree : float
        Subsample ratio of columns when constructing each tree.
    colsample_bylevel : float
        Subsample ratio of columns for each split, in each level.
    reg_alpha : float (xgb’s alpha)
        L1 regularization term on weights
    reg_lambda : float (xgb’s lambda)
        L2 regularization term on weights
    scale_pos_weight : float
        Balancing of positive and negative weights.
    base_score:
        The initial prediction score of all instances, global bias.
    seed : int
        Random number seed. (Deprecated, please use random_state)
    random_state : int
        Random number seed. (replaces seed)
    missing : float, optional
        Value in the data which needs to be present as a missing value. If None, defaults to np.nan.
    **kwargs : dict, optional

        Keyword arguments for XGBoost Booster object. Full documentation of parameters can be found here: https://github.com/dmlc/xgboost/blob/master/doc/parameter.md. Attempting to set a parameter via the constructor args and **kwargs dict simultaneously will result in a TypeError. Note:

            **kwargs is unsupported by Sklearn. We do not guarantee that parameters passed via this argument will interact properly with Sklearn.




