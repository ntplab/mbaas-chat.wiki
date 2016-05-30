## /v1/mb/info/{gid}/{uid}/{mid}

チャットサマリ情報を取得する

variable | 概要
------ | ------
gid | グループid
uid | ユーザid
mid| メッセージid


> GET

    /v1/mb/info/{gid}/{uid}/{mid}

> result(application/json)

    {
      "stat"   :0, // 成功=0,0!= エラーコード表参照
      "gid" : <9999>,          // グループid
      "gname" : "<group name>",// グループ名称
      "lastmsg" "<last msg>",  // グループ最終メッセージ
      "unreadcnt" : <999>,     // グループメッセージ中の未読数
      "users" : [
         { 
           "uid" : <9999>,          // ユーザid
           "uname" : "<user name>", // ユーザ名称（グループ別）
           "lastmsg" : "<last msg>",// メッセージ
           "img" : "<imagepath>",   // ユーザアバター
           "disp" : "<geo info>",   // 逆ジオ情報
           "stat" : <999>           // ユーザステータス
         },...
      ]
    }

チャットサマリ情報を取得する
エラーコードは[[error_code]]を参照



> 返却されうるhttpレスポンス

httpCode | 概要
------ | ------
200 | 成功