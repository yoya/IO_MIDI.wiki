[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、プロパティとメソッドの一覧は [[機能|API]] にあります。

## クラス

| クラス | 役割 |
|---|---|
| `IO_MIDI` | 入口。チャンクの parse / build / dump |
| `IO_MIDI_GM` | GM の音色名の表 (`getProgramName()`) |
| `IO_MIDI_SysEx` | SysEx の中身を、先頭のバイト列でメーカーごとのクラスに振り分けて表示する |
| `IO_MIDI_SysEx_NSX39` | YAMAHA NSX-39 の SysEx の表示 (今あるのはこれだけ) |
| `IO_Bit` (別パッケージ) | バイト単位の読み書き |

`IO_MIDI_SysEx` は `IO/MIDI/SysEx/` にある `*.php` をすべて読み、各クラスの `SYSEX_PREFIX` と SysEx の先頭が一致したものに表示を任せます。

## データの持ち方

`parse()` の結果はプロパティに入ります。チャンクはどれも `type` (4 文字の ID)、`length`、`_offset` (ファイル先頭からの位置) を持ちます。

| プロパティ | 内容 |
|---|---|
| `header` | MThd。`header` キーの下に `Format`, `NumberOfTracks`, `DivisionFlag` (時間単位の最上位ビット), `Division` (残りの 15 ビット。通常は 4 分音符あたりのティック数) |
| `tracks` | MTrk の配列。それぞれ `track` キーの下にイベントの配列 |
| `xfinfo` | XFIH。`xfinfo` キーの下にメタイベントの配列 |
| `xfkaraoke` | XFKM。`xfkaraoke` キーの下にメタイベントの配列 |
| `unknown_chunks` | 知らない種類のチャンク。中身は `unknown` (バイト列)、直後のトラックの番号は `_trackIndex` |

## イベントのキー

どのイベントも `DeltaTime` (直前のイベントからのティック数) と `EventType` (ステータスの上位 4 ビット) を持ちます。
チャンネルのあるイベントは `MIDIChannel` (1〜16) も持ちます。

| EventType | 種類 | キー |
|---|---|---|
| 0x8 / 0x9 | Note Off / Note On | `NoteNumber`, `Velocity` |
| 0xA | ポリフォニック・アフタータッチ | `NoteNumber`, `Amount` |
| 0xB | コントロールチェンジ | `ControllerType` と、値は `LSB` (0, 1, 98, 100)、`MSB` (99, 101)、`Value` (それ以外) のどれか |
| 0xC | プログラムチェンジ | `ProgramNumber` (1〜128。データのバイト値 + 1) |
| 0xD | チャンネル・アフタータッチ | `Amount` |
| 0xE | ピッチベンド | `Value` (-8192〜8191。中央が 0) |
| 0xF (0xFF) | メタイベント | `MetaEventType`, `MetaEventData` (バイト列)。`MIDIChannel` は無い |
| 0xF (0xF0) | SysEx | `SystemEx` (0xF0 と長さの後ろのバイト列。ファイルにある終わりの 0xF7 も含む) |
| 0xF (0xF7) | SysEx の続き | `SystemExCont` |

`NoteNumber` と `ControllerType` はバイト値のままですが、`ProgramNumber` だけは 1 から数えます。

`_` で始まるキーは parse が付ける参考情報で、build では使いません。

| キー | 内容 |
|---|---|
| `_offset` | イベントの位置 (ファイル先頭から) |
| `_length` | イベントのバイト数 (デルタタイムを含む) |
| `_time` | トラックの先頭からのティック数 |

## parse の流れ

`parse()` は、4 バイト以上残っている間チャンクを読みます。チャンクの種類 (`MThd`, `MTrk`, `XFIH`, `XFKM`) ごとに中身を読み、
最後にチャンクの先頭から `length` 進んだ位置に移ります。中身の解釈が `length` とずれても、次のチャンクの位置はずれません
(ずれたときは `done:<読み終えた位置> next:<次の位置>` を標準エラーに出します)。

知らない種類のチャンクは、警告を標準エラーに出して中身をそのまま `unknown_chunks` に入れ、次のチャンクへ進みます。

トラックの中では、ステータスバイトが無い (0x80 未満の) ときは直前のチャンネルメッセージのステータスを使います (ランニングステータス)。
メタイベントと SysEx はランニングステータスになりません。その後にデータバイトが来たら、それより前のチャンネルメッセージのステータスで読みます (仕様では取り消されますが、引き継いで書くソフトがあるため)。

## build の流れ

`build()` は、`header`、(それぞれの前に、元その位置にあった知らないチャンクを置きながら) `tracks`、`xfinfo`、`xfkaraoke`、
残りの知らないチャンクの順に書きます。チャンクの長さは中身を書いてから求めます。

- ステータスは既定で毎回書きます。`build(array('runningstatus' => true))` では、直前と同じステータス (種類とチャンネルが同じ) のときに省きます (メタイベントと SysEx は省きません)。
- 配列をそのまま書くだけです。イベントを消したときの `DeltaTime` の繰り越しや、トラックを消したときの `NumberOfTracks` は、呼び出し側で直します。
- メタイベントと SysEx の長さは `MetaEventData` などの長さから求めます。

# 実装詳細

## 可変長の数値

デルタタイムや長さの可変長の数値 (7 ビットずつ、続きがあれば最上位ビットが 1) は `getVaribleLengthValue()` / `putVaribleLengthValue()` で読み書きします。
SMF の決まりどおり 4 バイト (0x0FFFFFFF) までで、`getVaribleLengthValue()` はそれより長いと、`putVaribleLengthValue()` は 0x0FFFFFFF を超える値で例外を投げます。
`putVaribleLengthValue()` は 0 以下の値を 0 として書きます。

## ダンプ

`dump()` は、ヘッダとトラックごとのイベントを 1 行ずつ表示します。

- `EventType`, `MetaEventType`, `ControllerType` には名前を付けます。
- `NoteNumber` には音名を付けます。オクターブは `NoteNumber / 12` の切り捨てなので、60 は `C5` です。
- `MetaEventData` は 16 進で表示し、歌詞 (0x05) は Shift_JIS から UTF-8 にした文字列、Cue Point (0x07) はそのままの文字列、拍子 (0x58) は `4/4` のような形を前に付けます。
- `SystemEx` は 16 進で表示し、`IO_MIDI_SysEx` で中身を表示します。
- `_` で始まるキーは `verbose` のときだけ表示します。
- `xfkaraoke` があれば `TRACK[karaoke]` として最後に表示します。`xfinfo` と `unknown_chunks` は表示しません。

## エラー

- 前にステータスの無いランニングステータス、0xF1〜0xF6 と 0xF8〜0xFE のステータスでは、parse が `Exception` を投げます。build も、知らない `EventType` や、`header` が無い (MThd の無いファイルを読んだ) ときは `Exception` を投げます。
- データが途中で切れているときは、IO_Bit が例外を投げます (IO_Bit 4 では `Exception` の子の `IO_Bit_Exception`)。
- XFIH と XFKM の中で 0xFF 以外のステータスがあると、メッセージを標準エラーに出し、そのチャンクの残りを読み飛ばします。
- サンプルは例外のメッセージを標準エラーに出し、終了コード 1 で終わります。

# 既知の制限

- `build()` は `NumberOfTracks` を数え直さない。`DeltaTime` の繰り越しもしない。
- `dump()` の小節の区切り (`measure`) は、小節の中の残り時間をトラックが変わっても持ち越すので、2 つ目以降のトラックでは区切りの位置が正しくない。
- `dump()` は `xfinfo` と知らないチャンクを表示しない。
- `dump()` のイベント名で、0xA が `Note Aftertouch Eventn`、0xD (チャンネル・アフタータッチ) が `Note Aftertouch Event` になっている。
- XFKM のメタイベントは 0x05, 0x07, 0x2F だけ読む。それ以外は標準エラーにメッセージを出し、長さとデータを読まずに次へ進むので、そのチャンクの残りの解釈がずれる。
- MThd が無いファイルも、エラーにせずに読む (`header` は null。`dump()` は HEADER を空で表示し、`build()` は `Exception` を投げる)。
- コントロールチェンジ 0 (Bank Select) と 1 (Modulation) の値は本当は MSB だが、`LSB` キーに入れる。キー名を変えると公開の形が変わるので、そのままにしている。
- 最後のチャンクの後ろに 4〜7 バイトの余りがあると、チャンクとして読もうとして例外になる。
- ライブラリが標準エラーにメッセージを書く (知らないチャンク、チャンクの長さのずれなど)。
- NSX-39 の SysEx は、VERSION_REQUEST / VERSION_RESPONSE / LYRIC_INPUT / COM_SLOT_INPUT / COM_DIRECT_INPUT だけ中身を表示する。
- サンプルの制限は [[サンプル一覧|Samples]] にあります。
