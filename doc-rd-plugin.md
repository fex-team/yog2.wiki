#### 插件化启动

##### 启动初始化

Yog2提供了一个基于插件的启动器，在这个启动器中你可以执行一些服务初始化代码，也可以用来做一些中间件的管理工作。

```javascript
require('yog2-kernel');

var app = yog.bootstrap({
    rootPath: __dirname
}, function(){
    console.log('plugins load completed');
});
```

只需要指定Yog2的rootPath，Yog2启动器会自动加载Yog2自带的插件和用户自定义的插件，并根据插件间的依赖顺序进行初始化。