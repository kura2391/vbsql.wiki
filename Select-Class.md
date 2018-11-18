# Selectクラス

## 簡単な例
SELECT * FROM test
```vb
'conn ... VbSql.Connection クラス
Dim sel As New Vbsql.Select(conn)

sel.from("test")
sel.select({"*"}) 

Dim dt as DataTable = sel.execute() 
```
### 説明
* select文の結果はDataTableとして返されます。
* select関数では、欲しい列名を配列で入力します。例) {"number","date"}
  * 名前替えをする際はそのように記入します。例){"number as n"}
* join,groupby,where句は、execute()をする前に記入します。順不同です。


## where句

SELECT * FROM test WHERE id=9 AND date > '2018-10-10' 
```vb
'conn ... VbSql.Connection クラス
Dim sel As New Vbsql.Select(conn)

sel.from("test")
sel.select({"*"}) 
sel.where("id= ? AND date > ?",{9,"2018-10-10"})

Dim dt as DataTable = sel.execute() 
```
###説明
* where句は、第一引数に全体の文(変数を?)、第二引数に変数の値を配列で入力します(省略可能)

## join句

SELECT * FROM test LEFT JOIN test2 ON test.id = test2.test_id
```vb
'conn ... VbSql.Connection クラス
Dim sel As New Vbsql.Select(conn)

sel.from("test")
sel.select({"*"}) 
select.join("test2", "test.id = test2.test_id",Vbsql.Jointype.INNER)

Dim dt as DataTable = sel.execute() 
```
