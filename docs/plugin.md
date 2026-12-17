---
outline: deep
---

# MusicFree 插件

**插件是 MusicFree 的核心扩展机制**：平台搜索下载、元数据刮削、歌单导入、智能音箱接入等能力均由第三方插件提供，通过 [插件注册表](/plugin-registry) 订阅安装。插件分两类：

- **刮削插件（scraper）**：以 Extism WASI WASM 运行，提供搜索 / 下载 / 刮削 / 在线试听 / 扫码登录等能力。
- **设备插件（device）**：以独立进程运行，把厂商私有协议的智能音箱等设备接入投屏与语音点播。首个官方示例是小米音箱，见 [设备](/device)。

> 在线搜索与下载还有一套并列机制：**洛雪音源（LX Music）自定义 `.js` 脚本**，支持在线试听，不依赖 WASM 插件、两者互不影响。见 [洛雪音源](/lx-source)。

相关文档：[注册表](/plugin-registry) · [第三方插件合集](/plugin-collection) · [插件编排](/plugin-orchestration) · [插件开发](/plugin-development) · [设备](/device) · [洛雪音源](/lx-source)

## 插件提供的能力

| 产品能力               | 宿主接口 / 类型                                       | 典型插件                                    |
| ---------------------- | ----------------------------------------------------- | ------------------------------------------- |
| 在线搜索 / 下载入库    | `RemoteSearch`、`RemoteDownload`                      | `mf-plugin-gomusicdl` 等                    |
| 在线试听               | `RemotePlayURL`                                       | 支持试听的聚合类刮削插件                    |
| 平台扫码登录           | `AuthBegin`、`AuthPoll`、`AuthCancel`、`AuthProbe`    | 聚合类刮削插件（网易云 / QQ / 酷狗等）      |
| 单曲元数据、封面、歌词 | `ScraperSong`、`GetCover`、`GetLyrics`                | 网易云、QQ 音乐、MusicBrainz 等             |
| 专辑信息刮削           | `GetAlbumInfo`                                        | 同上刮削类插件                              |
| 艺术家信息与头像       | `GetArtistInfo`                                       | 同上刮削类插件                              |
| 歌单 URL 导入 / 同步   | `FetchPlaylist`                                       | `mf-plugin-netease`、`mf-plugin-qqmusic` 等 |
| 智能音箱 / 私有设备    | 设备插件（`type=device`，`entry.kind=process`）        | 小米音箱                                    |

后期与第三方平台的交互也将主要通过插件扩展；洛雪音源是另一条并列的音源接入路径。

> 在线试听与扫码登录都需要插件在清单中声明对应能力才会出现入口；服务端升级后老插件照常可用，只是看不到新按钮。详见 [发布日志](/changelog) 的 V1.2.10 一节。

![](/img/remote-seach.webp)

## 插件商店

插件商店展示已订阅注册表中的全部插件，按**刮削插件 / 设备插件**分标签页展示，支持安装、启用、配置与卸载。

- **订阅注册表**：在商店设置中添加一个或多个 `registry.json` URL，详见 [插件注册表](/plugin-registry)。
- **按类型筛选**：V1.2.9 起刮削插件与设备插件共用同一入口，可在顶部切换类型；设备插件也可单独在「设备插件」页上传 ZIP。
- **配置与登录**：V1.2.10 起，声明了 `formSpec` 的插件用**表单**（开关 / 下拉 / 单选 / 输入框等）代替原来的整段 JSON；声明了登录能力的卡片提供「登录」按钮扫码，凭据由服务端保管、不回显。设备插件的 API Key 由系统自动注入，无需手填。
- **常用注册表与插件说明**：见 [第三方插件合集](/plugin-collection)。

![](/img/plugin-store.webp)

---

## 插件编排

当多个插件实现同一类能力时，可在 **插件编排** 中为五个维度（基础信息、歌词、封面、专辑、艺术家）分别指定**有序插件链**，按链尝试直至命中。

- 远程搜索 / 下载、歌单导入**不走**五维编排，见各功能页说明。
- 详细规则、配置 JSON 与排错：见 [插件编排](/plugin-orchestration)。

![](/img/plugin-orin.webp)

---

## 快速开始

1. 确认已订阅所需 [注册表](/plugin-registry)（内置 + 可选社区）。
2. 在插件商店安装插件，填写配置项并启用。
3. 在 **插件编排** 中调整各维度插件顺序（可选）。
4. 在 [音乐管理](/music)、[歌单](/playlist) 等页面验证搜索、刮削或导入效果。

自行开发插件请参考 [插件开发](/plugin-development) 与示例仓库 [music-free-plugin](https://github.com/ansgoo/music-free-plugin)。
