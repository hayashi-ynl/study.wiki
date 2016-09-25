## サクラエディタでpythonを実行可能にする
http://turtlewalk.hatenablog.jp/entry/2015/12/27/073918

とりあえず　`f1`　キーで実行可能になった。

## センサデータの代わりのCSV用意
http://www.data.jma.go.jp/gmd/risk/obsdl/#!table

適当に気象庁から過去一年間の水戸市の平均気温データをダウンロード。

今回はこれを可視化しようと思う。

## 脱線１
http://nbviewer.jupyter.org/

世の中にはケッコーな数の可視化ライブラリがあることがわかった。

## PythonによるCSVアクセス
http://peaceandhilightandpython.hatenablog.com/entry/2013/12/04/093359

定番のやつをやって勘所を取り戻す。

## CSVのリスト化読み込み
http://esu-ko.hatenablog.com/entry/2016/02/16/Python%E3%81%A7CSV%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E6%89%B1%E3%81%86(%E3%83%AA%E3%82%B9%E3%83%88%E3%82%84%E8%BE%9E%E6%9B%B8%E3%81%A8%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%BF%E3%83%BC%E3%83%95

リストの概念を理解。

## pythonのif文をおさらい
http://www.pythonweb.jp/tutorial/if/index8.html

初歩的な再確認。

## リストによるスタックおよびキューの実装
http://docs.python.jp/2/tutorial/datastructures.html

スタックとキューがヒントにならないか思案。結果：今回は不要

## piplotの勉強
http://matplotlib.org/api/pyplot_api.html

公式サイトにはリファレンスがたくさんあるが、クラス名をインデックスに検索可能。

## 脱線２
http://d.hatena.ne.jp/replication/20140206/1392392403

サクラエディタによる「複数行まとめてコメントアウト」の手法紹介。
`Alt`+`ﾄﾞﾗｯｸﾞ`でエリアを選択して、`#`でコメントアウト

## x軸にインデックスを付加
http://matplotlib.org/examples/ticks_and_spines/ticklabels_demo_rotation.html

### MitoTempGraph.py
水戸の平均気温をプロット。サンプルグラフを参考。

## タイトル付けなど
http://bicycle1885.hatenablog.com/entry/2014/02/14/023734

細かいグラフ上の表現を参考した。