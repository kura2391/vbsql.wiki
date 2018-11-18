## 簡単な例
INSERT INTO test(text) VALUES('insert test')
```vb
'conn ... VbSql.Connection クラス
Dim ins As New Vbsql.Insert(conn)

ins.into("test")
ins.value("text","insert test")
insert.execute()
```

* value句では、第一引数に列名、第二引数にその値を入れます。 