
`Date` クラスは、現在の日付と時刻に関する情報（年、月、日、時、分、秒）を読み取り専用のプロパティとして提供します。

インスタンス生成時ではなく、プロパティにアクセスした時の情報が提供されます。

このクラスは、時刻に依存するアニメーションやイベントを構築する際に便利です。

## インスタンスの作成と取得方法

`Date` クラスは、アプリケーション内で**単一のインスタンス**として自動的に生成されるシングルトンクラスです。

以下のように、`Date()` と記述することで、いつでもそのインスタンスにアクセスできます。

```python
import citam_pydraw as cd

# `date = cd.Date()` という記述でインスタンスを取得
date = cd.Date()

# これで、`date.year` などのプロパティにアクセスできるようになる
print(date.year)
```

## 利用可能なプロパティ

`Date` クラスは、以下のプロパティを通じて現在の日付と時刻の情報を提供します。これらはすべて読み取り専用です。

### 日付に関するプロパティ
| name | type | 概要 |
|:------|:---|:-----|
| `date` | str | 現在の日付の `YYYY-MM-DD` 形式の文字列 |
| `year` | int | 現在の年 |
| `month` | int | 現在の月 |
| `day` | int | 現在の日 |

### 時刻に関するプロパティ
| name | type | 概要 |
|:------|:---|:-----|
| `hour` | int | 現在の時 |
| `minute` | int | 現在の分 |
| `second` | int | 現在の秒 |
| `milli_second` | float | 現在のミリ秒 |

## Sample

以下のコードは、`Date` クラスのプロパティを活用して、現在の時刻をキャンバスに表示する例です。

```python
import citam_pydraw as cd

# ウィンドウを作成
window = cd.Window(500, 500)

# Dateインスタンスを取得
date_instance = cd.Date()

# テキストオブジェクトを保持する変数
time_text = None

@cd.animation(isAnimated=True)
def update_time():
    global time_text
        
    # 現在の時刻情報を取得
    current_time_str = f"{date_instance.hour}:{date_instance.minute}:{date_instance.second}"
    
    # 新しいテキストを作成して表示
    time_text = cd.Text(current_time_str, 250, 250)
    time_text.font("Arial", 48).fill("black")

# ウィンドウを表示
window.show()
```
