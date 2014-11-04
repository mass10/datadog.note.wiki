##環境

- CentOS 6.5 (minimal based)

#####操作

https://app.datadoghq.com からログインし、[Integrations] -> [Agent] から OS を選択する。   
   
ここで表示されたものを下記のようにターミナルに貼り付けるだけ。

```
# DD_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx bash -c "$(curl -L https://raw.githubusercontent.com/DataDog/dd-agent/master/packaging/datadog-agent/source/install_agent.sh)"
```
   
Dashboards を見るとホストが追加されている。

##メモ

- 初回インストール時はサービスの停止に失敗するが無視してよい。念のためサービスを停止する操作が入っているのだと想像する。   
