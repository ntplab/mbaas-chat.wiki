## /v1/mb/chat/{gid}/{mid}

チャットメッセージを取得する

variable | 概要
------ | ------
gid | グループid
mid| 最終メッセージid、mid以降のメッセージを取得する


> GET

    /v1/mb/chat/{gid}/{mid}

> result(application/json)

    {
      "stat"   :0, // 成功=0,0!= エラーコード表参照
      "messages" : [
         { 
           "id" : <9999>,           // メッセージid
           "gid" : <9999>,          // グループid
           "gname" : "<group name>",// グループ名称
           "uid" : <9999>,          // ユーザid
           "uname" : "<user name>", // ユーザ名称（グループ別）
           "msg" : "<message>",     // メッセージ
           "disp" : "<geo info>"    // 逆ジオ情報
         },...
      ]
    }

ユーザ情報 個別取得処理
エラーコードは[[error_code]]を参照



> 返却されうるhttpレスポンス

httpCode | 概要
------ | ------
200 | 成功