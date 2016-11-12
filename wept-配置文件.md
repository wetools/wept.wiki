wept 0.4.2 版本中添加了代理配置的支持，开发者可以在项目根目录下添加 `wept.json` 文件启用代理。
该配置文件在请求时动态读取，所以修改后无需重启 wept 服务。

`wept.json` 配置示例如下：

``` json
{
  "proxy": {
    "host": "localhost", // 默认 localhost
    "port": 8090 // 默认 80
    "proxyAuth": "user:password", // 可选 basicAuth
    "headers": { // 可选请求头部 
      "User-Agent": "Node"  
    }
  }
}
```

详情可参考 https://github.com/koichik/node-tunnel 这个模块。
