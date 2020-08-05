### 前提：已经按照部署流程部署好 ELF_RSS （当前只有win10下的教程，后续补上Linux的）

## 准备工作
1. 下载 [MiraiOK](https://cdn.jsdelivr.net/gh/Quan666/CDN@master/file/Mirai/miraiOK_windows_386.exe) 
2. 下载 插件 [Mirai Native](https://cdn.jsdelivr.net/gh/Quan666/CDN@master/file/Mirai/plugins.rar)

## 部署 Mirai
1. 运行 miraiOK_windows_386.exe 文件，之后会生成一堆文件，关闭软件
2. 将 plugins.rar 文件解压并覆盖生成的文件中对应目录
3. 再次运行 miraiOK ，此时在 'plugins\MiraiNative\data\io.github.richardchien.coolqhttpapi\config' 会生成 cqhttp 的配置文件
4. 将原本酷Q中 cqhttp 的配置文件复制到 'plugins\MiraiNative\data\io.github.richardchien.coolqhttpapi\config' 下覆盖
5. 再次运行 miraiOK 根据提示输入 login qq号 密码
6. 到此基本就迁移完毕

## 常见问题/及解决办法
1. 待添加