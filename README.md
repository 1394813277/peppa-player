# Peppa Player

一个面向内网 AList 资源的 Peppa Pig 网页播放器。项目本身只包含静态页面代码，字幕文件和视频文件不进入 Git 仓库，部署时单独放到服务器目录。

## 页面

- `list.html`：剧集列表页。页面会读取当前 HTTP 目录下的 `.srt` 文件，根据字幕文件名生成剧集列表。
- `peppa-player.html`：播放页。通过 `?episode=Peppa.Pig.S01E25.Not.Very.Well` 参数选择剧集，并按同名 `.srt` 加载字幕。

## 部署结构

当前内网部署目录：

```text
/Users/zhou/peppa-player/
├── list.html
├── peppa-player.html
├── Peppa.Pig.S01E25.Not.Very.Well.srt
└── ...
```

当前访问地址：

```text
http://192.168.50.3:8081/list.html
```

当前服务方式是静态文件服务，例如：

```bash
cd /Users/zhou/peppa-player
python3 -m http.server 8081
```

注意：服务器上还有其他 HTTP 服务，部署时需要选择未被占用的端口。当前使用 `8081`。

## 视频来源

播放页会根据剧集名拼接 AList WebDAV 视频地址。真实地址和账号密码放在本地 `config.js`，该文件不会提交到 Git：

```text
http://username:password@192.168.50.3:5244/dav/alist2/video/path/to/Peppa.Pig/Season%20XX/<episode>.mp4
```

复制 `config.example.js` 为 `config.js`，并改成你的真实 AList 根地址：

```js
window.PEPPA_PLAYER_CONFIG = {
  videoRootUrl: "http://username:password@192.168.50.3:5244/dav/alist2/video/path/to/Peppa.Pig/"
};
```

这是内网项目，服务器部署时可以在 `config.js` 里保留明文账号密码，以便手机浏览器直接播放。公开仓库不要提交真实账号密码。

## 字幕规则

- 播放页读取同目录下的 `<episode>.srt`。
- 字幕文件需要部署到服务器目录，但不提交到 Git。
- 当前字幕已经统一处理为 UTF-8，避免单引号等字符显示成乱码。
- 页面会优先按 UTF-8 解码，发现替换字符时尝试 `gb18030` 作为兜底。

## 播放器功能

- 上方播放视频，下方显示字幕；横屏时左侧视频、右侧字幕。
- 字幕随播放进度实时高亮。
- 点击任意字幕可跳转到对应时间。
- 支持每集独立字幕时间偏移，`-` / `+` 每次调整 `0.5s`，保存到浏览器 `localStorage`。
- 移动端禁用双指缩放和双击放大。
- 使用 Media Session API 做后台音频播放和锁屏控制的最佳努力支持。iOS Safari 是否持续后台播放仍取决于浏览器和系统策略。

## 本地开发

直接打开 HTML 可以查看结构，但列表扫描和字幕加载依赖 HTTP 目录服务。推荐本地或服务器目录下启动静态服务：

```bash
python3 -m http.server 8081
```

然后访问：

```text
http://127.0.0.1:8081/list.html
```

如果本地没有字幕文件，列表页不会显示剧集。

## Git 策略

仓库只跟踪项目代码和文档：

- `list.html`
- `peppa-player.html`
- `README.md`
- `.gitignore`
- `config.example.js`

以下内容不会提交：

- `config.js`
- `*.srt`
- `matched-subtitles/`
- `matched-subtitles-fixed/`
- `subtitle-match-report*.json`
- 视频和音频媒体文件
