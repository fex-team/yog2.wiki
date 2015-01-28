#### uri
* 功能：定位线上资源，允许跨模块(project)。
* 属性值：name(调用文件目录路径)
* 是否必须：是
* 用法：在模板中调用某个模板组件

```html
{%html framework="home:static/lib/mod.js"%}
   {%head%}
       <meta charset="utf-8"/>    
   {%endhead%}
   {%body%}
        {%uri "home:static/css/bootstrap.css" %}
   {%endbody%}
 {%endhtml%}
```