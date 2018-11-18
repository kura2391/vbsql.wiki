## 簡単な例
```vb
'conn ... VbSql.Connection クラス
Dim del as New Vbsql.Delete(conn)


'DELETE FROM test
del.from("test").execute()
```
* from句で、対象のテーブルを指定します。
* 例のように、一連の作業をつなげて記述することが可能です
  * これはSelect,Insert,Updateクラスでも可能です。
  * またほかのクラス同様、Deleteも分割して記述することができます。

## where句
```vb
'conn ... VbSql.Connection クラス
Dim del as New Vbsql.Delete(conn)


'DELETE FROM test WHERE date > '2018-10-10'
del.from("test").where("date > ?",{"2018-10-10"}).execute()
```
* 第一引数に全体の文(変数は?)、第二引数に、?に入る値を順に配列で入れます。

