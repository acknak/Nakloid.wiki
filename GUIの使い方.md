[[HOME]]

本稿はv.1.1（ver.160429）を元に作成しています。バグがあった？そこにソースコードがあるじゃろ？

## 準備編

### JREの準備

Nakloid GUIはJavaで記述されているため、JRE（Java Runtime Environment）が必要となります。まずは、1.8.0以上で64bit版のJREがインストールされているかを[確認](https://www.java.com/ja/download/help/version_manual.xml)して下さい。もし入っていなければ、新たに[インストール](https://java.com/ja/download/manual.jsp)して下さい。

### ボーカルと楽譜の準備

Nakloidは、本体だけでは歌声を合成できません。UTAUと同様、ボーカル（音源、歌声情報）が必要です。下記あたりがオススメですが、他のボーカルも使用可能です。

* [重音テト](http://kasaneteto.jp/index.html)
* [波音リツ](http://www.canon-voice.com)
* [戯歌ラカン](http://chojugiga.web.fc2.com)
* [穂歌ソラ](http://com.nicovideo.jp/community/co377151)

注意点として、特に複数のoto.iniを使用する場合、同じ発音が含まれないよう調整して下さい。動作はしますが、時々怪しい動きになります。

また、Nakloid本体だけで音符を打ち込むのは非常に大変なので、楽譜情報を別に用意して下さい。対応形式はStandard MIDI File、UTAU Sequence Textです。

### Nakloidのダウンロードと初期設定

ボーカルと楽譜を準備したら、いよいよNakloidをダウンロードしましょう。[リリースページ](https://github.com/acknak/Nakloid/releases)の「Downloads」にある「NakloidGUI.zip」からダウンロードできます。解凍すると「Nakloid.exe」と「NakloidGUI.exe」が作成されますが、当面は、前者は気にせずとも大丈夫です。

「NakloidGUI.exe」を起動すると、最初は「設定ファイルが読み込めませんでした」「歌手情報が読み込めませんでした」といったポップアップが出ると思いますが、気にせずＯＫボタンを押して立ち上げて下さい。

## 基本操作編

### 歌声を合成する

### 音符情報を編集する

### ピッチ情報を編集する

### 歌詞をまとめて編集する

## 応用編

### 音声DBのパラメータを編集する

### 音声DBのピッチマーク情報を編集する
