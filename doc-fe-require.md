##### require
* 功能：通过静态资源管理框架加载静态资源。
* 使用 {% require $id%}
* 用法：在模板中如果需要加载模块内某个静态资源，可以通过require插件加载，便于管理输出静态资源

```html
{%html framework="home:static/lib/mod.js"%}
    {%head%}
       <meta charset="utf-8"/>
       {*通过script插件收集加载组件化JS代码*}
       {%script%}
            require.async("home:static/ui/B/B.js");
       {% endscript %}
    {%endhead%}
    {%body%}
        {%require "home:static/index/index.css" %}
        ...
    {%endbody%}
{%endhtml%}
```
页面输出为：
![](http://fex-team.github.io/fis-framework-site/assets/images/fis-plus/tpl5.jpg)