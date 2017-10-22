### xgboost使用教程
- http://blog.csdn.net/u010414589/article/details/51153310

- http://blog.csdn.net/hb707934728/article/details/70739382

- http://blog.csdn.net/sb19931201/article/details/52577592

#### [xgboost](https://cran.r-project.org/web/packages/xgboost/xgboost.pdf)
- 参考blog

`data = np.random.rand(5, 10)  # 5 entities, each contains 10 features`
`label = np.random.randint(2, size=5)  # binary target`
`dtrain = xgb.DMatrix(data, label=label)`
`print(dtrain)`
