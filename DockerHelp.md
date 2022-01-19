# Docker Help

```
git clone https://github.com/ExpLangcn/WanLi.git && cd WanLi
docker build -t wangli:v1 . && docker run -it -v <path>:/wangli/logs wangli:v1 /bin/bash
```
### 注意 <path> 需要更改为本地logs文件夹的绝对路径！
```
python3 WanLi.py
```

直接运行程序即可使用，退出docker容器使用 **exit** 命令即可

再次进入WanLi容器 命令：

```
docker build -t wangli:v1 . && docker run -it -v <path>:/wangli/logs wangli:v1 /bin/bash
```
### 注意 <path> 需要更改为本地logs文件夹的绝对路径！

## 视频教程

**[WanLi -Scan Docker版本搭建教程](https://www.bilibili.com/video/BV173411Y7sb)**