### 启动Yog2项目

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