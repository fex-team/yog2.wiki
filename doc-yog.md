### Yog对象

Yog2暴露了一个名为 `yog` 的全局变量，方便一些系统功能的挂载和调用。

#### yog.dispatcher

`yog.dispatcher` 是Yog2的自动路由处理器，通过 `yog.dispatcher` 可以方便的获取App路由与执行器

```javascript
var commonRouter = yog.disptahcer.router('common');
var error = commonRouter.action('error');
error= yog.dispatcher.action('common/error');
```

它的应用场景有很多，最常用的有

##### 设置router别名

Yog2默认是以App的`fis-conf.js`中namespace配置为router名称，如果希望自动路由可以使用其他名称访问App，那么就需要在rootRouter中设置路由的别名

```javascript
router.use('/custom', yog.dispatcher.router('home'))
// http://www.example.com/custom => app/home/index/index.js
```

##### 设置appRouter

Yog2的自动路由是根据URL查找同名文件，如果有一些特别的URL希望更强的定制能力，那么可以通过appRouter进行设置

> appRouter可以在 `server/router.js` 中修改。

```javascript
module.exports = function(router){
    // request /spa/some/hefangshi = /spa/api.js
    router.get('/some/:user', yog.dispatcher.action('spa/api'));
};
```

##### Action调用

我们也可以在Action代码中直接调用其他Action进行页面请求处理，注意这里你甚至可以进行跨App的Action调用，但是这种能力的使用应该十分慎重，建议仅限定的其他App对Common App的调用。

```javascript
// spa/action/some.js
module.exports = function(req, res, next){
    yog.dispatcher.action('spa/api')(req, res, next);
};
```

#### yog.require

`yog.require` 提供了跨App的require能力。

对于跨App的调用，我们建议慎重使用，最好只限定在其他App对Common App的调用，Common App中可以存放一些通用的组件。

```javascript
// 通过yog.require 可以跨App调用其余模块的后端脚本
var util = yog.require('common/libs/util.js');
```

#### yog.log

`yog.log` 提供了日志记录能力

```javascript
yog.log.fatal('some fatal');
yog.log.warning('some warning');
yog.log.notice('some notice');
yog.log.trace('some trace');
yog.log.debug('some debug');
```

#### yog.ral

`yog.ral` 提供了后端API请求能力

```javascript
var r = yog.ral('SOME_SERVICE', {
    data: {
        id: 1
    }
});

r.on('data', function(data){
    console.log(data);
});

r.on('error', function(err){
    console.log(err);
});
```

Ral是一个后端资源统一请求层，最常见的场景是封装HTTP请求，它的特色在于实现了请求协议与数据打包协议的解耦，并且提供了负载均衡与超时、异常重试机制。更多的文档可以参考[node-ral](https://github.com/fex-team/node-ral)，百度产品线用户可以参考[yog-ral](http://git.baidu.com/fex/yog-ral/tree/master)。
