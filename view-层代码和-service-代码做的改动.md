WEPT 尽最大可能使用官方的 service 层和 view 层代码，为了支持热更新等功能，对源码进行了一些改动：

### `ViewBridge.js` 对应官方 `/app.nw/app/dist/inject/jweixindebug.js` 文件

* 使用 parent.postMessage 在 iframe 之间通讯（官方使用的是 contentScript 方式）
* 去除 parent == self 判定

``` diff
63c63
<       i.comefrom = "webframe", i.webviewID = f.webviewID, i = JSON.parse(JSON.stringify(i)), window.parent.postMessage(i, "*")
---
>       i.comefrom = "webframe", i.webviewID = f.webviewID, i = JSON.parse(JSON.stringify(i)), window.postMessage(i, "*")
362c362
<         A.isWeapp && (A.isAndroid || A.isiPhone) &&  window.__wxConfig && window.__wxConfig.window && window.__wxConfig.window.enablePullDownRefresh && (E = e, a(), r(), d())
---
>         A.isWeapp && (A.isAndroid || A.isiPhone) && window.parent === self && window.__wxConfig && window.__wxConfig.window && window.__wxConfig.window.enablePullDownRefresh && (E = e, a(), r(), d())
492c492
<       i = JSON.parse(JSON.stringify(i)), window.parent.postMessage(i, "*")
---
>       i = JSON.parse(JSON.stringify(i)), window.postMessage(i, "*")
```

### `view.js` 对应官方 `WeappVendor/WAWebview.js` 文件

* 官方版 DOMContentReady setTimeout 时间过长，改为 100ms
* 修复 `invokeCanvasToDataUrl_` 无法使用的 bug

``` diff
612c612
<         }, 1e3)
---
>         }, 100)
2502c2502
<       }), WeixinJSBridge.subscribe("invokeCanvasToDataUrl", function() {
---
>       }), WeixinJSBridge.subscribe("invokeCanvasToDataUrl" + t._canvasNumber, function() {
```

### `bridge.js` 对应官方 `app.nw/app/dist/weapp/appservice/asdebug.js` 文件

* 使用 parent.postMessage 在 iframe 之间通讯（官方使用的是 contentScript 方式）
* XMR 请求使用后台 /remoteProxy 转发
* 添加 onCompassChange & onAccelerometerChange 支持
* 去除域名和 tls 验证

``` diff
201c201
<         t.to = "backgroundjs", t.comefrom = "webframe", t.command = "COMMAND_FROM_ASJS", t.appid = a, t.appname = u, t.apphash = s, t.webviewID = f, window.parent.postMessage(t, "*")
---
>         t.to = "backgroundjs", t.comefrom = "webframe", t.command = "COMMAND_FROM_ASJS", t.appid = a, t.appname = u, t.apphash = s, t.webviewID = f, window.postMessage(t, "*")
211c211
<         e.to = "contentscript", e.comefrom = "webframe", e.webviewID = f, window.parent.postMessage(e, "*")
---
>         e.to = "contentscript", e.comefrom = "webframe", e.webviewID = f, window.postMessage(e, "*")
449,450d448
<         onCompassChange: [],
<         onAccelerometerChange: [],
674c672
<         s.open(f, '/remoteProxy', !0), s.onreadystatechange = function() {
---
>         s.open(f, t.url, !0), s.onreadystatechange = function() {
678d675
<             s.setRequestHeader('X-Remote', t.url)
779c776,783
<       return true
---
>       if (a["default"].isTourist() || !__wxConfig.urlCheck) return !0;
>       if (0 !== e.indexOf("https://")) return !0;
>       e = r(e);
>       var t = u[e];
>       if (void 0 === t) return u[e] = {}, !0;
>       var n = !1,
>         o = t.protocol;
>       return o && (o = o.replace("TLS ", ""), n = parseFloat(o) >= 1.2), n
796c800,818
<       return console.warn('WEPT 请求时不检查安全域名')
---
>       if (a["default"].isTourist()) return console.group(new Date + " 无 AppID 关联"), console.warn("工具未检查安全域名，更多请参考文档：https://mp.weixin.qq.com/debug/wxadoc/dev/api/network-request.html"), console.groupEnd(), !0;
>       if (!__wxConfig.urlCheck) return console.group(new Date + " 配置中关闭 URL 校验"), console.warn("开发者主动关闭 URL 检查，工具未检查安全域名"), console.groupEnd(), !0;
>       try {
>         var n = function() {
>           var n = [];
>           n = "download" === t ? u.NetworkConfig.DownloadDomain : "upload" === t ? u.NetworkConfig.UploadDomain : "webscoket" === t ? u.NetworkConfig.WsRequestDomain : u.NetworkConfig.RequestDomain;
>           for (var o = 0; o < n.length; o++)
>             if (e && 0 === e.indexOf(n[o])) return {
>               v: !0
>             };
>           var r = [];
>           n.forEach(function(e) {
>             r.push([e])
>           }), console.group(new Date + " 合法域名校验出错"), console.error(" " + e + " 不在以下合法域名列表中，请参考文档：https://mp.weixin.qq.com/debug/wxadoc/dev/api/network-request.html"), console.table(r), console.groupEnd()
>         }();
>         if ("object" === ("undefined" == typeof n ? "undefined" : i(n))) return n.v
>       } catch (o) {
>         return console.error(o), !1
>       }
```

## `service.js`  对应官方 `WeappVendor/WAService.js` 文件

* 添加 Reload 函数，局部变量：f l a s u
  * `f` 为所有页面对象缓存，查找 `delete f[e.webviewId]`
  * `l` 为当前页面对象缓存，查找 `l = {page: o, webviewId: t, route: e}`
  * `a` 为页面实例化函数，查找 `var o = new a.default(r, t, e);`
  * `s` 为通知模块，查找 `((0, s.warn)("Page route 错误",`
  * `u` 负责保存一些静态变量，查找 `(0, s.publish)(u.UPDATE_APP_DATA))`

* 保存之前的 url 参数到 `f` 数组内对象的 `__query__`

``` diff
2622c2622,2666
<       }, function(e, t, n) {
---
>       },
>       window.Reload = function (obj) {
>         var pages = __wxConfig.pages;
>         if (pages.indexOf(window.__wxRoute) == -1) return
>         f[window.__wxRoute] = obj
>         var keys = Object.keys(f)
>         var isCurr = l.route == window.__wxRoute
>         keys.forEach(function (key) {
>           var option = f[key];
>           key = Number(key)
>           var query = option.__query__
>           // current instance
>           var page = option.page
>           var route = option.route
>           // page created
>           if (route == window.__wxRoute) {
>             isCurr && page.onHide()
>             page.onUnload()
>             // create new page instance
>             var newPage = new a.default(obj, key, route)
>             newPage.__query__ = query
>             if (isCurr) l.page = newPage
>             option.page = newPage
>             newPage.onLoad(query)
>             if (isCurr) newPage.onShow()
>             window.__wxAppData[route] = newPage.data
>             window.__wxAppData[route].__webviewId__ = key
>             s.publish(u.UPDATE_APP_DATA)
>             s.info("Update view with init data")
>             s.info(newPage.data)
>             s.publish("appDataChange", {
>               data: {
>                 data: newPage.data
>               },
>               option: {
>                 timestamp: Date.now()
>               }
>             })
>             newPage.__webviewReady__ = true
>             newPage.onReady()
>           }
>         })
> 
>         console.info("Reload page: " + window.__wxRoute)
>       } ,function(e, t, n) {
2625a2670
>         var query = Object.assign({}, n);
2630a2676
>           __query__: query,
```