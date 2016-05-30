## /v1/mb/user/{gid}/{token}

ユーザ情報を作成する

variable | 概要
------ | ------
gid | グループid
token | トークンキー

> POST

    /v1/mb/user/{gid}/{token}

    {
      "name": "<user name>",   // ユーザ名称
      "image": "<user image>"  // ユーザイメージ
    }


> result(application/json)

    {
      "stat"   :0, // 成功=0,0!= エラーコード表参照
      "lastid" :<9999> // データベースプラグインがsqlite3の場合-1固定(RDBの場合affected id)
    }

グループ毎ユーザ情報 作成処理
エラーコードは[[error_code]]を参照
指定したユーザトークンによって、同一ユーザ判定が実施される
同一ユーザトークン、グループid指定時は更新処理となり、ユーザ名、ユーザイメージを更新する

> 返却されうるhttpレスポンス

httpCode | 概要
------ | ------
200 | 成功
500 | データベースインスタンス参照取得エラー
401 | データベース処理エラー
