[[HOME]]

**※近日中に修正予定**

NakloidはNakloid.iniをいじることでパラメータを設定することができます．ちょっとややこしいので，[[HOME]]で配布しているGUI版（という名のNakloid.iniエディター）がオヌヌメです．ちなみにNakloid.iniはその名の通り[INIファイル](http://ja.wikipedia.org/wiki/INI%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB)なので，セミコロンでのコメントアウト等が有効です．参考設定は[こちら](https://github.com/acknak/Nakloid/blob/master/Nakloid.ini)．

## 入力

### 入力モード（General::score_mode）

楽譜（入力）形式を指定します．モードは下記の通り．

* Nakloid Score Fileモード（nak）

入力がNakloid対応の楽譜ファイル（JSONファイル）の場合はこれを指定します．といっても「なんのこっちゃ」でしょうから，一度，後述の設定で.nak形式の楽譜データを出力してみて下さい．単純なJSONファイルです．

* UTAU Sequence Textモード（ust）

入力がUTAU Sequence Text（USTファイル）の場合はこれを指定します．対応するパラメータはTempo，VoiceDir，OutFile，Length，Lyric，NoteNum，PreUtterance，VoiceOverlap，Intensityの9つのみ．Nakloidを合成する際の手順としては，UTAUエディタでパラメータを打ち込んでUSTファイルに保存，それをテキストエディタで編集して微調整する，というのがオヌヌメです．

* Standard Midi Fileモード（smf）

入力がMIDI，いわゆるStandard MIDI File（SMFファイル）の場合はこれを指定します．この場合，歌詞はテキストファイルで別指定します．上でUSTファイル入力を勧めていますが，作者自身はsmfモードで合成しています．

### 入力ファイル（General::path_○○○）

score_modeでnakを指定した場合はpath_nakに，score_modeでustを指定した場合はpath_ustに，score_modeでsmfを指定した場合はpaht_smfに，入力ファイルを指定します．いわゆる楽譜情報です．

### 歌詞ファイル（General::path_lyric）

score_modeでsmfを指定した場合，使用する歌詞情報（テキストファイル）を指定します．文字コードはShift-JISです．

### 歌声DB（General::singer）

使用する音声DB（ディレクトリ名）を指定します．voiceディレクトリ内にUTAUの音声ライブラリを設置してください．WAVファイル，FRQファイル，oto.iniは必須です．

### prefixmap（Nakloid::path_prefix_map）

prefixmapを指定します．UTAUで使うアレです．詳細はググっていただければ．

### トラック番号（General::track）

score_modeでsmfを指定した場合，入力（path_smf）で使用するトラックを指定します．

## 出力

### 出力ファイル（General::path_song）

合成した音声を出力する際のファイル名を指定します．ファイル形式はwavのみです．

### マージン（General::margin）

合成音声を出力する際，ここで指定した無音区間を先頭に設けます．単位はミリ秒です．

### .nak形式の楽譜データを出力（Nakloid::path_output_nak）

入力モードがustまたはsmfだった場合，ここで指定したパスに.nak形式の楽譜情報を出力します．データの拡張性を考慮して，JSONを採用しています．

## ピッチリスト

### 入力にピッチリストを使用（General::path_pitches）

入力にピッチリスト（.pitもしくは.lf0）を使用します．

### 入力モード（General::pitch_mode）

ピッチリスト（入力）の形式を指定します．モードは下記の通り．

* Nakloid Pitches Fileモード（pit）

.pitファイルはfloatをバイト列にシリアライズしただけのものです．「ピッチリストを出力」を指定していると吐き出されるアレ．

* Sinsy Pitches Fileモード（lf0）

Sinsy使用時に出力されるピッチリストです．モード名は適当．NakloidとSinsyで発声タイミングが違うので，あまりうまくいかないようです．

### ピッチリストを出力（General::path_output_pit）

Nakloidには後述するようにピッチアレンジ機能が備わっているため，それらを反映したピッチリストを出力することができます．ここで指定したパスに.pit形式のピッチリストを出力します．

## 基本設定

### 歌声DBににキャッシュを保存（Nakloid::cache）

歌声DBにキャッシュを残すかどうかをbool値で設定します．trueにした場合，歌声DBに指定したディレクトリに独自形式のキャッシュ（BWCファイル）を生成します．oto.iniを含め，音声DBを更新した際はキャッシュを手動で削除して下さい．

### ノーマライズ（歌声DB）（BaseWavsMaker::normalize）

音声の伸縮部分の音量を揃えるかどうかをbool値で指定します．合成後，音の揺れが大きい場合はまずoto.iniをいじってみて，それでもダメならここをtrueにしてみてください．もちろん後述のビブラートを切った状態で．

### ログファイルを出力（Nakloid::path_log）

Nakloidの歌声合成ログの出力先を指定します．何も指定しなかった場合，標準出力へ出力されます．

### 母音結合（Nakloid::vowel_combining）
* 音量（Nakloid::vowel_combining_volume）

自動母音結合を行うかどうかをbool値で設定します．oto.iniのエイリアス設定はUTAUと同様です．母音結合した音のボリュームは，元の音量に対して何倍にするかで指定します．0.0-1.0の範囲で指定可能です．

### コンプレッサー（BaseWavsOverlapper::compressor）
* max（BaseWavsOverlapper::max_volume）
* thresholdX（BaseWavsOverlapper::max_volume）
* thresholdY（BaseWavsOverlapper::max_volume）

合成後，コンプレッサーにかけるかどうかをbool値で指定します．なんちゃってコンプレッサーなので，過度の期待はしないように．合成した音声の一部が割れてしまっている場合はtrueにしてみて下さい．設定項目が一般的なコンプレッサーと違うのはご愛嬌．詳細な仕様はソースコードをご覧下さい．

## PSOLA

### 窓関数ローブ数（BaseWavsMaker::base_wavs_lobe）

TD-PSOLA法で用いるLanczos窓のローブ幅を指定します．3で問題ないと思いますが，処理速度やらキャッシュやらが重いようなら1に変更してみてください．このパラメータは無理に触る必要はありません．

### ピッチマージン（PitchMarker::pitch_margin）

ピッチマーク時に許容するピッチの振れ幅を指定します．このパラメータは無理に触る必要はありません．

## アレンジ

### 音量変化（音符始）（NoteArranger::sharpen_front）
* 変化時間（NoteArranger::ms_front_edge）

音符と音符が重なる場合，音符の先頭の音量をだんだん大きくする（クレッシェンド）かどうかを設定します．変化時間（クレッシェンドにかける時間）はミリ秒での指定です．

### 音量変化（音符終）（NoteArranger::sharpen_back）
* 変化時間（NoteArranger::ms_back_edge）

音符と音符が重なる場合，音符の末尾の音量をだんだん小さくする（デクレッシェンド）かどうかを設定します．変化時間（デクレッシェンドにかける時間）はミリ秒での指定です．

### オーバーシュート（PitchArranger::overshoot）
* 変化時間（PitchArranger::ms_overshoot）
* 変化量（PitchArranger::pitch_overshoot）

オーバーシュートを指定します．詳細は[[Nakloidの仕組み]]の歌声特性付与の項目を参照．

### プレパレーション（PitchArranger::preparation）
* 変化時間（PitchArranger::ms_preparation）
* 変化量（PitchArranger::pitch_preparation）

プレパレーションを指定します．詳細は[[Nakloidの仕組み]]の歌声特性付与の項目を参照．

### ビブラート（PitchArranger::vivrato）
* オフセット（PitchArranger::ms_vibrato_offset）
* 変化量（PitchArranger::ms_vibrato_width）
* 周期（PitchArranger::pitch_vibrato）

ビブラートを指定します．詳細は[[Nakloidの仕組み]]の歌声特性付与の項目を参照．

### 微細振動（PitchArranger::finefluctuation）
* 標準偏差（PitchArranger::finefluctuation_deviation）

微細振動を指定します．正規分布の乱数でピッチを揺らしますが，効果の程は……．
