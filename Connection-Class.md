このクラスは、ほかのクラスを使用するために必要です。

このクラスでは、SqlServerへの接続を管理しています。

そのため、宣言時にSqlServer接続文字列が必要です。

## 宣言方法
~~~vb
'2通りあります
'connectionString ... sqlserver接続文字列

Dim conn As new Vbsql.Connection(connectionString)

Dim conn As New Vbsql.Connection("server", "userid", "password", "initialCatalog")
~~~
