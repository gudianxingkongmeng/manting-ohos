# manting-ohos

一个 HarmonyOS NEXT 的广播听书软件 ——「漫听时光」（bundleName `com.manting.fmradio`）的公开资源仓库：托管**推荐插件清单**与插件源文件，同时为以后放 App 源码预留位置。

App 通过下面的地址读取推荐清单（无需登录、纯静态）。**主用 jsDelivr CDN，raw 为备用**：

```
# 主用（默认）：jsDelivr 镜像，国内更稳定
https://cdn.jsdelivr.net/gh/gudianxingkongmeng/manting-ohos@main/plugins/plugins.json

# 备用：GitHub raw 直连
https://raw.githubusercontent.com/gudianxingkongmeng/manting-ohos/main/plugins/plugins.json
```

> **主用 jsDelivr，raw 为备。**
> - `plugins.json` 里的每个 `url` 都指向 jsDelivr（`https://cdn.jsdelivr.net/gh/gudianxingkongmeng/manting-ohos@main/plugins/native/xxx.json`），安装单个源同样走 CDN。
> - jsDelivr 对 `main` 分支有缓存（约 12 小时），刚 push 的改动可能稍晚生效；需要立刻生效时把地址里的 `@main` 换成 commit SHA，或临时改用 raw。
> - 国内网络访问 `raw.githubusercontent.com` 常被 RST / 连接超时（实测），因此 raw 只作备用。
> - App 侧已做**双向镜像回退**：请求 `raw.githubusercontent.com` 失败会自动换 `cdn.jsdelivr.net/gh/...@main/...`，反之亦然；两种形式都失败才报错，日志会打 `mirror fallback: <from> -> <to>`。
> - 也可以在「插件管理 → 推荐源地址」里填任意 https 直链（App 按内容嗅探，不依赖域名）。

## 目录层级

```
manting-ohos/
├── app/                       # 以后放 App 源码（本次留 .gitkeep，暂为空）
├── plugins/
│   ├── plugins.json           # 推荐清单（App 默认读 jsDelivr 镜像）
│   ├── native/*.json          # 原生源规则（16 个，均已实测可用）
│   ├── ssts/*.js              # ssts 脚本（暂时空，留 .gitkeep）
│   └── mf/*.js                # musicfree 脚本（暂时空，留 .gitkeep）
└── README.md                  # 本文件
```

- `app/`：预留位。后续把 HarmonyOS 工程（`entry/`、`AppScope/`、`hvigor*` 等）迁入，与插件清单同仓维护。
- `plugins/native/`：`native-audio` 规则（JSON），App 安装时会嗅探内容类型，与文件扩展名无关（这里统一用 `.json`）。
- `plugins/ssts/`、`plugins/mf/`：以后托管 ssts / musicfree 的 JS 脚本；目前为空，仅保留目录。

## plugins.json 字段

清单整体形如：

```json
{
  "version": 1,
  "updated": "2026-12-09",
  "plugins": [
    {
      "name": "有听网",
      "description": "听书站点，分类 / 搜索 / 章节 / 播放全链路",
      "url": "https://cdn.jsdelivr.net/gh/gudianxingkongmeng/manting-ohos@main/plugins/native/youting.json",
      "type": "native",
      "version": "1"
    }
  ]
}
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `name` | 是 | 展示名；App 也用它判断「是否已安装」 |
| `description` | 否 | 一行简介 |
| `url` | 是 | 规则原文直链。默认写 jsDelivr（`https://cdn.jsdelivr.net/gh/<owner>/<repo>@main/plugins/native/<file>.json`），raw 作备用；也支持任意 https 直链与 App 内置 `rawfile://...` |
| `type` | 否 | `native` / `mf` / `ssts` / `zip`，仅用于展示与文案，安装时按内容嗅探 |
| `version` | 否 | 规则版本，便于以后做升级提示（当前 App 不强校验） |

清单解析兼容 `{"plugins":[...]}`、`{"list":[...]}`、`{"sources":[...]}` 与裸数组。

## 原生规则文件映射表

源文件名已统一为 ASCII（原工程内中文名不利于 URL / 跨平台）：

| 仓库文件 | 原名（App 工程 rawfile/nativeaudio 内） | 源 |
|---|---|---|
| `plugins/native/youting.json` | `有听网-1793435187616.json` | 有听网 |
| `plugins/native/nianyin.json` | `念音听书-1793435156423.json` | 念音听书 |
| `plugins/native/yunting.json` | `网上云听-1793435200990.json` | 网上云听 |
| `plugins/native/quanwangting.json` | `全网听书电台.json` | 全网听书电台 |
| `plugins/native/diantaimi.json` | `diantaimi.audio.json` | 电台迷 |
| `plugins/native/radiobrowser.json` | `radiobrowser.audio.json` | RadioBrowser |
| `plugins/native/shuyin.json` | `shuyin.audio.json` | 书音FM |
| `plugins/native/lanren.json` | `lanren.audio.json` | 懒人听书 |
| `plugins/native/tingshuwang.json` | `tingshuwang.audio.json` | 听书网 |
| `plugins/native/jiongzei.json` | `jiongzei.audio.json` | 囧贼听书网 |
| `plugins/native/leting8.json` | `leting8.audio.json` | 乐听吧 |
| `plugins/native/pingshu5.json` | `pingshu5.audio.json` | 单田芳评书网 |
| `plugins/native/vbus.json` | `vbus.audio.json` | 声音巴士 |
| `plugins/native/xsmp3.json` | `xsmp3.audio.json` | 相声随身听 |
| `plugins/native/yuntu.json` | `yuntu.audio.json` | 云图有声 |
| `plugins/native/bookan.json` | `bookan.audio.json` | 博看有声 |

未收录（在 App 内已隐藏 / 规则失效）：米听书、央视听音、蜻蜓FM。工程内另有 `原创源合集.json`（多源合集，未经逐项实测）也暂未收录。

## 如何更新清单

1. 新增规则：放到 `plugins/native/<ascii-name>.json`，并在 `plugins.json` 里加一项（`name` 必须唯一；`url` 用 jsDelivr 形式 `https://cdn.jsdelivr.net/gh/gudianxingkongmeng/manting-ohos@main/plugins/native/<ascii-name>.json`）。
2. 修改已有规则：直接覆盖同名文件（文件名即稳定标识，**不要改名**，否则 App 会当成新插件再装一份）。
3. 提交并 push 到 `main`；App 下次进入「插件管理」或点「重试」即可看到新清单。
   - jsDelivr 对 `main` 有约 12 小时缓存，push 后立即验收可先看 raw（`https://raw.githubusercontent.com/gudianxingkongmeng/manting-ohos/main/...`），或把地址里的 `@main` 换成 commit SHA 强制刷新。

## 免责声明

- 本仓库内容**仅供学习与技术研究**，不得用于商业用途。
- 所有音频、文字、图片等内容版权归原站点 / 中央广播电视总台等权利人所有；本项目不存储、不分发任何音视频内容，仅提供规则描述（URL、字段映射）。
- 请遵守目标站点的服务条款与当地法律法规；因使用本仓库内容产生的任何后果由使用者自行承担。
- 若相关权利人认为内容侵权，请提 Issue，我们会尽快删除对应规则。
