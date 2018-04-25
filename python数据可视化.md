### **箱线图**
```python
import matplotlib.pyplot as plt
import pandas

# df = [[1, 2, 3, 4, 5, 6, 7, 8, 9], [1, 2, 3, 4, 5, 6, 7, 8, 9], [1, 2, 3, 4, 5, 6, 7, 8, 9]]
df = [[1, 2, 3, 4], [4, 5, 6, 7], [7, 8, 9, 10]]
df = pandas.DataFrame(df)
df.columns = ['Age', 'Name', 'Score', 'Weight']

print(df)
fig = plt.figure()
ax = fig.add_subplot(221)  # 坐标1-1 #
ax.boxplot(df['Age'])
ax = fig.add_subplot(222)  # 坐标1-2 #
ax.boxplot(df['Name'])
ax = fig.add_subplot(223)  # 坐标2-1 #
ax.boxplot(df['Score'])
ax = fig.add_subplot(224)  # 坐标2-2 #
ax.boxplot(df['Weight'])
plt.show()
```

- [matplotlib教程](https://www.jianshu.com/p/aa4150cf6c7f)

- [seaborn教程](http://seaborn.pydata.org/api.html)
