> [!IMPORTANT]
> 個人利用を目的に作成されたパッケージの為ポリグロットファイルを作成するほとんどの機能がまとめられています
>
> 対応しているファイル形式でもデータ構造によっては想定外の不具合で作成できない可能性があります


## 1. About
Flutterで**ポリグロットファイル**の作成を行う為に作成 ([polyGraphy](https://github.com/itc-s22020/Flutter-PolyGraphy/wiki))

より多くのプラットフォームに対応するためにDartのみでコードを構成

## 2. Usage
- カバーファイルとファイルを受取その2つの要素をもつポリグロットファイルを作成
- ファイルに含まれるデータ構造の抽出
- データ構造からファイルを構築
- png用のテーブル式[crc32](https://github.com/itc-s22020/Dart-Polyglot/blob/main/lib/crc32.dart) (巡回冗長検査アルゴリズム)
- jpeg用の[マーカーネーム識別](https://github.com/itc-s22020/Dart-Polyglot/blob/main/lib/jpeg/jpeg_marker_name.dart)

#### 詳細なパッケージの使用法は[Usage Page](https://github.com/itc-s22020/Dart-Polyglot/wiki/Usage)で確認できます。


## 3. Support
- ⭕ 対応済
- ❌ 対応予定

| 拡張子 | 対応 | 手法 |
| :-: | :-: | --- | 
| png | ⭕  |IDATチャンク内の末尾にデータを含める|
| jpeg| ⭕  |APP15マーカーにデータを含める|
| mp4 | ❌  | 未定 |
| mp3 | ❌ | 未定 |

## 4. Structure　
- ### lib
```
├── lib
:   ├── jpeg
    │   ├── jpeg_encode_segments.dart
    │   ├── jpeg_extract_segments.dart
    │   ├── jpeg_marker_name.dart
    │   └── jpeg_polyglot.dart
    ├── png
    |   ├── png_clean_chunks.dart
    |   ├── png_encode_chunks.dart
    |   ├── png_extract_chunks.dart
    :   └── png_polyglot.dart
```

- ### test
```
├── test
:   ├── res
    │   └── test.zip
    ├── jpeg
    │   ├── jpeg_encode_test.dart
    │   ├── jpeg_polyglot_test.dart
    │   ├── jpeg_segments_test.dart
    │   └── res
    │       ├── default.jpg
    │       └── polyglot_test.jpg
    ├── png
    │   ├── png_chunks_test.dart
    │   ├── png_clean_test.dart
    │   ├── png_polyglot_test.dart
    │   └── res
    │       ├── cleaned.png
    │       ├── default.png
    :       └── polyglot_test.png
```

> [ざっくり設計](https://github.com/itc-s22020/Dart-Polyglot/wiki/%E3%81%96%E3%81%A3%E3%81%8F%E3%82%8A%E8%A8%AD%E8%A8%88)