## /v1/mb/user/{gid}/{uid}

variable | 概要
------ | ------
gid | グループid
uid | ユーザid

ユーザ情報を取得する

> GET

    /v1/mb/user/{gid}/{uid}

> result(application/json)

    {
      "stat"   :0, // 成功=0,0!= エラーコード表参照
      "users" : [
         { 
           "id" : <9999>,           // ユーザid
           "uname" : "<user name>", // ユーザ名称（グループ別）
           "gid" : <9999>,          // グループid
           "gname" : "<group name>",// グループ名称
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
