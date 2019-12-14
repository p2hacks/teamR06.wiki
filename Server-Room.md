管理者：b1018194 Ito Hajime 
<br>
!12/14 update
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
                         - TreeName : string

     - TreeDecoration - ${TreeKey} - Decoration(max <= 100) - ${DecorationKey} - kind : num
                                                                               - posX : num
                                                                               - posY : num
                                                                               - message: string
                                                                               - date : num
                                                                               - month : num
                                                                               - year : num
                                                                               - DecorationKey: ${DecorationKey}

     - TreePot - ${TreePotKey} - locationX : num //Session一時的
                               - locationY : num
                               - TreeKey: ${TreeKey}

     - Account - ${pid} - locationX : num
                        - locationY : num
                        - pid : ${pid}

     - Party - ${PartyKey} - duedate : num
                           - duemonth : num
                           - dueyear : num
                           - title : string
                           - owner : ${pid}
                           - message : string
                           - kind : string
                           - locationX : num
                           - locationY : num
                           - PartyKey : ${PartyKey}
    
     - Flyer - ${FlyerKey} - year : num
                           - month : num
                           - date : num
                           - message : string
                           - time : string
                           - FlyerKey : ${FlyerKey}
                           - locationX : num
                           - locationY : num
                           - picstring: string
                         
```
### 説明
|パス|説明|
|:---|:---|
|/User|プライベート情報を格納できる。uid,pidの管理をしている(pidはパブリック)|
|/Tree|ツリーの実態となるデータを格納する。|
|/TreeDecoration|ツリーの装飾品の情報を格納する|
|/TreePot|ツリーを育てるための植木鉢のデータを格納する|
|/Account|ユーザの位置情報を格納する|
|/Party|オフ会の情報を格納する|
|/Flyer|Flyerを格納する|

### HTTPメソッドまとめ
- POST, PUTはJSON受け取りJSON返し、GET,DELETEはParam受け取りJSON返し
- `locationX, locationY`はGPSの値を示す
- `pid, uid, TreeKey`はデータベース上のKEYを示す
- `distance`は自分の位置から取得したい情報までの半径距離を示す
- `/HotSpot GET`におけるレスポンス情報の`n: num`はHotSpotを形成するグループの人数を示す
- `/TreePot GET`における`isNear : boolean`は元にした位置情報`locationX, locationY`から有効距離`distance`以内に存在するかを示す

|パス|HTTPメソッド|リクエスト情報|レスポンス情報|機能説明|
|:---|:---|:---|:---|:---|
|/Account|POST|{locationX: num, locationY: num, pid: pid}|nul|位置情報を更新する|
|/Account|GET|{uid: uid}|{pid : pid}|uidからpidを生成して返す(初期処理用)|
|/Tree|POST|{owner: pid, TreeName: string, locationX: num, locationY: num}|{TreeKey: TreeKey}|Tree(実態)を作成し、そのTreeのTreeKeyを返す|
|/Tree|GET|{locationX: num, locationY: num, distance: num}|[{locationX: num, locationY: num, owner: pid, TreeKey: TreeKey, TreeName: string, point: num}]|Mapに表示するためのdistance以内のTree情報をオブジェクト配列で返す|
|/Tree|PUT|{TreeKey: TreeKey}|nul|Treeにポイントを加算する(Transaction)|
|/TreePot|POST|{locationX: num, locationY: num, TreeKey: TreeKey}|nul|植木鉢セッションを開始する|
|/TreePot|GET|{locationX: num, locationY: num, owner: pid, distance: num}|[{TreeKey: TreeKey, TreeName: string, isNear: boolean, locationX: num, locationY: num}]|自分の管理下にある(自分の作成した)ツリーをオブジェクト配列で返す|
|/TreePot|DELETE|{TreeKey: TreeKey}|nul|植木鉢セッションを終了する|
|/TreePot/View|GET|{locationX: num, locationY: num, distance: num}|[{locationX: num, locationY: num, TreeKey: TreeKey}]|distance以内にあるTreePotをすべてオブジェクト配列で返す|
|/Party|POST|{locationX: num, locationY: num, owner: pid, kind: num, message: string, dueday: num, duemonth: num, dueyear: num, title: string}|nul|Partyを作成する|
|/Party|GET|{locationX: num, locationY: num, distance: num}|[{locationX: num, locationY: num, owner: pid, kind: num, message: string, dueday: num, dueyear: num, title: string}]|distance以内にあるPartyをオブジェクト配列で返す|
|/Party|DELETE|nul|nul|期限切れのPartyを削除する(1日1回自動実行される)|
|/HotSpot|GET|{locationX: num, locationY: num, distance: num}|[{locationX: num, locationY: num, n: num}]|ユーザの集中している地域を独自の計算で算出しオブジェクト配列で返す|
|/TreeDecoration|POST|{kind: num, posX: num, posY: num, message: string, date: num, month: num, year: num, TreeKey: TreeKey}|nul|Decorationを追加|
|/TreeDecoration|GET|{TreeKey: TreeKey}|[{kind: num, posX: num, posY: num, message: string, date: num, month: num, year: num}]|TreeKeyのDecorationをオブジェクト配列で返す|
|/Flyer|POST|{year: num, month: num, date: num, message: string, time: string, FlyerKey: FlyerKey, locationX: num, locationY: num, picstring: string}|{FlyerKey: FlyerKey}|Flyerを追加して、そのFlyerのFlyerKeyを取得する|
|/Flyer|PUT|{FlyerKey: FlyerKey, locationX: num, locationY: num}|nul|Flyerの位置を更新して、そのFlyerのFlyerKeyを取得する|
|/Flyer|GET|{locationX: num, locationY: num, distance: num}|[{year: num, month: num, date: num, message: string, time: string, FlyerKey: FlyerKey, picstring: string}]|自分と一定の距離にある人の持つFlyerをすべて取得する|
|/Flyer|DELETE|nul|nul|期限切れのFlyerを削除する|

## TreePotSystem（植木鉢システム）
#### 目的：ツリーを育てるに値するかを様々な条件で判断し、ツリーを最適な場所で育てるためのシステム
#### ターゲット：ツリーを育てるための植木鉢を提供するホストと、ツリーを監視しポイントを加算するクライアント
- ツリーは`/Tree/${TreeKey}/point`の`point`の値によってツリーとみなされるか、種としてみなされるか依存する
- クライアント
    - 近くの植木鉢を検索する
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
#### 求めかた
1. 自分と一定の距離にあるユーザーの位置情報データを対象とする(`/Account`以下を取得)
2. ユーザ１位置と自分の位置の距離（ユーザ１絶対距離）とユーザ２位置（ユーザ2絶対距離）と自分の距離の差が絶対有効範囲いないか調べる（近くにいるか反対にいるかのどちらかに絞れる）
3. ユーザ１絶対距離とユーザ２絶対距離の差が絶対有効距離以内なら、ユーザ１とユーザ２の距離が相対有効距離以内か調べる（近くにいるデータだけ集まる）
4. ユーザ１と他のユーザに対しても同様の処理を行い、近いと判断されたデータには1の番号を付けてオブジェクト配列に保管する
5. それをすべてのデータに対して行う
6. オブジェクト配列にはユーザの位置とそのグループ番号が添付されたデータが格納されているので、グループ番号を手掛かりにグループごとの平均位置とグループに何人所属しているかの情報を求めて新しいオブジェクト配列に格納する。（そのオブジェクト配列が解となる）
7. 終了

## その他
- Partyは1日に1回期限がきれていないか確認して、期限が切れていた場合自動的に削除される