CentOS7+ChefでOpenStack(Kilo)を構築する

## なぜChef?
CentOSならPackstackのがお手軽だと思いますが、たまたま自分が使っていた構成管理ツールがChefだったからです。マニフェストとか新しく学習するのが面倒でした。。

## 準備
* ChefDK 0.9.0以上
* VirtualBox 4.6以上
* Vagrant 1.7.2

* cinder-volumesという名前でVGを作る

## 流れ
* ノード構成の決定
* ノードへのRoleの割り当て(openstack.rbの作成)
* environmentの作成
* 適用

## 今回の構成
swiftなしのController,Network,Computeの3ノード構成でやります

## 公式Cookbookについて
* リポジトリ構成
* パスワード変更

## レシピの適用方法
Chef-ServerやChef-zeroとかありますが、今回私は、Chef-provisioningとchef-provisioning-sshを利用しています。

## 何を変えたらいいのか分からない
* 自動化されているOpenStack構築方法に共通して言えるのがこの問題だと思います。

### サンプルattribute
細かい説明をすると長くなってしまうので以下の設定ファイルから読み取ってください。
ここの設定変えたいんだけどーと思ったらtemplateから遡れば関連するattributeを特定するとこができます。

### 

なんかインフラ構成がプログラマブルに扱えてる感じがしません？
並列実行も可能です。

### パスワードを変えたい
パスワードは Chef の databags という機能を使っており、デフォルトはmypassになってます。変更したいときは以下のようにコマンドを実行してください。
ceilometerを入れるときは

```
knife solo data bag create user_passwords openstack --secret-file .chef/encrypted_data_bag_secret
```

### ノードを分けたい
ロールで振り分けます。

### ロールについて
ロールがロールを内包していて、分かり難い構成になってます。

### dashboard