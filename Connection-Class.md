このクラスは、ほかのクラスを使用するために必要で、SqlServerへの接続を管理しています。

そのため、宣言時にSqlServer接続文字列が必要です。

また、このクラスだけで、ほかのクラスを呼び出すことが可能です。

## 宣言方法
~~~vb
'2通りあります
'connectionString ... sqlserver接続文字列

Dim conn As new Vbsql.Connection(connectionString)

Dim conn As New Vbsql.Connection("server", "userid", "password", "initialCatalog")
~~~

## 便利な利用方法
~~~vb
Dim Db As New vbsql.Connection(connectionString)
Dim dt = Db.select("test", {"*"}).execute()

'set(ht)等は、該当するクラスのページを見てください。
Db.update("table").set(ht) ...  .execute()

Db.delete("table").where( ... ) ... .execute()

Db.insert("table").value( ... ) ... .execute()
~~~
