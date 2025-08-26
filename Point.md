**Point**は、任意の座標位置に任意の大きさの点を描画するクラスです。


## 初期設定（コンストラクタ）
新しく**Point**クラスのインスタンスを生成し、任意の点を描画します。

**Syntax**:
```python
point = Point(x, y, size) #  -> Pointインスタンス
```
**戻り値**：新しく作成されたPointインスタンス

**引数**：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| x | int, float | 必須 | 点を描画したいx座標 |  |
| y | int, float | 必須 | 点を描画したいy座標 |  |
| size | int, float | 必須 | 点の大きさ |  |

## 関数（メソッド）
***
### fill
すでに宣言されたPointインスタンスの塗りつぶし色を変更します。

`fill`メソッドを使用しない場合、塗りつぶし色は`Black(#000000)`です。

Syntax:
```python
point.fill(color) # -> 変更されたPointインスタンス
```
戻り値：変更されたPointインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| color | str | 必須 | 塗りつぶしの色 | |

Note:

塗りつぶしの色として使用できるのは色名(white,redなど)、カラーコード(#FFFFFF,#000000など)、[[color]]関数です。

使用可能な色名は[[availableColors]]関数で確認できます。

***
### noFill
すでに宣言されたPointインスタンスの塗りつぶしの色を取り消します。

Syntax:
```python
point.noFill() # -> 変更されたPointインスタンス
```
戻り値：変更されたPointインスタンス

引数：なし

Note：

塗りつぶしの色を取り消した場合、デフォルトの`Black(#0000000)`ではなく、**色なし**となり透明化されたのと同じ状態になります。
色の変更には`fill`メソッドを使用してください。

また、`noFill`メソッドはPointインスタンスの削除は行わないため、図形を削除する目的の場合は`delete`メソッドを利用してください。

***
### changeBasePoint
すでに宣言されたPointインスタンスの回転の中心点となる座標を変更します。

`changeBasePoint`メソッドを利用しない場合、回転の中心点は画面上の左上隅`x:0, y:0`となります。

Syntax:
```python
point.changeBasePoint(base_x, base_y) # -> 変更されたPointインスタンス
```
戻り値：変更されたPointインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| base_x | int, float | 必須 | 回転の中心に設定する座標点のx座標 | |
| base_y | int, float | 必須 | 回転の中心に設定する座標点のy座標 | |

***
### rotate

すでに宣言されたPointインスタンスを、初期値である画面上の左上隅`x:0, y:0`もしくは`changeBasePoint`メソッドで設定された座標点を中心として、`rotate`メソッドで指定した角度を内角とみなして回転させます。

Syntax:
```python
point.rotate(angle) # -> 変更されたPointインスタンス
```
戻り値：変更されたPointインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| angle | int | 必須 | 回転の内角 | |

Note:

`angle`は正の値で指定された場合に時計回り、負の値の場合は反時計回りとなります。

また、内角の指定は整数かつ度数法で行なってください。実数及び弧度法での指定には対応していません。

***
### delete

すでに宣言されたPointインスタンスを削除します。

Syntax:
```python
point.delete() # -> None
```
戻り値：なし

引数：なし

Note:

非表示ではなくインスタンスを削除するため、再描画が必要な場合は再度Pointインスタンスを作成する必要があります。

また、`delete`メソッドを使用した後は、削除したインスタンスに対して他のメソッドを使用することはできません。

***
### getInfo

呼び出されたPointインスタンスに設定されている情報を出力します。

Syntax:
```python
point.getInfo() # -> Pointインスタンスに設定されている情報(dict)
```
戻り値：Pointインスタンスに設定されている情報(dict)

引数：なし
