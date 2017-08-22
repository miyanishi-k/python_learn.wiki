
## DataFrameを一定時間ごとに区切る
時系列のカラムをindexにして、
```
# click_dateカラムをindexにする
sample["click_date"] = pd.to_datetime(sample["click_date"])
sample = sample.set_index("click_date")
```
pd.TimeGrouperで間隔を指定してgroupbyする
```
# 10分毎に区切る
sample.groupby(pd.TimeGrouper(freq="10min")).count()
```

## DataFrameのカラム表示の上限文字数ー変更
### カラムに表示する文字数上限設定
```
pd.set_option("display.max_colwidth", 120)
```
### 行数の上限設定
```
pd.set_option("display.max_rows", 120)
```

http://uyamazak.hatenablog.com/entry/2016/09/29/163534