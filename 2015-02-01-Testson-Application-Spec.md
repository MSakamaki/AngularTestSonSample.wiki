ECサイトっぽいアプリ
----

## 概要

商品をカートに出し入れして、購入できるよ。

### 画面一覧と機能

 1. 商品一覧
    + 商品の検索(filter)
    + 商品の追加
      + カートに商品を入れる
    + 購入
      + 今ある商品の合計額を出して、送り先入力に遷移
 1. カート閲覧
    + 今商品が何個入ってるか確認できる
    + 中の商品は個数を減らしたりできる(ゼロになると商品はリストから消える)
    + 購入
      + 今ある商品の合計額を出して、送り先入力に遷移
 1. 送り先入力
   + 送り先住所を入力する。
   + 購入完了できる。
   + 購入完了後
      + ユーザーに通知する
      + 商品一覧に戻る
      + カートの中身はクリア


### API仕様

#### 商品一覧取得

```
GET /api/products
```

|  ID | 説明 |
|------------|---|
| productId | 商品ID |
| productName | 商品名 |
| price | 価格 |

```json
[{
  "productId": 10,
  "productName": "AngaleJP",
  "price": 2000
},{
  ...
}]
```

#### 商品購入

```
POST /api/purchase
```

|  ID Lv1 | ID Lv2  | 説明 |
|------------|------------|---|
|firstName || 名前(名) |
|lastName || 名前(姓) |
|tel ||電話番号|
|address || 住所 |
|mailaddress || メールアドレス |
|purchases||購入品リスト|
|├─|productId| 商品ID |
|└─|quantity| 購入数 |

```json

{
"firstName":"太郎",
"lastName":"山田",
"tel":"00000000000",
"address": "東京都港区○○ １−１−１",
"mailaddress":"example@angular.co.jp",
"purchases": [{
    "productId": 10,
    "quantity": 5
  },{
    ...
  }]
}
```