WEPT 0.3.0 引入一些新的功能，并对之前代码做了一些重构，为了不影响多数用户正常使用，先在 npm 发布测试版进行测试。

## 主要更新如下：

* 添加 支持刷新后导航到之前页面
* 添加 支持 app.json 中 navagation 配置和 tabBar 配置热加载
* 添加 使用 babel es2015 编译 JavaScript，支持 sourceMap，暂时无法禁用该功能
* 添加 支持小程序根目录做为 wept 命令参数
* 添加 静态文件 http 缓存支持，降低加载等待时间
* 添加 使用 growl 桌面提醒文件重加载
* 修复 绝对路径的 wxml template 无法引入 bug #26
* 改进 打包并且增量编译 service 层代码
* 改进 service 层 javascript 代码构建结果与官方 101400 一致
* 改进 使用 gulp 执行前后端代码构建任务
* 改进 高亮显示 app.json 找不到提醒
* 修改 Mac 下使用 -o 参数时才执行 Chrome 相关脚本打开页面
* 修改 右上角菜单的刷新改为返回首页，刷新当前页使用浏览器刷新即可

## 安装方法

    npm install wept@0.3.0-beta -g

安装完成后使用 `wept -V` 确定输出结果为 `0.3.0-beta 101400`

## bug & 意见反馈

推荐使用 github issues https://github.com/chemzqm/wept/issues
或者发送邮件到 chemzqm@gmail.com