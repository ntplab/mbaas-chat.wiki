## /v1/mb/group/{gid}

variable | 概要
------ | ------
gid | グループid

指定グループに属するユーザ一覧を取得

> GET

    /v1/mb/group/{gid}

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


> result(application/json):gid==0

    // グループ一覧を返却
    {
      "stat"   :0, // 成功=0,0!= エラーコード表参照
      "groups" : [
         { 
           "id" : <9999>,           // グループid
           "gname" : "<group name>"// グループ名称
         },...
      ]
    }


指定グループに属するユーザ一覧を取得
エラーコードは[[error_code]]を参照

> 返却されうるhttpレスポンス

httpCode | 概要
------ | ------
200 | 成功
