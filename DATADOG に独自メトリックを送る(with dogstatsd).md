##準備

[Get Started with Datadog](http://docs.datadoghq.com/) → [2. Dive into Metrics!](http://docs.datadoghq.com/guides/metrics/) → Setup にあるが、

```
# easy_install dogstatsd-python
```

これだけ。

##送信方法(Python)

同ページにあるとおり。

```
from statsd import statsd
statsd.increment('メトリックのキー文字列')
```
