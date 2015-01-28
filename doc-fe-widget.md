##### widget

* 功能：调用模板组件，渲染输出模板片段。
*  使用： {%widget $id%}
* 用法：在模板中调用某个模板组件
```html
{%html framework="home:static/lib/mod.js"%}
    {%head%}
       <meta charset="utf-8"/>
       {*通过script插件收集加载组件化JS代码*}
       {%script%}
            require.async("home:static/ui/B/B.js");
       {%endscript%}
    {%endhead%}
    {%body%}
        {%require "home:static/index/index.css"%}
        {%widget "home:widget/A/A.tpl"%}
    {%endbody%}
{%endhtml%}
```
页面输出为：
![](http://fex-team.github.io/fis-framework-site/assets/images/fis-plus/tpl6.jpg)