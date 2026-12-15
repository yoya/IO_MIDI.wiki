[[Home]] > [[サンプル一覧|Samples]]

# サンプル一覧

`sample/` にあるスクリプトです。composer で入れた場合は、プロジェクトのトップで `php vendor/yoya/io_midi/sample/<スクリプト>` として動かします (IO_Bit をカレントディレクトリの `vendor/autoload.php` から読みます)。
SMF を出力するものは、結果を標準出力に書くのでリダイレクトして使います。どれも、読めない SMF ではメッセージを標準エラーに出して終了コード 1 で終わります。

## 一覧

| スクリプト | 使い方 | 内容 |
|---|---|---|
| `mididump.php` | `-f <midi> [-h] [-v] [-m]` | 構造を表示する。`-h` 16 進ダンプ、`-v` `_offset` などの内部の値、`-m` 小節の区切り |
| `midiinfo.php` | `-f <midi>` | トラック・チャンネルごとの音色、ノート数、音域、ピッチベンド、使っているコントローラ |
| `midilyric.php` | `-f <midi> [-c] [-t] [-F]` | 歌詞 (メタイベント 0x05、XFKM を含む) を数える・表示する。`-c` 数、`-t` 歌詞と時刻、`-F` ファイル名 |
| `midiecho.php` | `-f <midi> [-r]` | 読んでそのまま作り直す。`-r` でランニングステータスを使う |
| `midigrep.php` | `-f <midi> [-r] {-c <ch,...> \| -C <ch,...>}` | `-c` のチャンネルだけ残す、または `-C` のチャンネルを消す (チャンネルのイベントだけ。`DeltaTime` は繰り越す) |
| `midireplace.php` | `-f <midi> [-r] -c <from>=<to>[,...]` | チャンネルを付け替える (例: `-c 1=15,2=16`) |
| `midiprogram.php` | `-f <midi> -p <0〜127>` | すべてのプログラムチェンジを指定した音色にする。`-p` はデータのバイト値 (0 が GM の Acoustic Piano)。省くと 0 |
| `midiprogramzero.php` | `-f <midi> -p <0〜127>` | `midiprogram.php` と同じ |
| `midivelocity.php` | `-f <midi> -v <velocity> [-c <ch>]` | Note On (Velocity > 0) のベロシティを変える。`-c` を省くと全チャンネル |
| `midimetadelete.php` | `-f <midi> [-t <type>]` | メタイベントを消す。`-t` で種類 (10 進) を指定 |
| `midisysexadd.php` | `-f <midi> -s <hex>[,<hex>...] [-o <n> \| -t <tick>]` | 最初のトラックに SysEx を挿入する。`-o` は n 番目のイベントの後 (既定は 0 番目の後)、`-t` はその時刻 |
| `midiformat.php` | `-f <midi> -v <0\|1>` | format を変換する |

## mididump.php

```
% php sample/mididump.php -f test.mid
HEADER:
  Format: 1
  NumberOfTracks: 2
  DivisionFlag: 0
  Division: 480
TRACK[0]:
  [0]: DeltaTime:0, EventType:15(Meta Event), MetaEventType:81(Set Tempo), MetaEventData:(07a120)
  [1]: DeltaTime:0, EventType:15(Meta Event), MetaEventType:88(Time Signature), MetaEventData:4/4(04021808)
  [2]: DeltaTime:0, EventType:15(Meta Event), MetaEventType:47(End of Track), MetaEventData:()
TRACK[1]:
  [0]: DeltaTime:0, EventType:12(Program Change), MIDIChannel:1, ProgramNumber:1,
  [1]: DeltaTime:0, EventType:11(Controller), MIDIChannel:1, ControllerType:7(MainVolume), Value:100,
  [2]: DeltaTime:0, EventType:12(Program Change), MIDIChannel:2, ProgramNumber:41,
  [3]: DeltaTime:0, EventType:15(Meta Event), MetaEventType:5(Lyric), MetaEventData:la(6c61)
  [4]: DeltaTime:0, EventType:9(Note On), MIDIChannel:1, NoteNumber:60(C5), Velocity:64,
  [5]: DeltaTime:0, EventType:9(Note On), MIDIChannel:2, NoteNumber:67(G5), Velocity:64,
  [6]: DeltaTime:480, EventType:8(Note Off), MIDIChannel:1, NoteNumber:60(C5), Velocity:0,
  [7]: DeltaTime:0, EventType:8(Note Off), MIDIChannel:2, NoteNumber:67(G5), Velocity:0,
  [8]: DeltaTime:0, EventType:15(Meta Event), MetaEventType:5(Lyric), MetaEventData:lu(6c75)
  [9]: DeltaTime:0, EventType:9(Note On), MIDIChannel:1, NoteNumber:64(E5), Velocity:64,
  [10]: DeltaTime:480, EventType:8(Note Off), MIDIChannel:1, NoteNumber:64(E5), Velocity:0,
  [11]: DeltaTime:0, EventType:15(Meta Event), MetaEventType:47(End of Track), MetaEventData:()
```

## midiinfo.php

```
% php sample/midiinfo.php -f test.mid
Header:
  NumberOfTracks: 2
  Division: 480
Tracks:
  Track[0]:
    Channels: 
  Track[1]:
    Channels: 1 2
      Channel[1]:
        Program: 1(Acoustic Piano)
        NoteOn/OffCount: 2  KeyRange: 60 <-> 64
        PitchBend: (none)
        ControllerType: 7
      Channel[2]:
        Program: 41(Violin)
        NoteOn/OffCount: 1  KeyRange: 67 <-> 67
        PitchBend: (none)
        ControllerType: 
```

Note On と Note Off の数が違うときは `NoteOnCount` と `NoteOffCount` を分けて表示します。強さ 0 の Note On は Note Off として数えます。MThd が無いファイルでは `Header: (none)` と表示します。

## midilyric.php

```
% php sample/midilyric.php -f test.mid -t
[3,dt:0,t:0]:la
[8,dt:480,t:480]:lu
```

`[イベントの番号,dt:前の歌詞からのティック数,t:先頭からのティック数]` の形です。歌詞は Shift_JIS から UTF-8 にして表示します。

## midiformat.php

- `-v 0`: format 1 → 0。全トラックのイベントを時刻順に 1 つのトラックにまとめます。同じ時刻のイベントはトラックの順、トラックの中の順に並べ、End of Track は最後に 1 つだけ置きます。
- `-v 1`: format 0 → 1。メタイベントと SysEx のコンダクタートラックと、チャンネルごとのトラック (チャンネル順) に分けます。どのトラックも、入力の最後の時刻に End of Track を置きます。入力は 1 トラックの format 0 だけです。分けた結果、デルタタイムが 0x0FFFFFFF を超えるトラックができるときは、エラーを標準エラーに出して終了コード 1 で終わります。
- 入力がすでにその format なら、警告を標準エラーに出し、入力をそのまま出力します。

```
% php sample/midiformat.php -f test.mid -v 0 > f0.mid
% php sample/midiformat.php -f f0.mid -v 1 > f1.mid
% php sample/mididump.php -f f1.mid | head -5
HEADER:
  Format: 1
  NumberOfTracks: 3
  DivisionFlag: 0
  Division: 480
```

## midisysexadd.php

```
% php sample/midisysexadd.php -f test.mid -s 43100000 -t 480 > sx.mid
% php sample/mididump.php -f sx.mid | sed -n 6,11p
TRACK[0]:
  [0]: DeltaTime:0, EventType:15(Meta Event), MetaEventType:81(Set Tempo), MetaEventData:(07a120)
  [1]: DeltaTime:0, EventType:15(Meta Event), MetaEventType:88(Time Signature), MetaEventData:4/4(04021808)
  [2]: DeltaTime:480, EventType:15(System Exclusive), SystemEx:(43100000)

  [3]: DeltaTime:0, EventType:15(Meta Event), MetaEventType:47(End of Track), MetaEventData:()
```

`-s` には 0xF0 の後ろのバイト列を 16 進で書きます (終わりの `f7` も必要なら含めます)。`-t` が End of Track より後ろなら、End of Track の手前に入れ、End of Track をその時刻に動かします。

## 制限

- `midimetadelete.php` は `-t` を省くと (または `-t 0` で)、End of Track を含むすべてのメタイベントを消す。
- `midivelocity.php` の使い方の表示は、`midiprogram.php` のもの (`-p <program_number>`) になっている。実際のオプションは `-v` と `-c`。
- `midiinfo.php` は、コントローラを使っていないチャンネルでも `ControllerType:` を空で表示する (`(none)` にならない)。
- `midisysexadd.php` は最初のトラックにしか挿入できない。
