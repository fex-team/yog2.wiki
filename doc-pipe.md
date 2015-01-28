### BigPipe

BigPipe的应用场景在于解决页面中某个模块的数据获取时间较长，但是又不希望这个模块阻塞其余模块快速渲染的需求。一般这种情况我们可以使用Ajax请求异步数据后通过前端模板渲染的方式解决，但是通过BigPipe我们可以在不增加额外请求的前提下利用Chunk输出来实现无阻塞的渲染。关于BigPipe更多的内容可以参考[Facebook网站的Ajax化、缓存和流水线](http://velocity.oreilly.com.cn/2010/index.php?func=session&name=Facebook%E7%BD%91%E7%AB%99%E7%9A%84Ajax%E5%8C%96%E3%80%81%E7%BC%93%E5%AD%98%E5%92%8C%E6%B5%81%E6%B0%B4%E7%BA%BF)

> 需要注意的是并不是所有场景都适合使用BigPipe，只有当一个页面需要向多个系统请求数据，并且后端系统无法提供一致的返回时间保证时，使用BigPipe才会有较大的性能提升。

使用Yog2可以方便的引入BigPipe能力，Yog2中BigPipe的最小单位是widget，我们只需要简单的将某个widget设置为BigPipe模式，再为其绑定数据获取模式就可以实现widget的BigPipe加载能力。

首先，可以直接部署DEMO来体验一下BigPipe的功能

```bash
# project目录
yog2 init spa
cd spa
yog2 release -d ../yog
```

在重启yog2后，访问 http://127.0.0.1:8080/spa 即可体验Yog2中的BigPipe能力

启用BigPipe只需要三个步骤

1. 确保 `/yog/conf/plugins/views.js` 中的 `bigpipe` 设置为true (默认属性)
2. 在引用widget时设置 `mode="async"` 开启Bigpipe模式

    ```tpl
    {% widget "spa:widget/bigpipe/bigpipe.tpl" id="bigpipe" mode="async" %}
    ```
    
3. 在action设置渲染数据时，绑定widget的数据获取方式

    ```javascript
    res.bigpipe.bind('bigpipe', function(cb){
        setTimeout(function(){
            cb(null, {
                bigpipeTime: (new Date()).toString()
            });
        }, 2000);
    });
    ```
