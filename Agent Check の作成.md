##準備

下のようにファイルを配置

```
/etc/dd-agent/checks.d/hello.py
/etc/dd-agent/conf.d/hello.yaml
```

##テスト

```
# /etc/init.d/datadog-agent configtest
```

※この yaml にタブ文字は禁止
