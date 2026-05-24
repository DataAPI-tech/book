# Python 数据处理实践

Python 是数据领域最流行的编程语言之一，拥有丰富的数据处理库和工具。本章将介绍 Python 在数据处理、分析和可视化方面的最佳实践。

## 📋 目录

- [Python 数据处理生态](#python-数据处理生态)
- [NumPy 数值计算](#numpy-数值计算)
- [Pandas 数据分析](#pandas-数据分析)
- [数据可视化](#数据可视化)
- [数据清洗实战](#数据清洗实战)
- [性能优化](#性能优化)

## Python 数据处理生态

### 🛠️ 核心库组成

```
Python 数据科学生态
├── NumPy          # 基础数值计算
├── Pandas         # 数据分析
├── Matplotlib     # 可视化
├── Scikit-learn   # 机器学习
├── PyTorch/TensorFlow  # 深度学习
└── Dask/Spark     # 大规模数据处理
```

### 📦 环境配置

```bash
# 基础环境
pip install numpy pandas matplotlib seaborn jupyter

# 数据科学环境 (推荐)
pip install numpy pandas matplotlib seaborn scikit-learn

# 大数据环境
pip install dask pyspark
```

```python
# 常用导入方式
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
```

## NumPy 数值计算

### 📊 数组基础操作

```python
import numpy as np

# 创建数组
arr1 = np.array([1, 2, 3, 4, 5])
arr2 = np.arange(0, 10, 2)  # [0, 2, 4, 6, 8]
arr3 = np.linspace(0, 1, 5)  # [0, 0.25, 0.5, 0.75, 1]
arr4 = np.zeros((3, 4))  # 3x4 全零矩阵
arr5 = np.ones((2, 3))   # 2x3 全一矩阵
arr6 = np.random.rand(3, 3)  # 3x3 随机矩阵

# 数组属性
print(f"形状: {arr1.shape}")
print(f"维度: {arr1.ndim}")
print(f"数据类型: {arr1.dtype}")
print(f"元素个数: {arr1.size}")

# 数组运算
arr_sum = arr1 + arr2  # 元素级加法
arr_prod = arr1 * 2    # 标量乘法
arr_sq = arr1 ** 2     # 元素级平方
```

### 🔢 数组索引和切片

```python
# 一维数组索引
arr = np.array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])

# 切片操作
first_five = arr[:5]       # [0, 1, 2, 3, 4]
last_three = arr[-3:]     # [7, 8, 9]
even_index = arr[::2]     # [0, 2, 4, 6, 8]
reverse = arr[::-1]       # [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]

# 二维数组索引
matrix = np.array([
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
])

# 获取特定元素
element = matrix[1, 2]  # 6

# 获取行/列
row = matrix[1, :]     # [4, 5, 6]
col = matrix[:, 1]     # [2, 5, 8]

# 布尔索引
bool_idx = arr > 5     # [False, False, ..., True]
filtered = arr[arr > 5]  # [6, 7, 8, 9]
```

### 📈 广播机制

```python
# NumPy 广播示例
a = np.array([[1, 2, 3],
              [4, 5, 6]])

b = np.array([10, 20, 30])

# 广播: 将 b 加到每一行
c = a + b
# [[11, 22, 33],
#  [14, 25, 36]]

# 标量广播
d = a * 2
# [[2, 4, 6],
#  [8, 10, 12]]
```

### ⚡ 常用统计函数

```python
arr = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])

# 统计函数
np.sum(arr)           # 求和: 55
np.mean(arr)          # 平均值: 5.5
np.median(arr)        # 中位数: 5.5
np.std(arr)           # 标准差
np.var(arr)           # 方差
np.min(arr)           # 最小值: 1
np.max(arr)           # 最大值: 10
np.argmin(arr)        # 最小值索引: 0
np.argmax(arr)        # 最大值索引: 9

# 多维数组统计
matrix = np.array([[1, 2, 3],
                   [4, 5, 6]])

np.sum(matrix, axis=0)  # 按列求和: [5, 7, 9]
np.sum(matrix, axis=1)  # 按行求和: [6, 15]
```

## Pandas 数据分析

### 📊 Series 和 DataFrame

```python
import pandas as pd

# 创建 Series
s = pd.Series([1, 3, 5, 7, 9], index=['a', 'b', 'c', 'd', 'e'])

# 创建 DataFrame
data = {
    'name': ['Alice', 'Bob', 'Charlie', 'David'],
    'age': [25, 30, 35, 40],
    'city': ['Beijing', 'Shanghai', 'Guangzhou', 'Shenzhen'],
    'salary': [15000, 20000, 25000, 30000]
}

df = pd.DataFrame(data)
print(df.head())
print(df.info())
print(df.describe())
```

### 🔍 数据选择

```python
# 选择列
names = df['name']          # 单列
subset = df[['name', 'age']]  # 多列

# 选择行
first_row = df.iloc[0]      # 按索引
last_row = df.iloc[-1]

# 条件筛选
young = df[df['age'] < 35]
high_salary = df[df['salary'] > 20000]
combined = df[(df['age'] < 35) & (df['salary'] > 20000)]

# 使用 loc 和 iloc
row_loc = df.loc[0]                    # 索引为0的行
cell_loc = df.loc[0, 'name']           # 特定单元格
slice_loc = df.loc[0:2, 'name':'age']  # 行和列切片
```

### 📈 数据操作

```python
# 添加新列
df['bonus'] = df['salary'] * 0.1
df['total_income'] = df['salary'] + df['bonus']

# 修改列
df['age'] = df['age'] + 1

# 删除列
df = df.drop('bonus', axis=1)

# 重命名列
df = df.rename(columns={'name': 'Name', 'age': 'Age'})

# 数据类型转换
df['age'] = df['age'].astype(int)
df['salary'] = pd.to_numeric(df['salary'])

# 排序
df_sorted = df.sort_values('salary', ascending=False)
df_sorted_multi = df.sort_values(['age', 'salary'], ascending=[True, False])
```

### 🔄 数据聚合和分组

```python
# 分组聚合
grouped = df.groupby('city')
salary_mean = grouped['salary'].mean()

# 多聚合函数
agg_result = df.groupby('city').agg({
    'salary': ['sum', 'mean', 'max', 'min'],
    'age': 'mean'
})

# 透视表
pivot = df.pivot_table(
    values='salary',
    index='city',
    columns='age',
    aggfunc='mean'
)
```

### 🔗 数据合并

```python
# 创建示例数据
df1 = pd.DataFrame({'key': ['A', 'B', 'C'], 'value1': [1, 2, 3]})
df2 = pd.DataFrame({'key': ['B', 'C', 'D'], 'value2': [4, 5, 6]})

# 内连接
inner_join = pd.merge(df1, df2, on='key', how='inner')

# 左连接
left_join = pd.merge(df1, df2, on='key', how='left')

# 外连接
outer_join = pd.merge(df1, df2, on='key', how='outer')

# 拼接
concat_df = pd.concat([df1, df2], axis=0)
```

## 数据可视化

### 📊 Matplotlib 基础

```python
import matplotlib.pyplot as plt

# 设置中文字体
plt.rcParams['font.sans-serif'] = ['SimHei', 'Arial Unicode MS']
plt.rcParams['axes.unicode_minus'] = False

# 基础图表
x = [1, 2, 3, 4, 5]
y = [2, 4, 6, 8, 10]

plt.figure(figsize=(10, 6))
plt.plot(x, y, 'b-o', label='y = 2x')
plt.xlabel('X轴')
plt.ylabel('Y轴')
plt.title('简单折线图')
plt.legend()
plt.grid(True)
plt.show()

# 多子图
fig, axes = plt.subplots(2, 2, figsize=(12, 10))

axes[0, 0].plot(x, y, 'r-o')
axes[0, 0].set_title('折线图')

axes[0, 1].bar(x, y, color='green')
axes[0, 1].set_title('柱状图')

axes[1, 0].scatter(x, y, s=100, c='red')
axes[1, 0].set_title('散点图')

axes[1, 1].pie(y, labels=x, autopct='%1.1f%%')
axes[1, 1].set_title('饼图')

plt.tight_layout()
plt.show()
```

### 📈 Seaborn 统计绘图

```python
import seaborn as sns
import pandas as pd

# 设置样式
sns.set_style('whitegrid')
sns.set_palette('husl')

# 加载示例数据
tips = sns.load_dataset('tips')

# 分布图
fig, axes = plt.subplots(1, 3, figsize=(15, 5))

# 直方图
sns.histplot(tips['total_bill'], kde=True, ax=axes[0])
axes[0].set_title('金额分布')

# 箱线图
sns.boxplot(x='day', y='total_bill', data=tips, ax=axes[1])
axes[1].set_title('各天消费分布')

# 小提琴图
sns.violinplot(x='day', y='total_bill', hue='sex', data=tips, ax=axes[2])
axes[2].set_title('消费分布(按性别)')

plt.tight_layout()
plt.show()

# 关系图
sns.relplot(x='total_bill', y='tip', hue='smoker', 
            style='smoker', size='size', data=tips)
plt.title('账单与小费关系')
plt.show()

# 热力图
correlation = tips.corr()
sns.heatmap(correlation, annot=True, cmap='coolwarm', center=0)
plt.title('相关性热力图')
plt.show()
```

### 📊 专业图表类型

```python
# 堆叠柱状图
categories = ['A', 'B', 'C', 'D']
values1 = [20, 35, 30, 25]
values2 = [25, 30, 35, 30]

plt.bar(categories, values1, label='Group 1')
plt.bar(categories, values2, bottom=values1, label='Group 2')
plt.legend()
plt.title('堆叠柱状图')
plt.show()

# 面积图
plt.stackplot(categories, values1, values2, 
              labels=['Group 1', 'Group 2'],
              colors=['#1f77b4', '#ff7f0e'])
plt.legend()
plt.title('堆叠面积图')
plt.show()

# 双轴图
fig, ax1 = plt.subplots()

ax1.bar(categories, values1, color='b', alpha=0.7)
ax1.set_ylabel('Group 1', color='b')

ax2 = ax1.twinx()
ax2.plot(categories, values2, color='r', marker='o')
ax2.set_ylabel('Group 2', color='r')

plt.title('双轴图示例')
plt.show()
```

## 数据清洗实战

### 🧹 常见数据清洗操作

```python
import pandas as pd
import numpy as np

# 创建带问题的示例数据
df = pd.DataFrame({
    'name': ['Alice', 'Bob', None, 'David', 'Eve'],
    'age': [25, -5, 30, 150, 28],
    'email': ['alice@email.com', 'bob@email.com', 'charlie', '@email.com', 'eve@email.com'],
    'salary': ['15000', '20000', None, '30000', 'abc'],
    'join_date': ['2020-01-15', '2020/02/20', '2020-03-10', 'invalid', '2020-05-01']
})

print("原始数据:")
print(df)
print("\n缺失值统计:")
print(df.isnull().sum())
```

### ✅ 缺失值处理

```python
# 1. 删除缺失值
df_cleaned = df.dropna()

# 2. 填充缺失值
# 数值列用均值/中位数填充
df['age'].fillna(df['age'].median(), inplace=True)
df['salary'] = pd.to_numeric(df['salary'], errors='coerce')
df['salary'].fillna(df['salary'].median(), inplace=True)

# 字符串列用众数或固定值填充
df['name'].fillna('Unknown', inplace=True)
df['email'].fillna('no_email@placeholder.com', inplace=True)
```

### 🔧 数据类型转换

```python
# 数值转换
df['age'] = pd.to_numeric(df['age'], errors='coerce')
df['salary'] = pd.to_numeric(df['salary'].astype(str).str.replace(',', ''), errors='coerce')

# 日期转换
df['join_date'] = pd.to_datetime(df['join_date'], errors='coerce')

# 清理后检查
print("\n数据类型:")
print(df.dtypes)
```

### 🎯 异常值处理

```python
# 使用 IQR 方法处理异常值
def remove_outliers_iqr(df, column):
    Q1 = df[column].quantile(0.25)
    Q3 = df[column].quantile(0.75)
    IQR = Q3 - Q1
    lower_bound = Q1 - 1.5 * IQR
    upper_bound = Q3 + 1.5 * IQR
    
    return df[(df[column] >= lower_bound) & (df[column] <= upper_bound)]

# 过滤不合理年龄
df_cleaned = remove_outliers_iqr(df, 'age')
print(f"\n过滤后记录数: {len(df_cleaned)}")

# 或者将异常值替换为边界值
def cap_outliers(df, column):
    Q1 = df[column].quantile(0.25)
    Q3 = df[column].quantile(0.75)
    IQR = Q3 - Q1
    lower_bound = Q1 - 1.5 * IQR
    upper_bound = Q3 + 1.5 * IQR
    
    df[column] = df[column].clip(lower=lower_bound, upper=upper_bound)
    return df

df = cap_outliers(df, 'age')
```

### 🧪 数据验证

```python
# 定义验证规则
def validate_data(df):
    errors = []
    
    # 姓名不能为空
    if df['name'].isnull().any():
        errors.append("存在空姓名")
    
    # 年龄范围
    if (df['age'] < 0).any() or (df['age'] > 120).any():
        errors.append("存在不合理年龄")
    
    # 邮箱格式
    email_pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    invalid_emails = df[~df['email'].str.match(email_pattern, na=False)]
    if len(invalid_emails) > 0:
        errors.append(f"存在无效邮箱: {len(invalid_emails)} 个")
    
    # 薪资必须为正数
    if (df['salary'] < 0).any():
        errors.append("存在负薪资")
    
    return errors

validation_errors = validate_data(df)
print("\n验证结果:")
for error in validation_errors:
    print(f"- {error}")
```

## 性能优化

### ⚡ 向量化操作

```python
import numpy as np
import pandas as pd
import time

# 创建大数据集
n = 1000000
data = np.random.randn(n)

# 慢速方式：循环
start = time.time()
result_slow = []
for x in data:
    result_slow.append(x ** 2)
slow_time = time.time() - start

# 快速方式：向量化
start = time.time()
result_fast = data ** 2
fast_time = time.time() - start

print(f"循环方式耗时: {slow_time:.4f}秒")
print(f"向量化耗时: {fast_time:.4f}秒")
print(f"加速比: {slow_time / fast_time:.2f}x")
```

### 🧮 使用 apply 的替代方案

```python
import pandas as pd

# 创建 DataFrame
df = pd.DataFrame({
    'A': range(100000),
    'B': range(100000, 200000)
})

# 方式1: apply (较慢)
start = time.time()
df['C'] = df.apply(lambda row: row['A'] + row['B'], axis=1)
apply_time = time.time() - start

# 方式2: 向量化 (更快)
start = time.time()
df['C_vectorized'] = df['A'] + df['B']
vectorized_time = time.time() - start

print(f"apply 耗时: {apply_time:.4f}秒")
print(f"向量化耗时: {vectorized_time:.4f}秒")
```

### 💾 内存优化

```python
# 读取大文件时的优化
def load_data_optimized(filepath):
    # 定义数据类型以减少内存
    dtype_dict = {
        'col1': 'int32',
        'col2': 'float32',
        'col3': 'category',  # 低基数字符串使用 category
    }
    
    # 只读取需要的列
    usecols = ['col1', 'col2', 'col3']
    
    # 读取时指定类型
    df = pd.read_csv(filepath, dtype=dtype_dict, usecols=usecols)
    
    return df

# 转换已加载数据的类型
def optimize_dataframe(df):
    for col in df.select_dtypes(include=['int64']).columns:
        if df[col].min() >= 0:
            df[col] = pd.to_numeric(df[col], downcast='unsigned')
        else:
            df[col] = pd.to_numeric(df[col], downcast='signed')
    
    for col in df.select_dtypes(include=['float64']).columns:
        df[col] = pd.to_numeric(df[col], downcast='float')
    
    return df
```

### 🔧 使用适当的数据结构

```python
# NumPy vs List 性能对比
import numpy as np

# NumPy 数组运算
np_arr = np.arange(1000000)
start = time.time()
result = np_arr * 2
print(f"NumPy 运算耗时: {time.time() - start:.6f}秒")

# Python 列表运算
py_list = list(range(1000000))
start = time.time()
result = [x * 2 for x in py_list]
print(f"List 运算耗时: {time.time() - start:.6f}秒")

# 何时使用什么
data_structure_guide = """
选择指南:
- 需要数值计算 → NumPy
- 需要表格数据分析 → Pandas
- 需要键值对查找 → Dictionary
- 需要去重 + 顺序 → set
- 需要FIFO → collections.deque
- 需要优先队列 → heapq
"""
```

### 🚀 使用并行处理

```python
from concurrent.futures import ProcessPoolExecutor, ThreadPoolExecutor
import multiprocessing

def cpu_intensive_task(data_chunk):
    """CPU密集型任务"""
    return sum([x ** 2 for x in data_chunk])

def parallel_process(data, n_workers=None):
    """并行处理数据"""
    if n_workers is None:
        n_workers = multiprocessing.cpu_count()
    
    # 将数据分块
    chunk_size = len(data) // n_workers
    chunks = [data[i:i + chunk_size] for i in range(0, len(data), chunk_size)]
    
    # 并行执行
    with ProcessPoolExecutor(max_workers=n_workers) as executor:
        results = list(executor.map(cpu_intensive_task, chunks))
    
    return sum(results)

# 使用示例
data = list(range(10000000))
result = parallel_process(data)
print(f"并行处理结果: {result}")
```

## 📚 参考资源

- [Pandas 官方文档](https://pandas.pydata.org/)
- [NumPy 官方文档](https://numpy.org/)
- [Matplotlib 官方文档](https://matplotlib.org/)
- [Seaborn 官方文档](https://seaborn.pydata.org/)

## 🔗 相关章节

- [数据结构](DataStructure.md)
- [数据中台](../Industry/DataAPI.md)

---

**声明**：本章节内容整理自官方文档和个人经验，仅供学习参考。
