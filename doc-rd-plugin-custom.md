###### 用户插件

用户插件存放在Yog项目的plugins目录中，插件是有其严格的目录规范的

```
├─yog                 # Yog根目录
  └──plugins          # 用户插件目录
      └─userPlugins   # 插件目录
          └─index.js  # 插件入口
```

其中插件入口必须在一个文件夹中，并且名称必须为index.js。

相应的，插件的实现也有进一步要求

```javascript
module.exports.userPlugins = function(app, conf){
    
}

//默认配置
module.exports.userPlugins.defaultConf = {

}
```

app为yog.app对象，即Express的[app](http://expressjs.com/4x/api.html#application)
conf为插件的配置项
module.exports后的属性名就是插件的真实名称

文件夹名称并非插件的真实名称，但是一般我们会将插件名称与文件夹名称设置为一样方便维护。因此实际上你也可以在一个index.js中编写多个插件。

```javascript
module.exports.userPluginsA = function(app, conf){
    
}

module.exports.userPluginsB = function(app, conf){
    
}
```

插件也支持异步初始化

```javascript
module.exports.userPlugins = function(app, conf, cb){
    cb && cb();
}

module.exports.userPlugins.defaultConf = {

}
```