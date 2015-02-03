## Yog2简介

Yog2是基于FIS框架的扩展能力开发的[众多解决方案](http://oak.baidu.com/)之一，如针对php的[fis-plus(fisp)](http://oak.baidu.com/docs/fis-plus)、针对java的[jello](https://github.com/fex-team/jello)以及针对Go语言的[Gois](http://oak.baidu.com/docs/gois/)等。Yog2则是针对node开发环境的前后端解决方案，不同于及针对node服务器端的[yog](http://oak.baidu.com/docs/yogurt)以及其相应的前端解决方案[yogurt](http://oak.baidu.com/docs/yogurt)，Yog2将传统的一站式开发分解为了Yog2基础环境（yog）和Yog2 App，Yog2基础环境将负责一些中间件初始化和基础环境工作，而Yog2 App则是对应的各个业务子系统，包含了具体的业务代码，这样良好地做到了开发中的前后端分离。
在使用Yog2之前，建议您事先对FIS工具有所熟悉。