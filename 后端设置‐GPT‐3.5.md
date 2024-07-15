需要对接GPT-3.5，可以在config.yaml找到如下设置项

```yaml
backendSpecific:
  GPT35: # GPT3.5 API
    tokens: # api key列表
      - token: sk-aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
        endpoint: https://api.openai.com # OpenAI API请求的域名，使用转发或第三方API时修改
    defaultEndpoint: https://api.openai.com # 默认 API 端点，一般不修改
    rewriteModelName: "" # 强制使用指定的模型型号，一般不修改
```

* 替换`token: `后的内容为你的openai key。
* 如果使用第三方中转，替换`endpoint: `后的内容为中转的URL。
* `rewriteModelName`可以修改使用的模型为GalTransl指定的模型以外的型号，一般不用修改。
   
   
&ensp;&ensp;&ensp;&ensp;一般推荐使用第三方api转发项目，因为官方api对速率限制严重：   
* [GPT-API-free](https://github.com/chatanywhere/GPT_API_free)，这是一个openai api的第三方代理，提供每小时60次请求的**免费API**。   
* [GPT水龙头](https://faucet.openkey.cloud/)，每24小时可领取一个 $1.00 令牌用于开发测试 AI 产品   
* 一些收费api转发项目，例如：[MAX-API](https://api.7xnn.cn/register?aff=WF6H)、[happy api](https://ngedlktfticp.cloud.sealos.io/register?aff=ldwV)等等，以上只是举例，更多中转可以谷歌，本项目不担保它们的稳定性及可用性。   
