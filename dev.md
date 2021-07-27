# 作業手順
## テスト用ファイルの作成
- 研究管理システムをマイドライブにコピーする
- ツール > スクリプトエディタ > プロジェクトの設定　からスクリプトIDをコピーする
- /research_management/.clasp.jsonをテキストエディタで開く
- スクリプトIDを書き換えて保存する
## ソースとスプレッドシート連携設定
下記コマンドをうつとGoogleの認証画面が出るので認証を行う。うまくいかなければ"Authorize clasp by visiting this url"のURLをブラウザにコピペして再度試す。
```
node_modules/.bin/clasp login
```
node_modules/.bin/clasp push
```
既にマニフェストファイルが存在する場合はoverwriteする。

# ローカル開発環境設定（この通りでうまく行くかは…）
## 事前作業
- Xcode, コマンドラインツールをインストール
- homebrewを更新
```
brew upgrade
```
## nodenvをインストール
```
brew install nodenv
```
## .zshrcにinit設定
※.zshrcはホームディレクトリにあると思います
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
nodenv/nodenv： Manage multiple NodeJS versions.  
https://github.com/nodenv/nodenv