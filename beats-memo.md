# beats-memo

## 調べること

* 各種beatsのインストール方法、コンフィグ一覧、起動、停止方法
* コマンド一覧
* 実際に転送しているデータ一覧
* 現在サポートしている転送先

## 比較

* topbeat vs zabbix
* filebeat vs fluentd
* packetbeat vs tcpdump


## 評価
* ドキュメント通りの動作をするか、反映方法
* デフォルト動作の確認
    * topbeatの収集項目やfilebeatsの対象ログなど
    * root起動なのかな？
* 簡単な性能評価
    * プロセス自身のフットプリント
* 障害対策(途中で停止した場合の情報はどうなる？)
    * 送信先の停止、filebeat(tail)の継続性
* ユーザ視点での課題洗い出し


