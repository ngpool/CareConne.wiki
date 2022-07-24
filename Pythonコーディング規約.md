
# 目的
本コーディング規約はCareConneプロジェクトにおける開発時に適用されます。  
コーディング規約を用いて一貫性を保つことで、ソフトウェア全体の「保守性」と「品質」を高めます。  

本コーディング規約はPythonの標準コーディング規約「[PEP8](https://pep8-ja.readthedocs.io/ja/latest/)」に基づいたごく基本的な項目に限って記述しています。  
新しく出てきた不明点があれば、随時更新されます。

***
 
# 1行79文字
* コード部分は半角で79文字以内に制限します。
* 例外として、エラーメッセージやURLなどの長い文字列を無理に分割して79文字以内に収める必要はありません。

***

# インデント
* インデントは半角スペース4つで統一します。タブではなくスペースを使用します。

***

# 空行
* インデントがない（=トップレベル、グローバルな位置）ところに書くクラスや関数に関しては2行分の空行を入れます。  
・モジュールをインポートしたら2行開けます。  
・グローバル変数の間も2行開けます。  
・クラス定義の間も2行開けます。  
・グローバルな位置にある関数定義は2行開けます。  
* クラス内部に追加する関数などは1行ずつ空行を加えます。
```Python
import os


GLOBAL_VAL_NAME = "example"


def sample_func_1():
    pass


def sample_func_2():
    pass


class SampleClass():
    pass


class SampleClass2():

    def __init__(self):
        pass

    def sample_func_1(self):
        pass
```

***

# スペース
* 変数や辞書、関数定義などカンマなどの区切りのあとはスペースを入れます。
* 引数に値を入れる時はイコールの間にスペースは不要です。
```Python
x=y
⇓
x = y

dict = {'1':'Python','2':'PHP'}
⇓
dict = {'1': 'Python', '2': 'PHP'}

def example(x,y,z):
    pass
⇓
def example(x, y, z):
    pass

def example2(x, y, z, name = 'Python'):
    pass
⇓
def example2(x, y, z, name='Python'):
    pass
```
* イコールの位置を合わせるために、スペースを入れたりはしないようにします。
```Python
x    = 100
abc  = 200
⇓
x = 100
abc = 200
```

***

# クォーテーション
* 通常はシングル（''）で、中に代入などをするような処理がある時にダブル（""）を使用します。

***

# 命名規則
## 定数名
* すべて大文字で、単語をアンダースコアで区切ります。  
```Python
GLOBAL_LANGUAGE = 'Python'
```
## クラス定義
* 先頭を大文字で、パスカルケースで記載します。  
```Python
class CurrentUserItem():
```
## 関数名、変数名
* 小文字のみで、単語間をアンダースコアで区切りスネークケースにします。  
```Python
def with_underscores():   
    user_message = 'Hello!'
```
## モジュール名
* すべて小文字で表現します。読みやすくなるのであればアンダースコアを使用しても問題ありません。  
```Python
import tkinter as tk
```

***

# インポートの書き方
* 各モジュールはモジュール毎に行を分けて書きます。
* 同一モジュール内での複数のインポートであればカンマ区切りにしても問題はありません。
```Python
# import os, sys といったように、1行にまとめるべきではありません。
import os
import sys

# from datetime import datetime
# from datetime import date
# 以下のようにまとめるのはOKです。
from datetime import datetime, date
```
