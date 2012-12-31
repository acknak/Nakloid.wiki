[[HOME]]

Nakloidのパラメータ設定についてとか．とりあえずNakloid.iniをメモ帳etc.で開いていじってみて下さい．[INIファイル](http://ja.wikipedia.org/wiki/INI%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB)なので，セミコロンでのコメントアウト等が有効です．参考設定は[こちら](https://github.com/acknak/Nakloid/blob/master/Nakloid.ini)．

## General

### score_mode

楽譜（入力）形式を指定します．モードは下記の通り．

* ust

入力がUTAU Sequence Text（USTファイル）の場合はこれを指定します．対応するパラメータはTempo，VoiceDir，OutFile，Length，Lyric，NoteNum，PreUtterance，VoiceOverlap，Intensityの9つのみ．Nakloidを合成する際の手順としては，UTAUエディタでパラメータを打ち込んでUSTファイルに保存，それをテキストエディタで編集して微調整する，というのがオヌヌメです．

* smf

入力がMIDI，いわゆるStandard MIDI File（SMFファイル）の場合はこれを指定します．この場合，歌詞はテキストファイルで別指定します．上でUSTファイル入力を勧めていますが，作者自身はsmfモードで合成しています．

### path_ust

score_modeでustを指定した場合，入力ファイル（USTファイル）を指定します．

###  path_smf

score_modeでsmfを指定した場合，入力ファイル（SMFファイル）を指定します．

### track

score_modeでsmfを指定した場合，入力（path_smf）で使用するトラックを指定します．

### path_lyric

score_modeでsmfを指定した場合，使用する歌詞情報（テキストファイル）を指定します．文字コードはShift-JISです．

### singer

使用する音声DB（ディレクトリ名）を指定します．voiceディレクトリ内にUTAUの音声ライブラリを設置してください．WAVファイル，FRQファイル，oto.iniは必須です．

### path_song

合成した音声を出力する際のファイル名を指定します．

###  margin

合成音声を出力する際，ここで指定した無音区間を先頭に設けます．単位はミリ秒です．

## Nakloid

### cache

歌声DBにキャッシュを残すかどうかをbool値で設定します．trueにした場合，singerで指定したディレクトリに独自形式のキャッシュ（BWCファイル）を生成します．oto.iniを含め，音声DBを更新した際はキャッシュを手動で削除して下さい．

### log

変換ログを標準出力へ出力するかどうかをbool値で設定します．

### vowel_combining

自動母音結合を行うかどうかをbool値で設定します．oto.iniのエイリアス設定はUTAUと同様です．

### vowel_combining_volume

母音結合した音のボリュームを，元の音量に対して何倍にするかで指定します．

## PitchMarker

### pitch_margin

ピッチマーク時に許容するピッチの振れ幅を指定します．このパラメータは無理に触る必要はありません．

## BaseWavsMaker

### base_wavs_lobe

TD-PSOLA法で用いるLanczos窓のローブ幅を指定します．3で問題ないと思いますが，処理速度やらキャッシュやらが重いようなら1に変更してみてください．このパラメータは無理に触る必要はありません．

### normalize

音声の伸縮部分の音量を揃えるかどうかをbool値で指定します．合成後，音の揺れが大きい場合はtrueにしてみて，それでもダメなら後述のビブラートを切ってみて下さい．

## BaseWavsOverlapper

### compressor

合成後，コンプレッサーにかけるかどうかをbool値で指定します．なんちゃってコンプレッサーなので，過度の期待はしないように．合成した音声の一部が割れてしまっている場合にtrueにしてみて下さい．

### max_volume，threshold_x，threshold_y

コンプレッサーのパラメータです．習うより慣れろ．詳細な仕様はソースコードをご覧下さい．

## NoteArranger

### sharpen_front

音符と音符が重なる場合，後ろ側の音符の音量をだんだん大きくする（クレッシェンド）かどうかをbool値で設定します．

### ms_front_edge

sharpen_frontがtrueのとき，クレッシェンドにかける時間をミリ秒で指定します．なお実際の時間は，oto.iniやUSTファイルで指定されたオーバーラップ時間とms_front_edgeを勘案して決定しています．

### sharpen_back

音符と音符が重なる場合，前側の音符の音量をだんだん小さくする（デクレッシェンド）かどうかをbool値で設定します．

### ms_back_edge

sharpen_backがtrueのとき，デクレッシェンドにかける時間をミリ秒で指定します．なお実際の時間は，oto.iniやUSTファイルで指定されたオーバーラップ時間とms_back_edgeを勘案して決定しています．

## PitchArranger

### overshoot

オーバーシュートを適用するかどうかをbool値で指定します．詳細は[[Nakloidの仕組み]]の歌声特性付与の項目を参照．

### ms_overshoot

オーバーシュートにかける時間をミリ秒で指定します．同前．

### pitch_overshoot

オーバーシュートで変化させるピッチを指定します．同前．

### preparation

プレパレーションを適用するかどうかをbool値で指定します．詳細は[[Nakloidの仕組み]]の歌声特性付与の項目を参照．

### ms_preparation

プレパレーションにかける時間をミリ秒で指定します．同前．

### pitch_preparation

プレパレーションで変化させるピッチを指定します．同前．

### vibrato

ビブラートを適用するかどうかをbool値で指定します．詳細は[[Nakloidの仕組み]]の歌声特性付与の項目を参照．

### ms_vibrato_offset

ビブラートを開始するまでの時間をミリ秒で指定します．同前．

### ms_vibrato_width

ビブラートの周期をミリ秒で指定します．同前．

### pitch_vibrato

ビブラートで変化させるピッチを指定します．同前．

### interpolation

（本来発声しなければならない区間なのに．出力用のピッチマークリストがゼロ指定の場合に，音符の基本ピッチで発声させます．将来のバージョンでは意味を持ちますが，今はtrueに設定するが吉です．）
