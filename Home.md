### citam_pydrawへようこそ！

citam_pydrawは、Pythonで簡単に図形や画像を表示できるライブラリです。

GUIアプリケーションにおけるウィンドウ作成、図形描画、マウスやキーボードでのイベント処理を簡単に実装することができます。

***
**すぐに始める**：

まずは[[クイックスタートガイド]]をご覧ください。インストールから、簡単なコード例ですぐに基本的な動作を体験できます。

**インストールガイド**：

最新版のインストールは[[Installation (v2.0~)]]をご覧ください。

***

# Documentation contents
## Users Guide
**citam_pydraw**を使う人向けのドキュメントです。

- [[OverView]]
- [[クイックスタートガイド]]
- **Installation**
  - [[Installation (v2.0~)]]
  - [[Installation (~v1.5.6)]]
  - [[学科推奨のPython環境構築]]
- **Reference**
  - Class
    - [[クラスリファレンスガイド]]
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
    - [[関数・メソッドガイド]]
    - 共通
      - [[color]]
      - [[getInfo]]
      - [[clear]]
      - [[stop(animation)]]
      - [[delete]]
    - Window
      - [[size]]
      - [[title]]
      - [[background]]
      - [[show(Window)]]
    - Figure
      - [[fill]]
      - [[noFill]]
      - [[outlineFill]]
      - [[noOutline]]
      - [[outlineWidth]]
      - [[outlineStyle]]
      - [[lineWeight]]
      - [[setRotationCenter]]
      - [[rotate]]
    - Text
      - [[font]]
      - [[fill]]
      - [[setRotationCenter]]
      - [[rotate]]
    - Image
      - [[changeAnchor]]
      - [[rotate]]
      - [[show(Image)]]
    - Music
      - [[play]]
      - [[stop(Music)]]
  - Variables
    - [[変数アクセスガイド]]
    - [[Mouse]]
    - [[Keyboard]]
    - [[Date & Time]]
  - Setting
    - Run & Events
      - [[イベントハンドリングガイド]]
      - [[@animation]]
      - [[@mouseMoved]]
      - [[@mouseDragged]]
      - [[@mousePressed]]
      - [[@mouseReleased]]
      - [[@keyPressed]]
      - [[@keyReleased]]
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
- **Error Handling**
  - [[エラーハンドリングガイド]]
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
- **よくある現象と対処法**
  - 準備中…
## Developers Guide
**citam_pydraw**の保守管理を行う人向けの、環境構築やコーディング規約などの開発ガイドを示しています。
- 概要
  - [[Target User]]
  - [[Why dev citam_pydraw?]]
  - [[主要な機能とアーキテクチャ]]
  - [[技術スタック]]
- 開発ガイド
  - ローカル開発環境
    - [[開発環境の構築手順]]
    - [[必須ライブラリ]]
    - [[推奨する拡張機能・ツール]]
  - ライブラリの構造
    - [[ディレクトリ構成]]
    - [[クラス・メソッド]]
    - [[公開モジュール]]
    - [[開発者用モジュール]]
  - コーディング規約
    - [[基本の整形]]
    - [[命名規則]]
    - [[コメントとドキュメンテーション]]
    - [[import規則]]
    - [[型ヒント]]
    - [[禁止事項]]
  - GitとGitHub運用
    - [[基本的な使い方]]
    - [[Issueによる変更管理]]
    - [[ブランチ運用ルール]]
    - [[コミットメッセージ規約]]
  - デプロイとリリース
    - [[Flitによるパッケージ管理]]
    - [[デプロイの手順]]
    - [[リリース前に確認すべきこと]]
    - [[バージョン管理ポリシー]]
    - [[Github Release]]
- 保守とトラブルシューティング
  - [[講義中のバグ報告]]
  - [[新しい機能の追加について]]
  - [[Pythonのバージョンアップ]]
  - [[依存ライブラリのバージョンアップ]]
- 既知の問題と将来の課題
  - [[パフォーマンスに関する考慮事項]]
  - [[既知のバグと未解決問題]]
  - [[技術的負債]]
  - [[将来的な機能拡張アイデア]]
- テスト戦略
  - [[テストコードと実行]]
  - [[テストの種類と範囲]]
- ドキュメントの管理
  - [[User Guide更新方針]]
  - [[Developer Guide更新方針]]
  - [[リリースノート作成方針]]
- 貢献
  - [[バグ報告のプロセス]]
  - [[機能追加の提案プロセス]]
  - [[これまでの保守管理責任者と連絡先]]

# Community
開発コミュニティはありません。
今野研究室もしくは知能メディア工学科の、先生もしくは院生が保守管理を行なっています。

開発者へのコンタクトは[[これまでの保守管理責任者と連絡先]]を参照してください。

発見したバグは[[バグ報告のプロセス]]を、機能追加の提案は[[機能追加の提案プロセス]]を参照の上、Issueからお願いします。

# Lisence
3-Clause BSD