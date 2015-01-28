#### 执行器与路由

#### 执行器

页面请求会经由路由转发至action处理，一般我们会在action中处理请求的参数，如querystring, cookie甚至upload files，然后将参数处理为数据层模块需要的参数格式，调用数据层模块获取数据后，指定后端模板和数据进行页面渲染。

> action均存放在 `server/action` 中。

示例：

```javascript
// /server/action/index.js
//引用数据层模块
var indexModel = require('../model/index.js');
//引用一些基础库
var util = require('../lib/util.js');

module.exports = function(req, res){
    //解析请求参数
    var id = req.query.id;
    indexModel.getProductByID(id, function(err, data){
        //异常处理
        if (err){
            next(err);
        }
        data.time = new Date(); //加工数据
        //渲染页面
        res.render('home/page/index.tpl', data);
    });
};
```