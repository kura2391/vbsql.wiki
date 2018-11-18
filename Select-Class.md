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
* 第一引数にテーブル名、第二引数に条件、第三引数にJoinの種類(INNER,LEFT,RIGHT,FULL)を選択します。
* 第三引数は省略可能です(省略時はINNER JOINとなります)

## group by句

SELECT sum(number) FROM test GROUP BY date
```vb
'conn ... VbSql.Connection クラス
Dim select As New vbsql.Select(conn)

sel.from("test")
sel.select({"sum(number)"}) 
sel.groupBy("date")

Dim dt as DataTable = sel.execute() 
```
* 第一引数にgroup byの内容を入力します。複数項の入力は,で区切ります。例)"date, text"

## order by句

SELECT * FROM test ORDER BY date asc
```vb
'conn ... VbSql.Connection クラス
Dim select As New vbsql.Select(conn)

sel.from("test")
sel.select({"*"}) 
sel.orderBy("date asc")

Dim dt as DataTable = sel.execute() 
```
* 第一引数にorder byの内容を入力します。

