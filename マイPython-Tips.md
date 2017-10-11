
## DataFrameを一定時間ごとに区切る
時系列のカラムをindexにして、
```Python
# click_dateカラムをindexにする
sample["click_date"] = pd.to_datetime(sample["click_date"])
sample = sample.set_index("click_date")
```
pd.TimeGrouperで間隔を指定してgroupbyする
```Python
# 10分毎に区切る
sample.groupby(pd.TimeGrouper(freq="10min")).count()
```

## DataFrameのカラム表示の上限文字数ー変更
### カラムに表示する文字数上限設定
```Python
pd.set_option("display.max_colwidth", 120)
```
### 行数の上限設定
```Python
pd.set_option("display.max_rows", 120)
```
### カラム数の上限設定
```Python
pd.set_option("display.max_columns", 120)
```
### 表示オプションの確認
```Python
dir(pd.options.display)
```
```
['chop_threshold',
 'colheader_justify',
 'column_space',
 'date_dayfirst',
 'date_yearfirst',
 'encoding',
 'expand_frame_repr',
 'float_format',
 'height',
 'html',
 'large_repr',
 'latex',
 'line_width',
 'max_categories',
 'max_columns',
 'max_colwidth',
 'max_info_columns',
 'max_info_rows',
 'max_rows',
 'max_seq_items',
 'memory_usage',
 'mpl_style',
 'multi_sparse',
 'notebook_repr_html',
 'pprint_nest_depth',
 'precision',
 'show_dimensions',
 'unicode',
 'width']
```


http://uyamazak.hatenablog.com/entry/2016/09/29/163534

## pipで入れたパッケージの情報、場所とか確認する
```Python
pip show [パッケージ名]
```

## 進捗を表示する
tqdmというライブラリ
```Python
pip install tqdm
```
でインスコ
イテレーターをtqdmで囲むだけ
```Python
from tqdm import tqdm

def main():
    for i in tqdm(range(100)):
        time.sleep(0.02)
```

http://wonderwall.hatenablog.com/entry/2017/07/23/222856

## Jupyterにkernel追加する
Pythonの仮想環境の中で下のコマンドを実行
```Python
jupyter kernelspec install-self --user
```

## ProphetインストールしてimportするときのRuntimeError
下のようなエラーが出た時
```
RuntimeError: Python is not installed as a framework. The Mac OS X backend will not be able to function correctly if Python is not installed as a framework. See
the Python documentation for more information on installing Python as a framework on Mac OS X. Please either reinstall Python as a framework, or try one of the
other backends. If you are using (Ana)Conda please install python.app and replace the use of 'python' with 'pythonw'. See 'Working with Matplotlib on OSX' in
the Matplotlib FAQ for more information.
```
matplotlibrcのbackendを変更する。

matplotlibrcの場所
`python -c "import matplotlib;print(matplotlib.matplotlib_fname())"`

の38行目の  
`backend : macosx`  
を  
`backend : Tkagg`  
に

[参考](https://qiita.com/Kodaira_/items/1a3b801c7a5a41c9ce49)
