# 発音カラオケ

英単語の発音を、カラオケの採点画面のように採点する授業用ゲームです（高校2年生向け）。
1台のスマホを順番に回して遊びます。

- 対応ブラウザ：iPhone・iPad は Safari、Android は Chrome、パソコンは Chrome か Edge
- 採点：ブラウザの音声認識が聞き取った英語を発音辞書で音素（発音記号）に直し、お題の音素と1音ずつ比べて6項目で点数にします。L/R や th/s など日本人が混同しやすい音は「近い音」として扱い、どの音がずれたかを表示します。声の波形そのものを測る採点ではありません。
- マイク：初回にマイクの許可を案内する画面が出ます。許可されていないときは、端末ごと（iPhone・Android・パソコン・LINE などのアプリ内ブラウザ）の設定手順を表示します。
- 音声の扱い：音声認識はブラウザの機能を使うため、声は端末のメーカーの音声認識サービス（iPhone は Apple、Android の Chrome は Google）で処理されます。このページ自体は音声も点数も保存・送信しません。
- 単語リスト：自分で作ったリストは、その端末のブラウザの中にだけ保存されます。

ファイルは `index.html` と発音辞書 `phonedict.txt` の2つで、サーバーは不要です。

## 発音辞書について

`phonedict.txt` は [CMU Pronouncing Dictionary](http://www.speech.cs.cmu.edu/cgi-bin/cmudict)（Copyright (c) Carnegie Mellon University、BSD ライセンス）を、npm パッケージ cmu-pronouncing-dictionary（ISC ライセンス）経由で取得し、1音素1文字の形式に変換したものです。
