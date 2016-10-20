因为官方开发工具的接口实现部分并不能直接拿来使用，所以 WEPT 提供了自己实现。目前已经实现了所有的 API 接口。

WEPT 尽最大努力兼容小程序的官方接口，如果你发现哪个接口有问题，请提 [issue](https://github.com/chemzqm/wept/issues)。

具体接口实现状态如下：

* ✓ 微信登录：目前返回同官方工具无 appid 状态一致，为模拟返回
* ✓ 获取用户信息接口：返回测试用数据
* ✓ 发起支付：目前实现的是没做任何判定的模拟接口
* ✓ 设置界面标题
* ✓ 标题栏加载动画
* ✓ 页面跳转
* ✓ 下拉刷新 onPullDownRefresh & stopPullDownRefresh
* ✓ 创建动画
* ✓ 创建 Canvas 绘画
* ✓ 获取手机网络状态：默认返回 `WIFI`
* ✓ 获取手机系统信息：除 version 和 model 字段外，其它从浏览器解析
* ✓ 监听重力感应数据：支持 Safari mobile 等移动浏览器调试
* ✓ 监听罗盘数据：支持 Safari mobile 等移动浏览器调试
* ✓ request 请求接口
* ✓ websocket 接口
* ✓ 上传、下载文件：临时文件路径为 blob url，可以传给下载和预览接口
* ✓ 保存文件
* ✓ 选择/预览图片
* ✓ 选择视频
* ✓ 录音 API
* ✓ 音频播放控制
* ✓ 背景音乐控制
* ✓ 获取当前位置
* ✓ 使用原生地图查看位置
* ✓ storage 同步 API
* ✓ storage 异步 API

