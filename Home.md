Welcome to the pandas wiki!

![Pandas Dataframe](https://cdn-images-1.medium.com/max/1600/1*ZSehcrMtBWN7_qCWq_HiSg.png)

**Press shift + tab + tab to get Help in a Jupyter Notebook**

### Sample 10 rows from a pandas data frame

```python
df.sample(10) 
```

### Adding columns

#### Single Column
```python
df = pd.DataFrame({"A": [1,2,3],"B": [2,4,8]})

df["C"] = [1,2,3]
df.loc[:, "D"] = [1,2,3]
df = df.assign(E=[1,2,3])
df
```

#### Multiple Column With Repeated values
```python
new_cols = ["temp", "animal"]
new_vals = [13 , 'dogs']
# Map new columns as keys and new values as values
col_val_mapping = dict(zip(new_cols, new_vals))
# Unpack new column/new value pairs and assign them to the data frame
df = df.assign(**col_val_mapping)
```


### Removing columns

#### Single Column
```python
df = pd.DataFrame({"A": [1,2,3],"B": [2,4,8], "C": [5,4,8]})
df[df.columns.drop('B')]
```
#### Multiple Column
```python
df = pd.DataFrame({"A": [1,2,3],"B": [2,4,8], "C": [5,4,8]})
df.drop(['B', 'C'], axis=1)
```

### Selecting columns

#### Selecting columns of certain datatypes

```python
df = pd.DataFrame({'col1':[1,2,3,4,5], 'col2':list('abcab'),  'col3':list('ababb')})
object_columns = df.select_dtypes(include=['object']).columns
```

### Removing rows

#### Removing rows ending with certain index string

```python
df = pd.DataFrame([[1, 2], [4, 5], [7, 8]],
        index=['cobra', 'kingcobra', 'sidewinder'],
	columns=['max_speed', 'shield'])

df[~df.index.str.endswith('cobra')]
```

#### Removing rows starting with certain index string

```python
df = pd.DataFrame([[1, 2], [4, 5], [7, 8]],
        index=['cobra', 'cobraking', 'sidewinder'],
	columns=['max_speed', 'shield'])

df[~df.index.str.startswith('cobra')]
```

### Selecting rows

#### Selecting rows having missing values

```python
import numpy as np
df = pd.DataFrame({'col1':[1,2,3,4,np.NaN], 'col2':list('abcab'),  'col3':list('ababa')})
df[df.isnull().any(axis=1)]
```

#### Selecting rows containing a string pattern

```python
import numpy as np
df = pd.DataFrame({'col1':[1,2,3,4,np.NaN], 'col2':list('abcab'),  'col3':list('ababa')})
df[df.col2.str.contains('a')]
```

#### Creating categories from a series

```python
import pandas as pd
df = pd.DataFrame({'days': [168,180,174,190,170,185,179,181,175,169,182,177,180,171]})
df['range'] = pd.cut(s.days,3,labels=["Small","Medium","Large"])
```

### Pivoting Tables

#### Changing rows to columns

```python
df = pd.DataFrame({"A": [1,2,3],"B": [2,4,8], "C": [5,4,8]})
df.pivot_table(columns=df.index)
```

### Handling Timestamp columns

#### Converting string to datetime

```python
import pandas as pd
df = pd.DataFrame({'Date':['11/8/2011', '04/23/2008', '10/2/2019'],
                   'Event':['Music', 'Poetry', 'Theater'],
                   'Cost':[10000, 5000, 15000]})
df['Date']=df['Date'].apply(pd.to_datetime)
```

#### Converting datetime to string

```python
import pandas as pd
df = pd.DataFrame({'Date':['11/8/2011', '04/23/2008', '10/2/2019'],
                   'Event':['Music', 'Poetry', 'Theater'],
                   'Cost':[10000, 5000, 15000]})
df['Date']=df['Date'].apply(pd.to_datetime)
df['Date']=df['Date'].dt.strftime('%m-%d-%Y %H:%M:%S')
```