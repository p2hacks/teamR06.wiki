b1018194 Ito Hajime 
<br>
12/12 update
# サーバー関連の話題（設計・仕様）など参照したいときに使ってください:)

## データ構造
```node.js
Root - User - ${uid} - uid : ${uid}
                     - pid : ${pid}

     - Tree - ${TreeKey} - locationX : num
                         - locationY : num
                         - owner : ${pid}
                         - point : num
                         - TreeKey : ${TreeKey}

     - TreeDecoration - ${TreeKey} - Decoration(max <= 100) - ${DecorationKey} - kind : num
                                                                               - posX : num
                                                                               - posY : num
                                                                               - timestamp : num
                                                                               - message: string

     - TreePot - ${TreePotKey} - locationX : num //Session一時的
                               - locationY : num
                               - TreeKey: ${TreeKey}

     - Account - ${pid} - locationX : num
                        - locationY : num
                        - pid : ${pid}

     - Party - ${PartyKey} - duedate : num
                           - duemonth : num
                           - dueyear : num
                           - owner : ${pid}
                           - message : string
                           - kind : string
                           - locationX : num
                           - locationY : num
                           - PartyKey : ${PartyKey}
```
#### 説明
|パス|説明|
|:---|:---|
|/User|プライベート情報を格納できる。uid,pidの管理をしている(pidはパブリック)|
|/Tree|ツリーの実態となるデータを格納する。|
|/TreeDecoration|ツリーの装飾品の情報を格納する|
|/TreePot|ツリーを育てるための植木鉢のデータを格納する|
|/Account|ユーザの位置情報を格納する|
|/Party|オフ会の情報を格納する|

## TreePotSystem（植木鉢システム）
#### 目的：ツリーを育てるに値するかを様々な条件で判断し、ツリーを最適な場所で育てるためのシステム
#### ターゲット：ツリーを育てるための植木鉢を提供するホストと、ツリーを監視しポイントを加算するクライアント
- クライアント
    - 植木鉢とクライアントの位置が一定距離内に一定時間位置していたらツリーにポイントを加算する（受動的TreePoint）
    - クライアントが気に入れば、ユーザポイントを消費してツリーにポイントを加算することもできる（能動的TreePoint）
- ホスト
   - ツリー(一定ポイント溜まるまでは種)を作成する
   - ツリーにポイントを加算してもらうためには2つの方法がある
       1. １つは、ツリーを立てた場所の近くで植木鉢(植木鉢セッション)を置き、クライアントにそこに一定時間滞在してもらうこと
       2. ２つは、ユーザに植木鉢を置いている場所を気に入ってもらい、ユーザポイントを払ってツリーにポイントを加算してもらう
   - 植木鉢を回収するには２つの方法がある
       1. 植木鉢からホストが一定距離離れると自動的に回収される（受動的切断）
       2. 回収リクエストをサーバに送信する（能動的切断）
   - !受動的切断には、ホストには植木鉢を立てたかったらその場に滞在する必要があるという制約をかける意味がある
#### データ的にはどう扱うか
- ホストは`/Tree`以下に実態となるデータを作成する
- ホストが植木鉢を提供するときは`/TreePot`以下に一時的な情報を作成する（これをTreePotSessionと呼ぶ）
- ホストが植木鉢を回収するときは`/TreePot`以下の情報を削除する
- クライアントが植木鉢を見つけるときは`/TreePot`以下を検索する
- クライアントがツリーに受動的ツリーポイントを加算するときは、植木鉢の`${TreeKey}`を参照して実態（`/Tree`以下）にアクセスする

## HotSpotSystem
#### 目的：盛り上がっている場所を特定し可視化するシステム