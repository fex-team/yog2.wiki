### 启动Yog2项目

完成环境的安装以及app的部署后便可以启动项目，启动方式依然分为两种方式，普通用户请直接使用默认启动：

#### 默认启动

```bash
# project目录
cd yog
npm i
node ./bin/www
```

#### Node一体化环境启动

此项仅适用于百度公司内部，用于安装线上Node基础环境，外部用户可以忽略，直接使用[默认启动](#%E9%BB%98%E8%AE%A4%E5%90%AF%E5%8A%A8)

```bash
# project目录
cd yog
npm i #执行过可忽略
./bin/yog_control start
```