[[Home]] > [[機能|API]]

# 機能

クラスごとのプロパティとメソッドの一覧です。配列のキーは [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## IO_MIDI

| メソッド | 内容 |
|---|---|
| `parse($mididata)` | SMF のデータを読み、プロパティに入れる。不正なステータスなどでは `Exception` |
| `build($opts = array())` | プロパティから SMF のデータを作って返す。`$opts['runningstatus']` が真ならランニングステータスを使う |
| `dump($opts = array())` | 構造を表示する。`$opts` のキーは `hexdump` (16 進ダンプ)、`verbose` (`_` で始まるキーも)、`measure` (小節の区切り) |
| `getVaribleLengthValue($reader)` | 可変長の数値を `IO_Bit` から読む (4 バイトを超えると例外) |
| `putVaribleLengthValue($writer, $value)` | 可変長の数値を `IO_Bit` に書く (0 以下は 0。0x0FFFFFFF を超えると例外) |

| プロパティ | 内容 |
|---|---|
| `header` | MThd のチャンク ([設計](https://github.com/yoya/IO_MIDI/wiki/Design) の「データの持ち方」) |
| `tracks` | MTrk のチャンクの配列 |
| `xfinfo` / `xfkaraoke` | XFIH / XFKM のチャンク (無ければ `null`) |
| `unknown_chunks` | 知らない種類のチャンクの配列 |
| `event_name` / `meta_event_name` / `controller_type_name` | ダンプで使う名前の表 (`EventType` / `MetaEventType` / `ControllerType` → 名前) |

`_parseChunk()` や `_buildChunkTrack()` など `_` で始まるメソッドは、`parse()` と `build()` の中で使うものです。

## IO_MIDI_GM

`require_once 'IO/MIDI/GM.php';` で読みます (`IO/MIDI.php` は読みません)。

| メソッド | 内容 |
|---|---|
| `IO_MIDI_GM::getProgramName($program)` | GM の音色名。`$program` は 1〜128 (`ProgramNumber` と同じ)。範囲外は `Unknown` |

## IO_MIDI_SysEx

| メソッド | 内容 |
|---|---|
| `dumpPayload($payload, $opts = array())` | SysEx の中身 (`SystemEx` の値) を、先頭が `SYSEX_PREFIX` と一致するメーカーのクラスで表示する。一致するものが無ければ何も表示しない |

## IO_MIDI_SysEx_NSX39

| 定数・メソッド | 内容 |
|---|---|
| `SYSEX_PREFIX` | `"\x43\x79\x09\x11"` (YAMAHA NSX-39) |
| `dumpPayload($payload, $opts = array())` | `SYSEX_PREFIX` の後ろを表示する。種類 (先頭のバイト) の名前と、VERSION_RESPONSE のバージョン、LYRIC_INPUT の歌詞 (かな)、COM_SLOT_INPUT / COM_DIRECT_INPUT のコマンド |
| `getCommandName($command_data)` | 4 バイトのコマンドの名前 (`NOTEON`, `VOL_SET` など)。見つからなければ `Unknown` |
