## /v1/mb/group/{gid}

variable | 概要
------ | ------
gid | グループid

グループを削除する

> DELETE

    /v1/mb/group/{gid}

> result(application/json)

    {
      "stat"   :0, // 成功=0,0!= エラーコード表参照
      "lastid" :<9999> // データベースプラグインがsqlite3の場合-1固定(RDBの場合affected id)
    }

ユーザ情報 削除処理
エラーコードは[[error_code]]を参照

> 返却されうるhttpレスポンス

httpCode | 概要
------ | ------
200 | 成功
500 | データベースインスタンス参照取得エラー
401 | データベース処理エラー