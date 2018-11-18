このクラスは、ほかのクラスを使用するために必要で、SqlServerへの接続を管理しています。

そのため、宣言時にSqlServer接続文字列が必要です。

宣言するだけで十分です。他のクラスを使用するときの引数に入れてください。

## 宣言方法
~~~vb
'2通りあります
'connectionString ... sqlserver接続文字列

Dim conn As new Vbsql.Connection(connectionString)

Dim conn As New Vbsql.Connection("server", "userid", "password", "initialCatalog")
~~~
