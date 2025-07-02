### citam_pydrawへようこそ！

citam_pydrawは、Pythonで簡単に図形や画像を表示できるライブラリです。

GUIアプリケーションにおけるウィンドウ作成、図形描画、マウスやキーボードでのイベント処理を簡単に実装することができます。

***
**すぐに始める**：

まずは[[クイックスタートガイド]]をご覧ください。インストールから、簡単なコード例ですぐに基本的な動作を体験できます。

**インストールガイド**：

最新版のインストールは[[Installation (v2.0~)]]をご覧ください。

***

## Documentation contents
### Users Guide
citam_pydrawを使う人向けのドキュメントです。

- [[OverView]]
- [[クイックスタートガイド]]
- **Installation**
  - [[Installation (v2.0~)]]
  - [[Installation (~v1.5.6)]]
- **Reference**
  - Class
    - [[Window]]
    - [[Point]]
    - [[Line]]
    - [[Triangle]]
    - [[Rectangle]]
    - [[Quad]]
    - [[Ellipse]]
    - [[Arc]]
    - [[Text]]
    - [[Image]]
    - [[Music]]
  - Function & Method
    - 共通
      - [[color]]
      - [[getInfo]]
      - [[clear]]
      - [[stop]]
    - Window
      - [[size]]
      - [[title]]
      - [[background]]
    - Figure
      - [[fill]]
      - [[noFill]]
      - [[outlineFill]]
      - [[noOutline]]
      - [[outlineWidth]]
      - [[outlineStyle]]
      - [[lineWeight]]
      - [[changeBasePoint]]
      - [[rotate]]
      - [[delete]]
    - Text
      - [[font]]
      - [[fill]]
      - [[changeBasePoint]]
      - [[rotate]]
      - [[delete]]
    - Image
      - [[changeAncker]]
      - [[rotate]]
      - [[show]]
      - [[delete]]
    - Music
      - [[play]]
      - [[stop]]
  - Variables
    - [[Mouse]]
    - [[Keyboard]]
    - [[Date & Time]]
  - Setting
    - Run & Events
      - [[@animation]]
      - [[@mouseMoves]]
      - [[@mouseDragged]]
      - [[@mousePress]]
      - [[@mouseRelease]]
      - [[@keyPress]]
      - [[@keyRelease]]
    - Setting Change
      - [[animationSpeed]]
      - [[windowMaxSize]]
        - [[MAX_WIDTH]]
        - [[MAX_HEIGHT]]
      - [[colorMode]]
        - [[COLOR_MODE]]
    - Chack Available
      - [[availableColors]]
      - [[availableFonts]]
  - Error Handling
    - [[ColorError]]
    - [[ShapeError]]
    - [[FontError]]
    - [[ColorError]]
    - [[FileTypeError]]
    - [[BackgroundException]]
    - [[NotFoundFunction]]
    - [[LoadingException]]
    - [[EnvironmentException]]
    - [[ProcessingIsLaggy]]