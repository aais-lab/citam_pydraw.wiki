`colorMode`関数は、`color`関数で使用する色の指定方法を切り替えます。

## 使い方

```python
colorMode(colorMode) -> None
```

### 機能
- `color`関数で使用するカラーモードを設定します
- 対応しているカラーモードは`"RGB"`,`"HSV"`のどちらかです

### 引数
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| colorMode | str | 必須 | カラーモード（`"RGB"`,`"HSV"`） |  |
- `"RGB"`または`"HSV"`を指定します
- 大文字と小文字は区別されます

### 戻り値
なし

## Sample

### RGBモードに設定する

以下のコードは、`color`関数でRGB値を扱えるようにカラーモードを設定します。

```python
import citam_pydraw as cd

# カラーモードをRGBに設定
cd.colorMode("RGB")

# RGB値(255, 0, 0)を使って色を定義
red_color = cd.color(255, 0, 0)
print(red_color)
# -> #ff0000
```

### HSVモードに設定する

以下のコードは、`color`関数でHSV値を扱えるようにカラーモードを設定します。

```python
import citam_pydraw as cd

# カラーモードをHSVに設定
cd.colorMode("HSV")

# HSV値(66, 100, 100)を使って色を定義
vivid_blue = cd.color(66, 100, 100)
print(vivid_blue)
# -> #000aff
```

## 送出され得るエラー

`colorMode`関数は、以下の条件で **`ColorError`** を送出する可能性があります。

**`ColorError`**:
| エラー文 | 原因 | 対処法 |
| :----- | :----- | :----- |
| `HSB は対応しているカラーモードではありません。` | `"RGB"`または`"HSV"`以外の文字列が`colorMode`に指定された| 引数は必ず`"RGB"`または`"HSV"`のいずれかを指定してください |
