M3U8-Downloader是基于Electron框架开发的一款可以下载、播放HLS视频流的APP，功能特点如下：

| 功能                  |       支持 |
| :-------------------- | ---------: |
| HLS协议点播源         |          ✓ |
| 自定义Http协议头下载  |          ✓ |
| 自定义KEY和IV解密     |          ✓ |
| 本地M3U8文件下载      |          ✓ |
| HLS协议直播源         |          ✓ |
| 标准 AES-128-CBC加密  |          ✓ |
| 标准 AES-196-CBC加密  |          ✓ |
| 标准 AES-256-CBC加密  |          ✓ |
| 非标准 AES-\*-CBC加密 | ㄨ(可定制) |

<div align="center">
	<br>
	<img width="739" src="https://github.com/HeiSir2014/M3U8-Downloader/blob/master/resource/HLSDownloadShow-3-1.gif?raw=true" alt="M3U8-Downloader">
	<br>
</div>
<div align="center">
	<br>
	<img width="739" src="https://github.com/HeiSir2014/M3U8-Downloader/blob/master/resource/HLSDownloadShow-3-2.gif?raw=true" alt="M3U8-Downloader">
	<br>
</div>

<div align="center">
	<br>
	<img width="739" src="https://github.com/HeiSir2014/M3U8-Downloader/blob/master/resource/HLSDownloadShow-4.gif?raw=true" alt="M3U8-Downloader">
	<br>
</div>

# 流程原理图

---

<div align="center">
	<br>
	<img width="1024" src="https://github.com/HeiSir2014/M3U8-Downloader/raw/master/resource/flowchart.png" alt="M3U8-Downloader">
	<br>
</div>

---

# 获取M3U8视频地址

在chrome浏览器打开视频网页，按下F12,页签点击到Network页面，在Filter框里输入"m3u8",然后按F5刷新页面，如果网页里的视频使用的是HLS源，就可以在这里捕获到视频流地址，然后选中右键 Copy -> Copy Link Address.
提供m3u8源地址，下载并无损转码Mp4文件

[自定义头添加-视频教程](https://player.bilibili.com/player.html?aid=498666070&bvid=BV1QK411n7VJ&cid=206827525&page=1)

# 运行源码

### NodeJS开发环境搭建

安装NodeJs最新版，[NodeJs Download](http://nodejs.cn/download/)

### Clone 代码

在任意文件夹下新建一个文件夹存放代码，并执行以下命令

```
cd newdir

git clone https://github.com/HeiSir2014/M3U8-Downloader.git .
```

### Package 依赖安装

```
npm install
```

系统 ffmpeg 要求

本项目不再使用内置的 ffmpeg-static，需要用户系统预先安装 ffmpeg 并添加到 PATH 环境变量。

```bash
# Ubuntu/Debian
sudo apt install ffmpeg

# macOS (使用 Homebrew)
brew install ffmpeg

# Windows
# 下载 ffmpeg 并将其添加到系统 PATH
```

解决ssl证书问题

```
#bash
export NODE_TLS_REJECT_UNAUTHORIZED=0

#fish
set -x NODE_TLS_REJECT_UNAUTHORIZED 0

#或者在npm install 命令后面添加 --strict-ssl=false
```

### 运行M3U8-Downloader

```
npm start
```

### 打包发布

```
//windows 平台打包
npm run pack-win

//mac 平台打包
npm run pack-mac

```
