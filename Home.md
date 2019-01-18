ここではvbsqlの使い方を、具体例を通して説明します。
# vbsqlとは
vbsqlとは、SqlServerを使用したアプリケーションにおいて

SqlServerへのsql文の実行を
* (ちょっと)手助けし、
* (若干)見やすくする

ためのライブラリです。

# インストール方法
2通りあります

その1
* [vbsql/bin/release](https://github.com/kura2391/vbsql/tree/master/vbsql/bin/Release)内のVbsql.dllファイルをダウンロードします。
* インストールしたいプロジェクトの参照に、ダウンロードしたファイルを追加します。

その2
* このプロジェクトをダウンロードします
* visual studioでvbsql.slnを起動し、ビルドを実行します
* ビルド後、作成された.dllファイルを、インストールしたいプロジェクトの参照に追加します。


# 全体の説明
Select,Insert,Update,Deleteクラスについて
* 宣言時にConnectionクラスを必要とします。
* Connectionクラスだけで、各クラスの実行ができますが、クラスを呼び出すこともできます。
* 各クラス内の関数はすべてつなげて実行できます。
  * 例はDeleteクラスの説明をご覧ください。


# 各関数の使い方(v0.8.0)
* [Connection Class](https://github.com/kura2391/vbsql/wiki/Connection-Class)
  * 他のクラスで必要となるクラス。とりあえずこれを読むとよい

* [Select Class](https://github.com/kura2391/vbsql/wiki/Select-Class)
* [Insert Class](https://github.com/kura2391/vbsql/wiki/Insert-Class)
* [Update Class](https://github.com/kura2391/vbsql/wiki/Update-Class)
* [Delete Class](https://github.com/kura2391/vbsql/wiki/Delete-Class)

* [Transaction] (https://github.com/kura2391/vbsql/wiki/Transaction)
  * トランザクションを実行するときの例です