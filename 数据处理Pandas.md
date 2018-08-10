# 创建日期
20180808

# 学习资料
- [ ] [writing modern idiomatic pandas](https://tomaugspurger.github.io/modern-1-intro.html)
- [x] [Learning in Kaggle:pandas](https://www.kaggle.com/learn/pandas)
- [x] ~~[Importing & Cleaning Data with Python](https://www.datacamp.com/tracks/importing-cleaning-data-with-python)~~

# Learning in Kaggle
## 特征工程
- [x] [Introduction: Home Credit Default Risk Competition](https://www.kaggle.com/willkoehrsen/start-here-a-gentle-introduction/)
- [ ] [Introduction: Manual Feature Engineering](https://www.kaggle.com/willkoehrsen/introduction-to-manual-feature-engineering)
- [ ] [Introduction: Manual Feature Engineering (part two)](https://www.kaggle.com/willkoehrsen/introduction-to-manual-feature-engineering-p2)
- [ ] [Introduction to Automated Feature Engineering](https://www.kaggle.com/willkoehrsen/automated-feature-engineering-basics)
- [ ] [Advanced Automated Feature Engineering](https://www.kaggle.com/willkoehrsen/tuning-automated-feature-engineering-exploratory)
- [x] [Introduction: Feature Selection](https://www.kaggle.com/willkoehrsen/introduction-to-feature-selection)
- [ ] [Intro to Model Tuning: Grid and Random Search](https://www.kaggle.com/willkoehrsen/intro-to-model-tuning-grid-and-random-search)
- [ ] [Automated Model Tuning](https://www.kaggle.com/willkoehrsen/automated-model-tuning)
- [ ] [Model Tuning Results](https://www.kaggle.com/willkoehrsen/model-tuning-results-random-vs-bayesian-opt/notebook)

## pandas
### 数据索引
`pandas`有两种方式进行数据索引. 其中，`loc`和`iloc`都是行优先规则。不同的是，iloc因为是按照索引下表的方式，所以它是从0开始计算，而loc则不是...
#### index-based
通过数值索引下标索引数据，`iloc`使用此种方式.

#### label-based
通过标签进行下表索引数据，`loc`使用此种方式。`loc`搭配条件查询方便进行索引。

### 数据描述
#### `info()`与`describe()`
只要是`DataFrame`的数据都可以使用这两个函数进行数据的统计。

### 聚类
`value_counts` is just a shortcut to this `groupby` operation.

### 缺省值的问题
显示为：`NaN`

- `isnull()`表示缺省则为`True`，配合`fillna()`使用
- `notnull()`

### combining
需要注意的是，不论如何操作，都需要重新赋值才会生效...

#### concat
连接，类似`list.concat()`；当数据有相同字段的时候很有用。

#### join
`join`操作只需要一个索引下表的名字相同就可以进行连接了...

使用`lsuffix`和`rsuffix`进行对相同的索引下表重命名。

#### merge
`merge`能够实现的，`join`都可以做到...

### chaining
参考每个操作一行，使用圆括号括起来。

# Importing & Cleaning Data with Python
- [x] ~~[在线学习网址：DataCamp](https://www.datacamp.com/tracks/importing-cleaning-data-with-python)~~

## The importance of flat files in data science
### 名词
- header
- record

### 常见格式
- txt：意味着分隔符有很多
- csv：逗号分隔，comma separated value 

### 存储方式及对应python库
- array：numpy
- dataframe：pandas

## 常用的处理库
### numpy
```py
# filename,delimiter,skiprow,name 
np.loadtxt()
np.genfromtxt()
np.recfromcsv()
```

### pandas
缺省值常常以`NA`或者`NaN`显示
```py
# filename, nrows, header
# filename, sep, comment, na_values
data = pd.read_csv() # read_table()
data.head()
data_array = data.values
```

## 数据分析师常用python包
[Python for Data Analysis](http://shop.oreilly.com/product/0636920023784.do)值得一读。

- NumPy: the fundamental package for scientific computing
- matplotlib: the most popular Python library for producing plots and other 2D data visualizations
- seaborn: 另一个可视化工具
- pandas: a library providing high-performance, easy-to-use data structures and data analysis tools
- SciPy: a collection of packages addressing a number of different standard problem domains in scientific computing
- sklearn: machine learning in Python

