WEPT 尽最大可能使用官方的 service 层和 view 层代码，为了支持热更新等功能，对源码进行了一些改动：

### `ViewBridge.js` 对应官方 `/app.nw/app/dist/inject/jweixindebug.js` 文件

* 使用 parent.postMessage 在 iframe 之间通讯（官方使用的是 contentScript 方式）

``` diff
55c55
<       o.comefrom = "webframe", o.webviewID = A.webviewID, o = JSON.parse(JSON.stringify(o)), window.postMessage(o, "*")
---
>       o.comefrom = "webframe", o.webviewID = A.webviewID, o = JSON.parse(JSON.stringify(o)), window.parent.postMessage(o, "*")
371c371
<       o = JSON.parse(JSON.stringify(o)), window.postMessage(o, "*")
---
>       o = JSON.parse(JSON.stringify(o)), window.parent.postMessage(o, "*")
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

``` diff
14a15
> 
197c198
<         t.to = "backgroundjs", t.comefrom = "webframe", t.command = "COMMAND_FROM_ASJS", t.appid = a, t.appname = u, t.apphash = s, t.webviewID = l, window.postMessage(t, "*")
---
>         t.to = "backgroundjs", t.comefrom = "webframe", t.command = "COMMAND_FROM_ASJS", t.appid = a, t.appname = u, t.apphash = s, t.webviewID = l, window.parent.postMessage(t, "*")
207c208
<         e.to = "contentscript", e.comefrom = "webframe", e.webviewID = l, window.postMessage(e, "*")
---
>         e.to = "contentscript", e.comefrom = "webframe", e.webviewID = l, window.parent.postMessage(e, "*")
438a440,441
>         onCompassChange: [],
>         onAccelerometerChange: [],
666c669
<         a.open(u, t.url, !0), a.onreadystatechange = function() {
---
>         a.open(u, '/remoteProxy', !0), a.onreadystatechange = function() {
676a680
>         a.setRequestHeader('X-Remote', t.url)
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