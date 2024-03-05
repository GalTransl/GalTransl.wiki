需要对接GPT-4，可以在config.yaml找到如下设置项

```yaml
  GPT4: # GPT4 API
    tokens:
      - token: sk-aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
        endpoint: ""
    defaultEndpoint: https://api.openai.com
    rewriteModelName: "" # 强制使用指定的模型型号，一般不修改
```

* 替换`token: `后的内容为你的openai key。
* 如果使用第三方中转，替换`endpoint: `后的内容为中转的URL。
* `rewriteModelName`可以修改使用的模型为GalTransl指定的模型以外的型号，一般不用修改。
   
   
&ensp;&ensp;&ensp;&ensp;一般推荐使用第三方api转发项目，因为官方api对速率限制严重：   
* [GPT水龙头](https://faucet.openkey.cloud/)，每24小时可领取一个 $1.00 令牌用于开发测试 AI 产品   
* 一些收费api转发项目，例如：[Keya api](https://api.keya.pw/register?aff=l4Y6)、[ai-zc](http://gpt.ai-zc.com/register?aff=vLP7)等，有很多，一般比官方定价便宜。**本项目不担保其他第三方转发的稳定性，建议充多少用多少**   
