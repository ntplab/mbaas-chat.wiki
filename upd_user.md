## /v1/mb/user/{uid}/{token}

ユーザ逆ジオ結果情報を更新する

variable | 概要
------ | ------
uid | ユーザid
token| ユーザトークン

> PUT

    /v1/mb/user/{uid}/{token}

    {
      "disp": "<reverse geometry info>"    // 逆ジオ情報
    }


> result(application/json)

    {
      "stat"   :0, // 成功=0,0!= エラーコード表参照
      "lastid" :<9999> // データベースプラグインがsqlite3の場合-1固定(RDBの場合affected id)
    }

ユーザ情報を更新、逆ジオ結果情報を更新する

エラーコードは[[error_code]]を参照

ユーザトークンは、ココダヨ本体が管理するユーザ idを指定する

> 返却されうるhttpレスポンス

httpCode | 概要
------ | ------
200 | 成功
500 | データベースインスタンス参照取得エラー
401 | データベース処理エラー
403 | 基本的なパラメータが不足
