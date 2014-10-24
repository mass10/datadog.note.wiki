##はじめに

DATADOG には基本的な計測機能とグラフが最初から備わっているが、やはり独自のメトリックを作成してグラフ化したい。これを実現するために「Agent Check」という仕組みが提供されている。公式ドキュメントに書いてあることだが、ちょっと紹介しておきたいので簡単に記録しておく。

##準備

下のようにファイルを配置する。.py には ```HelloCheck(AgentCheck)``` というクラスと ```def check(...)``` というメソッドを書く。

```
/etc/dd-agent/checks.d/hello.py
/etc/dd-agent/conf.d/hello.yaml
```

##テスト

```
# /etc/init.d/datadog-agent configtest
```

※この yaml にタブ文字は禁止

##始動

datadog-agent を起動しておけば、定期的にこのチェックを実行してくれる。実装はメモリに乗るため、編集した後は再起動が必要であることに注意。

```
# service datadog-agent start
```
