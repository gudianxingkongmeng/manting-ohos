# manting-ohos

一个 HarmonyOS NEXT 的广播听书软件 ——「漫听时光」（bundleName `com.manting.fmradio`）的公开资源仓库：托管**推荐插件清单**与插件源文件，同时为以后放 App 源码预留位置。

App 通过下面的 raw 地址读取推荐清单（无需登录、纯静态）：

```
https://raw.githubusercontent.com/gudianxingkongmeng/manting-ohos/main/plugins/plugins.json
```

> 国内网络访问 `raw.githubusercontent.com` 可能不稳定（实测有被 RST / 连接超时的情况）；App 已做失败提示与重试，也可在「插件管理 → 推荐源地址」里换成镜像/自定义地址。
>
> 实测可用的 jsDelivr 镜像（内容与本仓库 `main` 分支一致）：
>
> ```
> https://cdn.jsdelivr.net/gh/gudianxingkongmeng/manting-ohos@main/plugins/plugins.json
> ```
>
> 注意：镜像只解决「清单本身」的读取；清单里每个源文件的 `url` 指向 raw，若当前网络封 raw，安装单个源时仍会失败。此时可把 `url` 换成对应镜像地址（`https://cdn.jsdelivr.net/gh/gudianxingkongmeng/manting-ohos@main/plugins/native/xxx.json`），App 安装时会按内容嗅探，不受域名影响。

## 目录层级

```
manting-ohos/
├── app/                       # 以后放 App 源码（本次留 .gitkeep，暂为空）
├── plugins/
│   ├── plugins.json           # 推荐清单（App 读这个 raw）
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
      "url": "https://raw.githubusercontent.com/.../plugins/native/youting.json",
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
| `url` | 是 | 规则原文直链（本仓库 raw、任意 https 直链，或 App 内置 `rawfile://...`） |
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

1. 新增规则：放到 `plugins/native/<ascii-name>.json`，并在 `plugins.json` 里加一项（`name` 必须唯一）。
2. 修改已有规则：直接覆盖同名文件（文件名即稳定标识，**不要改名**，否则 App 会当成新插件再装一份）。
3. 提交并 push 到 `main`；App 下次进入「插件管理」或点「重试」即可看到新清单。

## 免责声明

- 本仓库内容**仅供学习与技术研究**，不得用于商业用途。
- 所有音频、文字、图片等内容版权归原站点 / 中央广播电视总台等权利人所有；本项目不存储、不分发任何音视频内容，仅提供规则描述（URL、字段映射）。
- 请遵守目标站点的服务条款与当地法律法规；因使用本仓库内容产生的任何后果由使用者自行承担。
- 若相关权利人认为内容侵权，请提 Issue，我们会尽快删除对应规则。
