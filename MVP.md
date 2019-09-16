# MVP定義

## 画面

### ポートフォリオ表示画面

#### 全体
<img width="566" alt="ポートフォリオ表示画面" src="https://user-images.githubusercontent.com/622530/61783494-db30e500-ae42-11e9-8424-99f06e208ab7.png">

#### タブ内
![image](https://user-images.githubusercontent.com/622530/64218555-1c65eb80-cefd-11e9-92fe-95bf2368783a.png)

<pre>
【SectionPortfolioView】
[get]
↓
└ categoryes[]
　├ name
　└ current_info
　　├ value
　　└ rate
　└ goal_info
　　├ value
　　└ rate
　└ categorys[]
　　...
</pre>


### 分類入力画面

<img width="564" alt="分類入力画面" src="https://user-images.githubusercontent.com/622530/61783624-16331880-ae43-11e9-887e-c227dc92e403.png">

<pre>
【AssetCategorizeView】
[get]
↓
├ sectionInfo[]
　├ section[]
　　└ [category_id->name] # names ex. その他→その他→ドル, ドル
└ userAssetList[] : Asset
　├ name
　├ categories = [section->category_id]
　└ value
【PortfolioCategorizeAPI】
[post]:{asset_id-sectin_id:category_id,,,}  
※ asset_idとsection_idは-で文字列連結
↓
200 : O.K
</pre>

### 理想入力画面

<img width="426" alt="理想入力画面" src="https://user-images.githubusercontent.com/622530/61783583-061b3900-ae43-11e9-96b0-ad64e6a99f55.png">

<pre>
【GoalSettingView】
[get]
↓
sections[]
├ name
├ current_info
　├ value
　└ rate
└ goal_info
　├ value
　└ rate

【GoalSettingApi】
[post]:{{category_id, goal_rate}, {category_id, goal_rate}}
↓
200 : O.K
</pre>

## データ定義

![image](https://user-images.githubusercontent.com/622530/63926623-1c8e6300-ca87-11e9-8f37-64d12ce7d7d8.png)

<pre>
・AssetCategory
　+ section_id #一番最初の親
　+ parent_id # =this.idの場合Sectionである
　+ name
　+ has_child
・UserAssetCategory
　+ asset_category_id
　+ user_id
　+ goal_rate #isOtherの場合直接編集できない
　+ current_val #hasChild=trueの場合直接編集できない
　- goal_val : parent->current_val * this->goal_rate
　- current_rate : this->current_val / parent->currnt_val
・UserAsset
　+ user_id
　+ name
　+ val #金額
・UserAsset_UserAssetCategory
</pre>

## 見積もり

<pre>
・Seederの登録  : 180
　├ 定義 : 60
　├ シート作成 :60
　└ 実装 : 60
・factoryの作成 : 150
　├ 勉強 : 60
　└ 作成 : 90
　　├ user
　　└ asset
　　└ goal
・API一本 : 180 × 5 = 900
　└ 5つ
・画面一つ : 120 × 3 = 360
　└ 3つ
・バッチ処理 : 180 × 2 = 360
　└ スクレイピング出力
　└ 出力結果のデータ入力

1950 min → 35h → 5day → 1week
</pre>