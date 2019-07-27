Welcome to the pandas wiki!

![Pandas Dataframe](https://cdn-images-1.medium.com/max/1600/1*ZSehcrMtBWN7_qCWq_HiSg.png)

**Press shift + tab + tab to get Help in a Jupyter Notebook**

**df.sample(10)** #Get Sample of 10 rows from pandas data frame

### Adding columns
```
df = pd.DataFrame({"A": [1,2,3],
                   "B": [2,4,8]})

df["C"] = [1,2,3]
df.loc[:, "D"] = [1,2,3]
df = df.assign(E=[1,2,3])
df
```