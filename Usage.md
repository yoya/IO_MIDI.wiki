[[Home]] > [[利用方|Usage]]

# 利用方

配列のキーは [[設計|Design]]、メソッドの一覧は [[機能|API]]、コマンドで使うスクリプトは [[サンプル一覧|Samples]] にあります。

例の `test.mid` は、format 1、2 トラック (テンポと拍子のトラックと、チャンネル 1・2 の音と歌詞のトラック) の SMF です。
composer で入れた場合は `require_once 'IO/MIDI.php';` の代わりに `require 'vendor/autoload.php';` と書きます。

## 読む

ヘッダ、音色、Note On の時刻を表示する例です。

```php
require_once 'IO/MIDI.php';
require_once 'IO/MIDI/GM.php';

$midi = new IO_MIDI();
$midi->parse(file_get_contents('test.mid'));

$h = $midi->header['header'];
echo "Format:{$h['Format']} Tracks:{$h['NumberOfTracks']} Division:{$h['Division']}\n";
foreach ($midi->tracks as $i => $track) {
    foreach ($track['track'] as $event) {
        if ($event['EventType'] === 0xC) {   // Program Change
            printf("track %d ch %d: %s\n", $i, $event['MIDIChannel'],
                   IO_MIDI_GM::getProgramName($event['ProgramNumber']));
        }
        if (($event['EventType'] === 0x9) && ($event['Velocity'] > 0)) {  // Note On
            printf("  t=%d ch=%d note=%d\n", $event['_time'], $event['MIDIChannel'], $event['NoteNumber']);
        }
    }
}
```

```
Format:1 Tracks:2 Division:480
track 1 ch 1: Acoustic Piano
track 1 ch 2: Violin
  t=0 ch=1 note=60
  t=0 ch=2 note=67
  t=480 ch=1 note=64
```

Velocity が 0 の Note On は Note Off の意味なので、音の数を数えるときは除きます。

## ダンプする

```php
$midi->dump();                                  // mididump.php と同じ表示
$midi->dump(array('hexdump' => true));          // 16 進ダンプも表示
$midi->dump(array('verbose' => true));          // _offset, _length, _time も表示
$midi->dump(array('measure' => true));          // 小節の区切りも表示
```

表示の例は [[サンプル一覧|Samples]] の mididump.php にあります。

## 書き換えて書き戻す

音を 1 オクターブ上げる例です。配列を参照 (`&`) で回して書き換え、`build()` で SMF にします。

```php
$midi = new IO_MIDI();
$midi->parse(file_get_contents('test.mid'));
foreach ($midi->tracks as &$track) {
    foreach ($track['track'] as &$event) {
        if (isset($event['NoteNumber']) && ($event['MIDIChannel'] !== 10)) {
            $event['NoteNumber'] += 12;    // ドラムの ch 10 は除く
        }
    }
}
unset($track, $event);
file_put_contents('up.mid', $midi->build());
```

何も書き換えずに `build()` すると、元と同じバイト列になります (ステータスを省いていないファイルの場合)。
ステータスを省いて書くには `build(array('runningstatus' => true))` とします。

## イベントを消す

`build()` は配列をそのまま書くので、イベントを消すときは、その `DeltaTime` を次のイベントに足します。歌詞 (メタイベント 0x05) を消す例です。

```php
$midi = new IO_MIDI();
$midi->parse(file_get_contents('test.mid'));
foreach ($midi->tracks as $i => $track) {
    $events = array();
    $carry = 0;
    foreach ($track['track'] as $event) {
        if (isset($event['MetaEventType']) && ($event['MetaEventType'] === 0x05)) {
            $carry += $event['DeltaTime'];
            continue;
        }
        $event['DeltaTime'] += $carry;
        $carry = 0;
        $events []= $event;
    }
    $midi->tracks[$i]['track'] = $events;
}
file_put_contents('nolyric.mid', $midi->build());
```

トラックを消したときは `$midi->header['header']['NumberOfTracks']` も直します。

## 新しく作る

チャンクの配列には `type` が要ります。`_` で始まるキーは要りません。

```php
$midi = new IO_MIDI();
$midi->header = array('type' => 'MThd',
    'header' => array('Format' => 0, 'NumberOfTracks' => 1, 'DivisionFlag' => 0, 'Division' => 480));
$events = array(
    array('DeltaTime' => 0,   'EventType' => 0xC, 'MIDIChannel' => 1, 'ProgramNumber' => 1),
    array('DeltaTime' => 0,   'EventType' => 0x9, 'MIDIChannel' => 1, 'NoteNumber' => 60, 'Velocity' => 100),
    array('DeltaTime' => 480, 'EventType' => 0x8, 'MIDIChannel' => 1, 'NoteNumber' => 60, 'Velocity' => 0),
    array('DeltaTime' => 0,   'EventType' => 0xF, 'MetaEventType' => 0x2F, 'MetaEventData' => ''),
);
$midi->tracks = array(array('type' => 'MTrk', 'track' => $events));
file_put_contents('new.mid', $midi->build());
```

```
% xxd new.mid
00000000: 4d54 6864 0000 0006 0000 0001 01e0 4d54  MThd..........MT
00000010: 726b 0000 0010 00c0 0000 903c 6483 6080  rk.........<d.`.
00000020: 3c00 00ff 2f00                           <.../.
```

最後の End of Track (メタイベント 0x2F) は自動では付かないので、自分で入れます。
