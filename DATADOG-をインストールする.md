##環境

- CentOS 6.5 (minimal based)

#####操作

https://www.datadoghq.com からログインし、[Integrations] -> [Agent] から OS を選択する。   
   
ここで表示されたものを下記のようにターミナルに貼り付けるだけ。実際は上記の画面に表示された文字列を貼り付けること。下記が最新とは限らない。

```
# DD_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx bash -c "$(curl -L https://raw.githubusercontent.com/DataDog/dd-agent/master/packaging/datadog-agent/source/install_agent.sh)"
```
   
Dashboards を見るとホストが追加されている。

##メモ

- 初回インストール時はサービスの停止に失敗するが無視してよい。念のためサービスを停止する操作が入っているのだと想像する。   
