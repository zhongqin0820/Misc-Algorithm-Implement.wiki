# 创建日期
20180810

# 学习资料
- [ ] [Data visualization](https://www.kaggle.com/learn/data-visualisation)

# pandas中的数据可视化
主要有四个函数：
- `df.plot.bar()`：条状
- `df.plot.line()`：线状
- `df.plot.area()`：面积
- `df.plot.hist()`：直方图

# 注意事项
使用jupyter进行可视化的时候，一定注意包含如下代码。
```jupyter
import matplotlib.pyplot as plt
%matplotlib inline
```