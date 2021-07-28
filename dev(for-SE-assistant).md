# 作業手順
## テスト用ファイルの作成
- Google Driveで、研究管理システムをマイドライブにコピーする。
- コピーしたファイルを開き、ツール > スクリプトエディタ > プロジェクトの設定　からスクリプトIDをコピーする。
- /research_management/.clasp.jsonをテキストエディタで開き、スクリプトIDを書き換えて保存する。
## ソースの修正
### ログイン
ターミナルでresearch_managementのディレクトリまで移動してから下記コマンドをうつとGoogleの認証画面が出るので認証を行う。  
うまくいかなければ"Authorize clasp by visiting this url"のURLをブラウザにコピペして再度試す。  
```
node_modules/.bin/clasp login
```
### GASへのソース反映
※既にマニフェストファイルが存在する場合はoverwriteする。  
```
node_modules/.bin/clasp push
```
### 修正開始
下記コマンドをうつ
```
yarn start
```
### 修正
srcフォルダの中のtsファイルをテキストエディタで開いて修正する。  
保存するとGASに自動でpushされるので、スクリプトエディタを開き直すなどして反映を確認する。  
デバッグや実行は通常のGASと同様に行う。  
### 修正終了
ctrl+cで止める。  
## 本番への反映
/research_management/.clasp.jsonを削除してyarn startする。  
問題がなければcommitしてGitHubにあげる。  
# ローカル開発環境設定（この通りでうまく行くかは…です…全部ターミナルでコマンドうつ感じです）
## 事前作業
- Xcode, コマンドラインツールをインストール、更新
- homebrewをインストール、更新
```
brew upgrade
```
## nodenvをインストール
```
brew install nodenv
```
## .zshrcにinit設定
※.zshrcはホームディレクトリにあると思います。これはターミナルからじゃなくテキストファイルで開いてコピペして保存で。  
```
eval "$(nodenv init -)"
```
## このリポジトリをclone
```
git clone git@github.com:nnh/research_management.git
```
## node.jsをインストール（バージョンは要確認）
```
node install 14.17.2
```
## yarnをインストール
```
npm i -g yarn
echo 14.17.2
nodenv rehash
yarn install
yarn upgrade
```
## 参考　　
- インストール端末    
![スクリーンショット 2021-07-27 15 58 08](https://user-images.githubusercontent.com/24307469/127115695-0036e16c-b23a-4589-beb1-ae2bd4ec23f2.png)   
- nodenv/nodenv： Manage multiple NodeJS versions     
https://github.com/nodenv/nodenv  
- npmとyarnのコマンド早見表 - Qiita  
https://qiita.com/rubytomato@github/items/1696530bb9fd59aa28d8. 