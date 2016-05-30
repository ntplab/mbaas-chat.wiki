## /v1/mb/chat/{gid}/{uid}/{mid}

variable | 概要
------ | ------
gid | グループid
uid | ユーザid
mid| メッセージid

メッセージを削除する

> DELETE

   /v1/mb/chat/{gid}/{uid}/{mid}

> result(application/json)

    {
      "stat"   :0, // 成功=0,0!= エラーコード表参照
      "lastid" :<9999> // データベースプラグインがsqlite3の場合-1固定(RDBの場合affected id)
    }

メッセージを削除処理
エラーコードは[[error_code]]を参照

> 返却されうるhttpレスポンス

httpCode | 概要
------ | ------
200 | 成功
500 | データベースインスタンス参照取得エラー
401 | データベース処理エラー