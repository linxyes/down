# 抖音无水印视频下载工具

一个零依赖的纯静态网页，粘贴公开的抖音分享链接或整段分享文案，即可解析并下载无水印视频、图集原图、实况（Live Photo）、封面与背景音乐。可直接部署到 GitHub Pages。

参考交互设计：[MeowClip 抖音无水印下载](https://meowclip.com/zh-CN/douyin)

## 功能

- 自动识别 `v.douyin.com` 短链、`douyin.com/video/...` 完整链接及含链接的分享文案（只把提取出的 URL 发给解析服务，不上传文案全文）
- 解析无水印视频直链、图集原图、实况图片与视频、封面、背景音乐、标题文案、作者、画质、时长与文件大小
- 一键下载 MP4（以作品标题命名，流式读取并显示进度与大小），封面、MP3、图集同样按标题命名保存
- 下载无响应或浏览器拦截时，自动提供「复制直链」「浏览器打开保存」兜底，可在浏览器新标签页右键「视频另存为」或长按保存
- 页面内预览播放、复制无水印直链与新窗口打开直链
- 内置 5 个来自 GitHub 开源项目的公益解析接口自动轮询容错（覆盖 3 个独立服务后端），可在页面「解析接口设置」中填写自己的接口
- 手机端适配，无需注册、无需 Cookie、无需后端

## 使用

打开 GitHub Pages 页面（或本地直接双击 `index.html`）：

1. 在抖音 App 中打开公开作品 → 分享 → 复制链接（整段分享文案也可以）
2. 粘贴到输入框，点击「解析并下载」
3. 解析成功后点击「下载无水印视频」保存以标题命名的 MP4；若浏览器未出现下载记录，点「复制直链去浏览器保存」或右上角「新窗口打开」，在浏览器中另存为

## 部署到 GitHub Pages

本仓库已包含 `index.html`：

1. 进入仓库 **Settings → Pages**
2. **Build and deployment → Source** 选择 `Deploy from a branch`
3. 分支选择 `main`、目录选择 `/ (root)`，保存
4. 等待约 1 分钟，访问 `https://linxyes.github.io/down/`

## 解析接口

内置接口均来自 GitHub 开源项目公开部署的公益服务，按以下顺序轮询（支持 CORS 跨域，无需 Cookie / API Key）：

| 顺序 | 接口 | 来源项目 | 说明 |
|---|---|---|---|
| 1 | `https://api.bugpk.com/api/svparse` | [jiuhunwl/short_videos](https://github.com/jiuhunwl/short_videos) / [BugPk-Api](https://api.bugpk.com/) | 原画无水印，最稳定，支持视频/图集/实况 |
| 2 | `https://v.yuafeng.cn/api/douyin` | 冷雨 API（[QEdge-main](https://github.com/LengYu-cr/QEdge-main) 等项目中引用） | 独立后端；自动把完整链接归一化为 `iesdouyin` 分享链接 |
| 3 | `https://api.bugpk.com/api/douyin` | [jiuhunwl/short_videos](https://github.com/jiuhunwl/short_videos) | 抖音原画主接口 |
| 4 | `https://api.bugpk.com/api/short_videos` | [jiuhunwl/short_videos](https://github.com/jiuhunwl/short_videos) | 多平台聚合解析入口 |
| 5 | `https://api.xhus.cn/api/douyin` | [Zakiaatot/dydownload](https://github.com/Zakiaatot/dydownload) 等项目中引用 | 独立后端兜底，偶有波动 |

所有接口统一采用 GET `?url=<分享链接>`，页面会自动适配以下常见响应格式（`code` 为 `200` 或 `0`）：

```json
{
  "code": 200,
  "data": {
    "type": "video",
    "title": "作品标题",
    "desc": "作品文案",
    "author": { "name": "作者", "avatar": "头像地址" },
    "cover": "封面图地址",
    "url": "无水印视频直链",
    "video": "无水印视频直链（冷雨 API 字段）",
    "images": [],
    "live_photo": [],
    "music": { "title": "", "url": "" }
  }
}
```

公共接口可能随时波动；如全部失效，可在页面的「解析接口设置」中替换为自己的兼容接口。页面只把提取出的 URL 发送给接口，不上传分享文案全文或任何账号信息。

## 已知限制

- 私密、已删除、需登录、年龄或地区受限的内容无法解析
- 仅获取平台未附加水印的可用资源，不会移除创作者嵌入画面的字幕、贴纸、标志或特效
- 部分浏览器或内嵌预览会拦截自动下载，此时请使用「复制直链去浏览器保存」在浏览器打开后另存为
- 请勿提交账号密码、Cookie 或验证码

## 免责声明

本工具仅供个人学习与研究使用，不存储任何作品数据。解析出的视频、图文、音乐等内容的著作权归原平台及创作者所有，请仅在获得授权或合理范围内使用，并自行承担相应法律责任。
