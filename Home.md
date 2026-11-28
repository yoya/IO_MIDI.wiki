# 紹介

IO_MIDI は、SMF (Standard MIDI File) を解釈・編集する PHP ライブラリです。
トラックのイベント列を配列に読み込み (parse)、ダンプし (dump)、配列から SMF を作り直し (build) ます。
YAMAHA の XF 拡張チャンク (XFIH, XFKM) も読み書きします。
バイト単位の読み書きに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

PHP 5.4 以降と IO_Bit (`~2.1 || ^4.0`) が必要です。歌詞を表示するとき (`dump()` と `midilyric.php`) は mbstring 拡張を使います。

```
% composer require yoya/io_midi
```

composer を使わない場合は、IO_MIDI と IO_Bit の `IO` を PHP の include_path に置きます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_MIDI.git
% cp -r IO_Bit/IO IO_MIDI/IO <PHP_INCLUDE_DIR>/.
```

`IO/MIDI.php` は、カレントディレクトリに `vendor/autoload.php` があればそれを読み、無ければ include_path から `IO/Bit.php` を読みます。

## できること

- SMF のヘッダ (MThd) とトラック (MTrk) を読み、イベントを配列にする。ランニングステータスは展開する
- Note On/Off、コントロールチェンジ、プログラムチェンジ、ピッチベンド、アフタータッチ、メタイベント、SysEx
- XF の XFIH (情報) と XFKM (カラオケ) チャンク
- 知らない種類のチャンクは読み飛ばし、build で元の位置に書き戻す
- 配列を書き換えて SMF を作り直す。何も変えなければ元と同じバイト列になる。ランニングステータスを使って書くこともできる
- 構造のダンプ (16 進ダンプ、小節の区切りつき)、GM の音色名、YAMAHA NSX-39 (ポケット・ミク) の SysEx の表示
- チャンネルの抜き出し、音色・ベロシティの変更、format 0 と 1 の変換などのサンプル

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_MIDI/wiki/Design) | クラスの構成、header / tracks とイベントの配列のキー、parse / build の流れ、エラー時の挙動、既知の制限 |
| [利用方](https://github.com/yoya/IO_MIDI/wiki/Usage) | 読む・ダンプする・書き換えて書き戻す・イベントを消す・新しく作るコード例 |
| [機能](https://github.com/yoya/IO_MIDI/wiki/API) | クラスごとのプロパティとメソッドの一覧 |
| [サンプル一覧](https://github.com/yoya/IO_MIDI/wiki/Samples) | `sample/` のスクリプトの使い方 |
| [SMF 形式](https://github.com/yoya/IO_MIDI/wiki/Format) | SMF の構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_SMAF](https://github.com/yoya/IO_SMAF/wiki) | 携帯電話の着信メロディに使われた形式 |
| [IO_MFi](https://github.com/yoya/IO_MFi/wiki) | 携帯電話の着信メロディに使われた形式 |
| [IO_SoundFont](https://github.com/yoya/IO_SoundFont/wiki) | MIDI の音色 (波形と鳴らし方) を収める形式 |

ほかの音声の形式: [IO_WAV](https://github.com/yoya/IO_WAV/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php -d include_path=.:../IO_Bit tests/run.php
```

IO_Bit は `vendor/` (composer install した場合) か include_path から読みます。失敗すると終了コード 1 を返します。
