### App拆分

Yog2继承了FIS的项目拆分能力，但是在原有的前端项目拆分的能力上，更进一步的提供了**前后端一体App**的拆分能力，我们可以将一个功能模块的前后端代码在一个App中统一管理，从代码结构上推动功能模块之间松耦合，并且加快编译速度，减少分支合并工作，最终提高开发效率。

#### 目录规范

Yog2 App的目录规范可以结合 [创建一个Yog2 App](https://github.com/fex-team/yog2#%E5%88%9B%E5%BB%BA%E4%B8%80%E4%B8%AAyog2-app) 创建的目录进行了解

```
├─client                 # 前端代码
│  ├─page                # 前端页面
│  ├─static              # 前端非模块化静态资源
│  │  ├─css
│  │  └─js
│  └─widget              # 前端组件
├─fis-conf.js            # FIS编译配置
└─server                 # 后端代码
    ├─action             # Action是指MVC中的路由动作，处理页面请求
    ├─lib                # 可以存放一些通用库
    ├─model              # 可以存放一些数据层代码，如后端API请求等
    └─router.js          # AppRouter路由，用于处理自动路由无法满足的需求
```

#### App部署

通过yog2工具，你可以方便的将App部署至Yog2项目中(请事先初始化项目)

```bash
# project目录
cd home
# home目录
yog2 release -d ../yog #将home app发布至同级的yog目录中
cd ..
```

#### 图解App的拆分

App部署完毕后，请进入项目下的yog（后端环境）目录，对比该目录前后变化，会发现有如下四处变化：

![yog/app](https://raw.githubusercontent.com/leeethe/fis-doc/quest/static/img-yog2/yog-app.png)

![yog/static](https://raw.githubusercontent.com/leeethe/fis-doc/quest/static/img-yog2/yog-static.png)

![yog/view](https://raw.githubusercontent.com/leeethe/fis-doc/quest/static/img-yog2/yog-view.png)

![yog/conf](https://raw.githubusercontent.com/leeethe/fis-doc/quest/static/img-yog2/yog-conf.png)

![brainwash](https://raw.githubusercontent.com/leeethe/fis-doc/quest/static/img-yog2/brainwash.png)

综合上图，可以明显看到，App的整个目录结构被分别导出到了yog目录的app、static、views下的'home'目录中（*此例中的app初始化时命名为'home'*）。而在conf目录中，则出现了一个熟悉的文件map.json（此例中为'home-map.json'）, 如果不熟悉，建议移步[此处](http://fis.baidu.com/docs/more/fis-standard.html#依赖声明)，在使用Yog2之前，非常建议您事先对FIS工具有所熟悉。

Yog2的编译和部署与FIS的编译和部署语法完全一致，你甚至可以部署到远程测试机上而不是本机上使用，更多用法可以参考[FIS文档](http://fis.baidu.com/docs/api/fis-conf.html#deploy)