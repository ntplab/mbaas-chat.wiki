## /v1/mb/chat/{gid}/{uid}

variable | 概要
------ | ------
gid | グループid
uid | ユーザid

掲示板メッセージを作成する

> POST

    /v1/mb/chat/{gid}/{uid}

    {
      "message": "<message>"    // 掲示板メッセージ
    }


> result(application/json)

    {
      "stat"   :0, // 成功=0,0!= エラーコード表参照
      "lastid" :<9999> // 新規生成したメッセージid
    }

メッセージ 作成処理
エラーコードは[[error_code]]を参照

> 返却されうるhttpレスポンス

httpCode | 概要
------ | ------
200 | 成功
500 | データベースインスタンス参照取得エラー
401 | データベース処理エラー