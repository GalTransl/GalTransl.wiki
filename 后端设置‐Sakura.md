需要对接Sakura，可以在config.yaml找到如下设置项

```yaml
  Sakura:
    endpoint: http://127.0.0.1:8080
```

* 替换`endpoint: `后的内容为启动Sakura后的请求地址，本机部署的话，一般不用修改。

* [SakuraLLM翻译后端本机部署](https://github.com/SakuraLLM/Sakura-13B-Galgame/wiki/llama.cpp%E4%B8%80%E9%94%AE%E5%8C%85%E9%83%A8%E7%BD%B2%E6%95%99%E7%A8%8B)

* [白嫖Kaggle平台部署](https://github.com/SakuraLLM/Sakura-13B-Galgame/wiki/%E7%99%BD%E5%AB%96Kaggle%E5%B9%B3%E5%8F%B0%E9%83%A8%E7%BD%B2%E6%95%99%E7%A8%8B)，每周可以白嫖30小时。这时候需要把endpoint修改为第11步`log的第一行会出现一个address：xxxx`中显示的地址。