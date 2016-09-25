目標として、CSV形式で収集したセンサデータをグラフ化することとする。

ちなみに、いろいろ調べてみるとどうやら様々な言語にてGUIの作成ライブラリが用意されているようだ。
# 例：python,Java,C++,C#

今回は「python(x,y)」というディストリビューションのpythonを利用することとする。

まずはpython(x,y)をインストール。
http://python-xy.github.io/downloads.html
# Python(x,y)-2.7.10.0.exe	

開発コードのworkリポジトリを以下に作成
# C:\work\python\0924

エディタとしてサクラを使用。ちょこちょことpython用環境を設定。

***

とりあえず基本となるサイン波形の表示に成功。
****sin.py
http://www.maroon.dti.ne.jp/koten-kairo/works/fft/Section_PythonGraph/python_graph2.html

最終目標としてはmatplotlibを使ったグラフ化を目指す

http://matplotlib.org/gallery.html

http://bicycle1885.hatenablog.com/entry/2014/02/14/023734

http://qiita.com/hausen6/items/b1b54f7325745ae43e47

