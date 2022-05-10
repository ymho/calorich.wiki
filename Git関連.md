# issueの作り方
[ymho/calorich/issues](https://github.com/ymho/calorich/issues)にアクセスして、NEW ISSUEを押す。
![image](https://user-images.githubusercontent.com/26107646/167626396-a33edfac-084b-423a-ad91-9e1844c844b1.png)

Titleに「task:自分のやる作業」を書き、必要に応じてその下のテキストボックスに作業内容の説明を加える。

***

# ブランチの切り方
GitHubでも切れますが、Pycharmから切る方法を書いています。

![image](https://user-images.githubusercontent.com/26107646/167626528-a43c4df8-0db6-45a1-9caa-979188f119cc.png)

1. 下のブランチ名をクリックして、「＋新規ブランチ」をクリックします。
2. ブランチ名（ブランチを切る前に作っているはずのissueと同じ名前）を設定します
![image](https://user-images.githubusercontent.com/26107646/167627044-7f3456a8-563a-4e41-bb1a-1299b49f72b6.png)
3. 「作成」を押します。チェックアウトするにチェックを入れていると、作ったブランチに自動で切り替わります。

***

# プルリクエストの投げ方
1. 「task/●●●●●●●」ブランチで作業（１回以上のコミット＆プッシュ）が**終わったら**、このブランチをdevブランチにマージ（元の枝に結合）します。
![スクリーンショット 2022-05-10 21 45 42](https://user-images.githubusercontent.com/26107646/167636613-9c60b5fa-6a12-4405-b63f-71f74059bb8d.png)
![スクリーンショット 2022-05-10 21 47 07](https://user-images.githubusercontent.com/26107646/167636644-bdea82bd-16bb-465e-9464-bfccc6474778.png)

2. GitHubで自分のブランチにアクセスすると、上のような状態になっているので、Pull Requestを作成します。
![スクリーンショット 2022-05-10 21 46 15](https://user-images.githubusercontent.com/26107646/167637494-34ff9c9c-e37c-48fd-8a17-cebb7d505e2f.png)
タイトル（基本的にはissueと同じ名前で、taskを無くした状態で大丈夫です）を記入して、作成内容、変更内容、修正内容等を簡単にコメントします。最後に、issueをクローズするので、「Close #N」（Nはissueの番号、**くれぐれも間違えないように**）と書く。

_注意！！！！画像では、`base:main < compare:task/●●●●●●●`になってますが、これは誤りです。全ての場合において、`base:dev < compare:task/●●●●●●●`です。_

3. 終わったら、Merge Pull Requestします。
![image](https://user-images.githubusercontent.com/26107646/167638733-68da70b1-ff4b-42b1-84ab-b83e5cec2d6c.png)

4. レビューがなされ、mergeが許可されたら、下記のようになります。
![スクリーンショット 2022-05-10 20 49 04](https://user-images.githubusercontent.com/26107646/167639183-9b713b47-00cb-4e96-8a35-2bbb09fe8285.png)
必要のなくなったブランチは、「Delete Branch」します。

