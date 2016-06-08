# AWS IoT と elasticsearch service で可視化

## AWS IoT

- データフローとAWSサービスのマッピング(福井さんのss)
- MQTTSとHTTPS

### 概要
- IAMロールの作成
- AWS IoTポリシーの作成
- "モノ"の作成
- 証明書の作成、ポリシーの割り当て、"モノ"の割り当て
- ルールの作成

- 用語とか多いのでとりあえず動かすために最低限必要なものから

## Amazon Elasticsearch Service

- フルマネージドなelasticsearchサーバ。kibanaもセットで構築してくれる
- CloudSearchがあるのに。。。
- ドメインという単位で作成する
- VPCは？
- Cloudwatchログを投入できる
- version 1.5.2
- VPC対応してないのでアクセスポリシー頑張る


### 作成

- 10分くらいかかる…


### plugin

- Kibana 3
- Kibana 4
- jetty
- cloud-aws
- kuromoji
- icu

### 注意すること

- バージョンがちょっと古い
- プラグイン入れれない
- kuromojiは入ってるけどユーザー辞書はダメ
- VPC未対応

## 個人でIoTをやっているときに困ること
* ラズパイは勢いで買った
* センサーも勢いで買った
* ブレッドボードもなんとなく接続できた
* データを