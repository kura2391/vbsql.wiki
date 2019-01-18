# トランザクション
トランザクションは以下のようにして記述することができます。
```vb
        Dim connection as New Vbsql.Connection(connectionString)
        'start 
        Try

            connection.beginTransaction()
            Dim update As New Vbsql.Update(connection)
            //条件記述等...
            update.execute()

            'commitする
            connection.commitTransaction()
        Catch ex As Exception
            MsgBox(ex.Message)
            '問題が起きたので、beginTransactionからcommitTransactionまででexecuteしたsqlによる変更を元に戻す
            connection.rollbackTransaction()
        Finally
            'transactionを使用するときは必ず最後にcloseTransactionする
            connection.closeTransaction()
        End Try
```