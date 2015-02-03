### 工具安装

*node安装*：如果还没有安装 [node](http://nodejs.org) 请先安装 [node](http://nodejs.org).

*npm*：npm是nodejs的包管理工具。安装nodejs后，npm就自动一起安装了。

* 用nodejs写的模块都发布在npm上。[npm网站](https://www.npmjs.org/)
* 用户需要使用npm install命令来安装nodejs模块。更多npm使用，执行 npm -h 来查看
* ``由于npm经常被墙，安装yog2的时候会出现速度过慢，或者安装不上的问题`` 。
* 如果npm速度较慢，请考虑使用国内的npm镜像仓库[cnpm](http://cnpmjs.org/)代替npm, 在npm中可以通过 npm的 ``--registry`` 参数指定仓库：

例如： 

```bash
npm install <some npm module> -g --registry=镜像
```
* 百度内部则可以使用公司内镜像
  * --registry=http://npm.internal.baidu.com

*yog2安装*：node以及npm处理完毕，则可以开始安装yog2

```bash
npm install -g yog2
```