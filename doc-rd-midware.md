##### 中间件管理

中间件管理在Yog2中是通过http插件实现，你可以通过配置http插件来调整中间件的加载顺序

```javascript
module.exports.http = {
    middleware: [
        'favicon',
        'compression',
        'static',
        'responseTime',
        'cookieParser',
        'bodyParser',
        'log',
        'ral',
        'views',
        'methodOverride',
        'dispatcher',
        'notFound',
        'error'
    ]
};
```

其中所有的名称实际上都是对应的相应的插件，比如log插件、ral插件等，而类似favicon等插件，因为功能比较单一，并且仅在中间件环节使用，我们将这些插件直接内置在了[http插件](https://github.com/fex-team/yog2-kernel/tree/master/plugins/http/middleware)中，并没有独立暴露。

> Yog2中，为了提供更方便的中间件配置能力，会将中间件也封装为一种特殊的插件，这类插件的编写与普通插件的编写略有不同。

以一个最简单的中间件插件为例

```javascript
module.exports.responseTime = function(app, conf){
    return function(){
        app.use(require('response-time')(conf));
    };
};
```

中间件插件的特别之处在于它将返回一个函数而不是直接执行中间件的初始化，HTTP插件将会调用返回的函数，而在这个函数中，你可以通过 app.use实现中间件的加载。
