Nakloidのwikiへようこそ！

ここは作者がぐだぐだなおしゃべりを展開するページです．戻るなら今．

## はじめに
NakloidはTD-PSOLA法を用いた，単位波形指向の歌声合成システムです．音声DBに楽譜情報（Standard MIDI File），歌詞（テキストファイル）さえあれば歌声を出力することができます．歌声DBはUTAUのものにフリーライドもとい対応しているのでお試しください．

本当は色々とまとめてジャーナルに投稿するつもりだったのですが，作者多忙につき断念．これが社畜……！

ソースコードは修正BSDライセンスで公開しています．「合成音声の品質悪すぎ．私ならもっと改善できる！」「こいつのエディタを作って一儲けしてやるぜ！」「C++でTD-PSOLAのコードとは珍しい．勝手に改造して今取り組んでいる研究に使ってみるか！」「真のC++erはこんなキモいコードを書かない！見るに耐えない！修正させろ！」という方々は大歓迎です．こんな酷いプログラムでよければご活用下さい．

## 目次
1. [[背景]]
2. [[Nakloidの仕組み]]
3. [[ソースコード解説]]
4. [[Nakloidの設定]]
5. [[今後の展開]]
6. [[おまけとか]]

## Nakloid配布所

Windows版のみバイナリ配布しています．他のOSをお使いの方は，それぞれの環境でのビルドをお願いします．それほど癖のあるコードではないので，大抵のコンパイラなら通る，はず……．

* [ver.121230](https://github.com/acknak/Nakloid/wiki/Nakloid_121230.zip)
* [(ver.121224)](https://github.com/acknak/Nakloid/wiki/Nakloid_121224.zip)
* [(ver.121216)](https://github.com/acknak/Nakloid/wiki/Nakloid_121216.zip)
* [(ver.121209)](https://github.com/acknak/Nakloid/wiki/Nakloid_121209.zip)
* [(ver.121111)](https://github.com/acknak/Nakloid/wiki/Nakloid_121111.zip)
* [(ver.120831)](https://github.com/acknak/Nakloid/wiki/Nakloid_120831.zip)
* [(ver.120816)](https://github.com/acknak/Nakloid/wiki/Nakloid_120816.zip)
* [(ver.120815)](https://github.com/acknak/Nakloid/wiki/Nakloid_120815.zip)
* [(ver.120730)](https://github.com/acknak/Nakloid/wiki/Nakloid_120730.zip)

voiceDBにはoto.ini，○.wav，○_.frqが必要です．歌詞情報（lyric.txtとか）は文字コードがShift-JISになっていることをご確認下さい．これらの設定はNakloid.iniである程度の変更ができるようになっています．[[Nakloidの設定]]参照．さらに細かい調整はソースコードをいじくって必殺！ダブルッ！コンッ！パーイルッ！Nakloidの使用につき発生した損害に対して作者は一切責任を負わないので注意．

ちなみに添付の音声は著作権フリーです．やめて！音声に乱暴する気でしょう？エロ同人みたいに！