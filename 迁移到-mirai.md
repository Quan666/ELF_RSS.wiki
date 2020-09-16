### 前提：已经按照部署流程部署好 ELF_RSS （当前只有win10下的教程，后续补上Linux的）



## 方法一（此方法并不完美）
### 准备工作
1. 下载 [MiraiOK](https://cdn.jsdelivr.net/gh/Quan666/CDN@master/file/Mirai/miraiOK_windows_386.exe) 
2. 下载 插件 [Mirai Native](https://cdn.jsdelivr.net/gh/Quan666/CDN@master/file/Mirai/plugins.rar)
### 开始
1. 运行 miraiOK_windows_386.exe 文件，之后会生成一堆文件，关闭软件
2. 将 plugins.rar 文件解压并覆盖生成的文件中对应目录
3. 再次运行 miraiOK ，此时在 'plugins\MiraiNative\data\io.github.richardchien.coolqhttpapi\config' 会生成 cqhttp 的配置文件
4. 将原本酷Q中 cqhttp 的配置文件复制到 'plugins\MiraiNative\data\io.github.richardchien.coolqhttpapi\config' 下覆盖
5. 再次运行 miraiOK 根据提示输入 login qq号 密码
6. 到此基本就迁移完毕

## 方法二
### 准备工作
1. 下载 [MiraiOK](https://cdn.jsdelivr.net/gh/Quan666/CDN@master/file/Mirai/miraiOK_windows_386.exe) 
2. 下载 插件 [cqhttp-mirai](https://github.com/yyuueexxiinngg/cqhttp-mirai/releases/download/0.2.1/cqhttp-mirai-0.2.1-all.jar)
### 开始
1. 运行 miraiOK_windows_386.exe 文件，之后会生成一堆文件，关闭软件
2. 将 cqhttp-mirai-xxx.jar 目录 `plugins\` 下
3. 再次运行 miraiOK ，此时在 'C:\Users\elf\Desktop\mirai\plugins\CQHTTPMirai' 下会生成 名为 `setting.yml` 的配置文件
4. 修改 `setting.yml` 文件，具体可参考[cqhttp-mirai](https://github.com/yyuueexxiinngg/cqhttp-mirai) 这里给出我的配置：

```
# Debug日志输出选项
debug: false
# 要进行配置的QQ号 (Mirai支持多帐号登录, 故需要对每个帐号进行单独设置)
'qq号':
  # HTTP 相关配置
  http:
    # 可选，是否启用HTTP API服务器, 默认为不启用, 此项开始与否跟postUrl无关
    enable: true
    # 可选，HTTP API服务器监听地址, 默认为0.0.0.0
    host: 0.0.0.0
    # 可选，HTTP API服务器监听端口, 5700
    port: 5700
    # 可选，访问口令, 默认为空, 即不设置Token
    accessToken: ""
    # 可选，事件及数据上报URL, 默认为空, 即不上报
    postUrl: ""
    # 可选，上报消息格式，string 为字符串格式，array 为数组格式, 默认为string
    postMessageFormat: string
    # 可选，上报数据签名密钥, 默认为空
    secret: ""
  # 可选，反向客户端服务
  ws_reverse:
    # 可选，是否启用反向客户端，默认不启用
    - enable: true
      # 上报消息格式，string 为字符串格式，array 为数组格式
      postMessageFormat: string
      # 反向Websocket主机
      reverseHost: 127.0.0.1
      # 反向Websocket端口
      reversePort: 8080
      # 访问口令, 默认为空, 即不设置Token
      accessToken: ""
      # 反向Websocket路径
      reversePath: /ws
      # 可选, 反向Websocket Api路径, 默认为reversePath
      reverseApiPath: /api
      # 可选, 反向Websocket Event路径, 默认为reversePath
      reverseEventPath: /event
      # 是否使用Universal客户端 默认为true
      useUniversal: true
      # 反向 WebSocket 客户端断线重连间隔，单位毫秒
      reconnectInterval: 3000
    - enable: false # 这里是第二个连接, 相当于CQHTTP分身版
      postMessageFormat: string
      reverseHost: 127.0.0.1
      reversePort: 9222
      reversePath: /ws
      useUniversal: false
      reconnectInterval: 3000
  # 正向Websocket服务器
  ws:
    # 可选，是否启用正向Websocket服务器，默认不启用
    enable: true
    # 可选，上报消息格式，string 为字符串格式，array 为数组格式, 默认为string
    postMessageFormat: string
    # 可选，访问口令, 默认为空, 即不设置Token
    accessToken: ""
    # 监听主机
    wsHost: "0.0.0.0"
    # 监听端口
    wsPort: 6700

```

5. 再次运行 miraiOK 根据提示输入 login qq号 密码
6. 到此基本就迁移完毕


## 方法三（go-cqhttp）
### 准备工作
1. 下载 [go-cqhttp](https://github.com/Mrs4s/go-cqhttp/releases) 
### 开始
1. 解压并运行 go-cqhttp.exe 文件，之后会生成一堆文件，关闭软件
2. 修改 config.json 文件，参考配置如下：
其中 “uin” 是QQ号、password是QQ密码

```
{
	"uin": 123456789,
	"password": "123456789",
	"encrypt_password": false,
	"password_encrypted": "",
	"enable_db": true,
	"access_token": "",
	"relogin": {
		"enabled": true,
		"relogin_delay": 3,
		"max_relogin_times": 0
	},
	"_rate_limit": {
		"enabled": false,
		"frequency": 1,
		"bucket_size": 1
	},
	"ignore_invalid_cqcode": false,
	"force_fragmented": true,
	"heartbeat_interval": 0,
	"http_config": {
		"enabled": true,
		"host": "0.0.0.0",
		"port": 5700,
		"timeout": 0,
		"post_urls": {}
	},
	"ws_config": {
		"enabled": true,
		"host": "0.0.0.0",
		"port": 6700
	},
	"ws_reverse_servers": [
		{
			"enabled": true,
			"reverse_url": "ws://127.0.0.1:8080/ws/",
			"reverse_api_url": "ws://127.0.0.1:8080/ws/api/",
			"reverse_event_url": "ws://127.0.0.1:8080/ws/event/",
			"reverse_reconnect_interval": 3000
		}
	],
	"post_message_format": "string",
	"debug": false,
	"log_level": ""
}
```
3. 再次运行 go-cqhttp
4. 到此基本就迁移完毕


## 常见问题/及解决办法
1. 待添加