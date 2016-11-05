##参照サイト
* ホームページ  
  https://www.postgresql.org/

* マニュアル  
  http://www.postgresql.jp/document/9.4/html/

##Postgresqlの起動方法
psql　で起動してもscaffoldで作成したテーブルが見れないが、    
bin/rails db　で起動すると見られる。   
bin/rails db　で起動すると、プロンプトがSDD3_developmentになる。


##バックスラ

|コマンド|実行結果|備考|
|:--|:--|:--|
|\dt|テーブル一覧を表示||
|\d テーブル名|テーブル構造を表示||
|\i sqlファイル名|sqlファイルの実行|[sqlファイルの実行を参照](#sqlファイルの実行)|
|\x|拡張表示。select文の結果を項目を縦にして表示する。||
|\q|終了||

##コマンド  
###1. create  
　①テーブルの作成  
　　create table テーブル名 (カラム名 データ型 [制約],カラム名 データ型　・・・);  
　　※制約は任意  
``` 
例）
create table posts (
  id serial primary key,
  title varchar(255) not null,
  body text check(length(body)) > 5,
  footer text ,
  is_draft boolean default TRUE,
  created timestamp default statement_timestamp()
);  
```
  ・制約  
    not null, unique, check, default, primary key  

###2. alter    
　①テーブル名の変更    
　　alter table 変更前の名前 rename to 変更後の名前    

　②カラム追加   
　　alter table テーブル名  add column 項目名 データ型 制約    

###3. drop  
　①テーブル削除  
　　drop table テーブル名    
　　例）drop table myposts    
 
##sqlファイルの実行  
1. sqlファイルの実行  
　sqlファイルに書いたコマンドを実行できる。  

``` 
 \i sqlファイル名     
 例）\i commands.sql  
```

commands.sqlの例（create文）   
```
create table posts (   
  id serial primary key,   
  title varchar(255)   
);     
```

##エラー対応
###db:migrateエラー
* Duplicateエラー     
` bin/rake db:migrate `
でマイグレートすると下記エラーが発生する   
```
rake aborted!
StandardError: An error has occurred, this and all later migrations canceled:

PG::DuplicateTable: ERROR:  relation "products" already exists
: CREATE TABLE "products" ("id" ser.....
```
* 解決方法    
テーブルがすでにあるのでいったん削除してから再度migrateする。   

1. bin/rails db
1. drop table テーブル名;
1. bin/rake db:migrate
