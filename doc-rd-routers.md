#### 自动路由
##### 默认配置

自动路由用于管理url与action之间的映射关系，默认的路由规则为

```text
http://www.example.com/home/index => app/home/action/index.js
http://www.example.com/home/doc/detail => app/home/action/doc/detail.js
```

如果上述规则没有匹配成功，会尝试匹配同名文件夹下的index.js，即

```text
http://www.example.com/home/index => app/home/action/index/index.js
http://www.example.com/home/doc/detail => app/home/action/doc/detail/index.js
```

##### 路由扩展

Yog2的自动路由是在Express的路由功能上扩展而来，因此Express路由提供的功能均可以在Yog2中使用。

###### rootRouter

rootRouter是用于管理Yog2项目的根路由，根路由可以请求发往App之前就进行干预。

> rootRouter可以在 `conf/plugins/dispatcher.js` 中修改

> router更多的使用方法可以参考 [Express文档](http://expressjs.com/4x/api.html#router)

你可以为一个app设置一个别名

```javascript
router.use('/custom', yog.dispatcher.router('home'))
// http://www.example.com/custom => app/home/action/index.js
```

你可以直接建立一个特殊的URL

```javascript
router.get('/somespecial', yog.dispatcher.action('home/doc/detail'))
// http://www.example.com/somespecial => app/home/doc/detail.js
```

你也可以在此处将router当成app使用，加载任意中间件

```javascript
router.use(function(req, res, next){
});
```

###### appRouter

appRouter用于管理进入App后的请求分发，可以理解为Express中的app，实际上功能也和Express中的App极为相似，在这里你可以加载App级别的中间件或者通用逻辑，也可以用于实现自动路由无法满足的URL设计需求。

> appRouter可以在 `server/router.js` 中修改。

> router更多的使用方法可以参考 [Express文档](http://expressjs.com/4x/api.html#router)

```javascript
module.exports = function(router){
    // you can add app common logic here
    router.use(function(req, res, next){
    });

    // also you can add custom action
    // request /spa/some/hefangshi
    router.get('/some/:user', router.action('api'));
    
    // or write action directly
    router.get('/some/:user', function(res, req){});

    // a restful api example
    router.route('/book')
        // PUT /cdcd/book/id
        .put(router.action('book').put)
        // GET /cdcd/book
        .get(router.action('book'));

    router.route('/book/id/:id')
        // GET /cdcd/book/id
        .get(router.action('book').get)
        // DELETE /cdcd/book/id
        .delete(router.action('book').delete);
};
```
