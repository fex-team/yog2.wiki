###### 插件依赖

插件与插件质检是可以声明加载依赖的，举例来说，如果希望插件B在插件A加载后再执行，只需要调整插件的写法即可

```javascript
// plugins/A/index.js
module.exports.A = function(app, conf){
};
```

```javascript
// plugins/B/index.js
module.exports.B = ['A', function(app, conf){
}];
```

此处的语法与[async.auto](https://github.com/caolan/async#auto)保持一致