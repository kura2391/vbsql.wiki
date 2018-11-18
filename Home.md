# Home
ここではvbsqlの使い方を、具体例を通して説明します。
# vbsqlとは
vbsqlとは、SqlServerを使用したアプリケーションにおいて

SqlServerへのsql文の実行を
* (ちょっと)手助けし、
* (若干)見やすくする

ためのライブラリです。

# 全体の説明
Select,Insert,Update,Deleteクラスについて
* 宣言時にConnectionクラスを必要とします。
* 各クラス内の関数はすべてつなげて実行できます。
  * 例はDeleteクラスの説明をご覧ください。
