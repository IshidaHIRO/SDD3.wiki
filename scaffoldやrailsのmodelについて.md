## 概要
今回DB周りの開発で得た知見などをまとめておきます。

## TIPS

### scaffold概要
* [授業ページ](https://github.com/ychubachi/collaborative_development/blob/master/slides/collaborative_development.org#第6章-dbを使うアプリの開発と継続的統合)

### scaffoldを使用したモデル（テーブル）の生成や削除のコマンド
### ローカルやheroku上のDBへのマイグレーション
* [#90](https://github.com/IshidaHIRO/SDD3/pull/90)
* [#116（カラムの追加・削除）](https://github.com/IshidaHIRO/SDD3/issues/116)

### 生成されたモデルを使用してDBのデータを使用する
* モデル生成時点で基本的なCRUD処理のメソッドは生成済みでそれを用いる
* 参考ソース： [4287ae0](https://github.com/IshidaHIRO/SDD3/commit/4287ae0d91e5fff631cb4de9d2e90c23dcbd8424)
* メソッド例
  * all：テーブル全抽出
  * where：条件を指定して抽出
  * [その他（Rails4まとめ - Modelのクエリ -）](http://qiita.com/merrill/items/8ec158953cb4c2715c7b)

### その他TIPS
* 主キーは基本的に自動でカラム「id」が作成されるが、明示的に指定することも出来る  
[Rails4 db:migrateでid以外のカラムにプライマリキーの設定を行う](http://blog.takanabe.tokyo/2014/11/30/47/)
* railsのモデル作成時に指定可能なカラム型が定まっている（DBMSの違いを吸収してくれる）  
[Railsドキュメント - railsコマンド(rails)](http://railsdoc.com/rails)
* Travisからherokuへ自動デプロイする場合は.travis.ymlにマイグレーションコマンドの追記が必要  
[Heroku Deployment - Running Commands](https://docs.travis-ci.com/user/deployment/heroku/#Running-Commands)
* 1対多のリレーション指定にはhas_manyとbelongs_toを使用する  
[Rails4で1対多のリレーションをモデルに実装する](http://ruby-rails.hatenadiary.com/entry/20141203/1417601540)