## 常见问题

### 环境配置

#### 如何后台运行

linux系统可以使用nohup，执行如下命令，

```bash
nohup node dist/dispatch.js &
```
但是使用nohup只是后台运行，不会在服务器发生错误时自动重启，没有完善的日志管理和运维，所以推荐使用pm2来进行管理，pm2也是默认npm start所采用的服务运行方式。

```bash
npm start
```

默认start脚本就会自动通过pm2来执行PRODUCTION生产模式的服务

#### pm2的常用命令

查看运行的服务列表
```
pm2 list
```

重启
```
pm2 restart [服务名|ID|ALL]
```

暂停
```
pm2 stop [服务名|ID|ALL]
```

删除
```
pm2 delete [服务名|ID|ALL]
```

实时查看日志
```
pm2 logs
```

PM2的日志存储位置
```
~/.pm2/logs
```