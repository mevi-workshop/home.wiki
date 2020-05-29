## はじめに

- Remote Repository 作成直後のオペレーション
- Git flow ルールで複数人がファイルを更新する前提

## git clone

- Local Repository  
  ローカルリポジトリのディレクトリ名は任意で指定する。
  ```bash
  $ cd ~/git-local
  $ git clone https://github.com/mevi-workshop/home.git github.mevi-workshop.home
  Cloning into 'github.mevi-workshop.home'...
  warning: You appear to have cloned an empty repository.
  $ cd $_
  ```

## 識別情報の設定 【Recommendation】

コミットログに記録される `Author` 情報なので他の Repository と区別したい場合に設定します。

- global config(全 Repository)の確認
  ```bash
  $ git config --global --list | grep ^user
  user.name=<Hidden Name>
  user.email=<Hidden E-Mail>
  ```
- local config の設定
  現在の Repository に設定したい識別情報を指定します。
  ```bash
  $ git config --local --list | grep ^user
  <Not Match>
  $ git config --local user.name "k_sakurada"
  $ git config --local user.email "k_sakurada@mevi-workshop.local"
  $ git config --local --list | grep ^user
  user.name=k_sakurada
  user.email=k_sakurada@mevi-workshop.local
  ```

## 空コミット 【optional】

Repository だけ作ったけど今すぐ何か作業を開始する訳じゃない時のお作法。  
但し次章ですぐに `README.md` を作成するので実質意味はない。
- Initial commit
  ```bash
  $ git commit --allow-empty -m "#1: Initial commit"
  ```

## README.md の作成

スモールスタートで内容が1行の README.md を作成する。
- First commit
  ```bash
  $ echo "# Home: Mevi Workshop" >> README.md
  $ git add README.md
  $ git commit -m "#2: 1st commit"
  ```
## README.md を Push

- git push
  ```bash
  $ git push --set-upstream origin master
  ```

## develop ブランチの作成

feature ブランチの元となるブランチを作成します。これ以降は開発者が個別にファイルを更新する事が出来ます。
- git checkout & push
  ```bash
  $ git branch 
  * master
  $ git checkout -b develop 
  Switched to a new branch 'develop'
  $ git push --set-upstream origin develop
  ```

## Default branch の変更 【Optional】

[settings/branches](https://github.com/mevi-workshop/home/settings/branches) ページで
プルダウンから `develop` を選択し [Update] を押下する。
