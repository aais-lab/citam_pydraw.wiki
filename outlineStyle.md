
`outlineStyle()` メソッドは、`Arc`クラスの輪郭線の描画スタイルを変更するために使用されます。

これにより、円弧、弦、または扇形を描画することができます。

## 使い方

```python
arc.outlineStyle(style: str) # -> 'Arc'
```

**機能**: 円弧の描画スタイルを指定した値に変更します。

**引数**:
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| style | str | 必須 | 円弧の枠線スタイル（`pieslice`,`arc`,`chord`） | |

- `style`: 以下のいずれかの文字列を指定します。
    - `"pieslice"`: 扇形を描画します。
    - `"arc"`: 円弧のみを描画します。
    - `"chord"`: 円弧と弦（両端を結ぶ直線）を描画します。

**戻り値**: 変更が適用された `Arc` オブジェクト自身。これにより、メソッドチェーンが可能になります。

## エラーについて

`outlineStyle()` メソッドは、以下の条件で `ShapeError` を送出する可能性があります。

**`ShapeError`**:
| エラー | 原因 | 対処法 |
| :----- | :----- | :----- |
| `Arc は使用可能な外枠線のスタイルではありません。` | `style` 引数に、許可されていないスタイルが指定された場合に発生します。 | スタイルには `"pieslice"`、`"arc"`、または `"chord"` のいずれかを指定してください。 |

## Sample
***
### oulineStyleが`pieslice`
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)
arc.outlineWidth(3)
arc.outlineFill("red")
arc.outlineStyle("pieslice")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-08 17 48 57" src="https://github.com/user-attachments/assets/afdbd189-f5f2-4cae-9b71-af645fe1a7f3" />

***
### oulineStyleが`arc`
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)
arc.outlineWidth(3)
arc.outlineFill("red")
arc.outlineStyle("arc")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-08 17 49 31" src="https://github.com/user-attachments/assets/4983cefd-eb5a-4db1-a6f3-def6bf5fadb9" />

***
### oulineStyleが`chord`
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Arcクラス")

arc = cd.Arc(90, 90, 100, 120, 0, 90)
arc.outlineWidth(3)
arc.outlineFill("red")
arc.outlineStyle("chord")

window.show()
```

<img width="312" height="340" alt="スクリーンショット 2025-09-08 17 50 06" src="https://github.com/user-attachments/assets/9eb6f3e6-4ab7-4808-842f-8d09fcaeb03d" />