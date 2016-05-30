## /v1/mb/group

グループを作成する

> POST

    /v1/mb/group

    {
      "name": "<group name>",   // グループ名称
      "image": "<image path>",  // グループアイコン
      "uname": "<user name>",   // ユーザ名称
      "uimage": "<uimage path>",// ユーザアイコン
      "creator": <token>    // ユーザトークン
    }


> result(application/json)

    {
      "stat"   :0, // 成功=0,0!= エラーコード表参照
      "lastid" :<9999> // データベースプラグインがsqlite3の場合-1固定(RDBの場合affected id)
    }

グループ 作成処理
エラーコードは[[error_code]]を参照

グループ生成を実施したユーザ（creator)を自動的に登録する、またシステムメッセージも自動登録する

> 返却されうるhttpレスポンス

httpCode | 概要
------ | ------
200 | 成功
500 | データベースインスタンス参照取得エラー
401 | データベース処理エラー
