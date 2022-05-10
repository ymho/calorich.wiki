# issueの作り方
[ymho/calorich/issues](https://github.com/ymho/calorich/issues)にアクセスして、NEW ISSUEを押す。
![image](https://user-images.githubusercontent.com/26107646/167626396-a33edfac-084b-423a-ad91-9e1844c844b1.png)

Titleに「task:自分のやる作業」を書き、必要に応じてその下のテキストボックスに作業内容の説明を加える。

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


# ブランチの切り方
GitHubでも切れますが、[Pycharmから切る方法](https://github.com/ymho/calorich/wiki/Pycharm%E9%96%A2%E9%80%A3#%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%81%AE%E5%88%87%E3%82%8A%E6%96%B9)を書いています。