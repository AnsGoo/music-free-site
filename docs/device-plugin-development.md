# 设备插件开发

> 设备插件用于把**厂商私有协议的智能音箱**（小米 / 小爱、以及后续的其他品牌）接入 MusicFree，让它们和 DLNA 设备一样出现在投屏列表里，接受播放 / 音量 / 状态控制。本页面向插件作者，讲清设备插件的架构、线协议、manifest 契约和打包发布流程。
>
> 设备插件自 **V1.2.9.3** 起提供，首个官方示例是小米音箱。若你只是想**使用**设备插件，请看 [设备](/device)；若要开发 **WASM 刮削 / 搜索类插件**，请看 [插件开发](/plugin-development)。

相关文档：[插件开发（WASM）](/plugin-development) · [设备（使用侧）](/device) · [插件注册表](/plugin-registry) · [第三方插件合集](/plugin-collection) · [发布日志](/changelog)

## 1. 设备插件是什么

MusicFree 的插件分两类，机制完全不同，不要混为一谈：

| 对比项 | 刮削 / 搜索插件 | 设备插件 |
| ------ | --------------- | -------- |
| 运行形态 | Extism WASI **WASM**，跑在宿主进程内 | **独立进程**，通过 stdin/stdout 通信 |
| manifest | `type: scraper` | `type: device`、`entry.kind: process` |
| 用途 | 元数据刮削、封面歌词、歌单导入、远程搜索 / 下载 / 试听 | 接入私有协议音箱，桥接成投屏设备 |
| 接口 | WASM 导出函数 + JSON 信封 | 换行分隔的 JSON-RPC 2.0 帧 |
| 开发语言 | 能编译到 WASM 的语言（Go / Rust / AssemblyScript / C） | **任意语言**，只要实现线协议 |

### 核心原则：协议是约定，不是依赖

引擎和插件之间**只有一份线协议约定**——文档化的 JSON 帧格式，不是可 import 的共享库。两边各自持有协议实现，**没有 import 关系、没有共享模块、没有 `replace`**。一致性的唯一来源是本协议文档。

| 部分 | 位置 | 职责 |
| ---- | ---- | ---- |
| 引擎 | `backend/internal/deviceplugin/` | 进程监管、manifest 校验、zip 安全安装、配置 / 密钥持久化、设备发现、状态缓存、把插件设备桥接成 `cast.CastDevice` |
| 插件 | 如 `plugin/mf-plugin-device-xiaomi/` | 具体协议实现（小米 Mina 云 API + ubus 等），把控制命令翻译成厂商调用 |

工作模型沿用 Music Assistant 的「provider 拥有协议、controller 拥有玩家」：插件只负责协议与控制面，设备身份、状态合并、队列与命令路由由引擎的 `cast.Manager` 统一处理。

```mermaid
flowchart LR
    UI["Web UI / 播放器"] --> ENG["引擎 cast.Manager<br/>backend/internal/deviceplugin"]
    ENG <-->|"stdin/stdout<br/>JSON-RPC 帧"| PLG["设备插件进程<br/>任意语言"]
    PLG <-->|"厂商私有协议"| CLOUD["厂商云端 / 局域网设备"]
    ENG -->|"注册为 CastDevice"| CAST["投屏设备列表"]
```

## 2. 从零开发一个插件（快速开始）

1. **新建独立项目**，实现第 3～7 节的线协议。**不需要 import 引擎或任何 SDK**（Go 可参考 `plugin/mf-plugin-device-xiaomi/internal/rpc/`）。
2. **实现方法集**：`initialize` / `discover` 与播放控制方法；发现设备时发 `registerDevice`，状态变化发 `updateState`。
3. **提供 `manifest.json`**（`type=device`、`entry.kind=process`）与打包脚本，打成以插件名为顶层目录的 zip。跨平台交付时把各平台二进制放进 `bin/<goos>/<goarch>/` 并在 `entry.platforms` 里列出（见 [§11 打包与发布](#build-and-release)）。
4. **后台「插件 → 设备插件」上传并启用**，无需改动引擎或服务端源码。卡片显示运行 / 启动失败 / 未运行 / 未启用四种状态。

> 一个最小可用插件至少要实现：`initialize`、`discover`、`play`、`pause`/`resume`/`stop`、`shutdown`，并在 `discover` 中用 `registerDevice` 上报至少一个设备。登录（`auth.*`）与音量 / 进度查询是可选能力。

## 3. 线协议规范（权威约定）

进程间通过 stdin/stdout 上的**换行分隔 JSON-RPC 2.0** 双向通信。一帧 = 一个 JSON 对象 + `\n`；引擎侧**单行上限 1 MiB**。**stdout 只能写协议帧**，日志走 `log` 通知或 stderr——任何写进 stdout 的非协议内容都会破坏帧解析。

帧结构：

```json
{"jsonrpc":"2.0","id":1,"method":"play","params":{...}}        // call：有 id，期待响应
{"jsonrpc":"2.0","method":"registerDevice","params":{...}}     // notify：无 id，不响应
{"jsonrpc":"2.0","id":1,"result":{"ok":true}}                   // 成功响应
{"jsonrpc":"2.0","id":1,"error":{"code":-32601,"message":"..."}} // 错误响应
```

`id` 为整数；`params` / `result` 为 JSON 对象；错误对象含数字 `code` 和字符串 `message`。方向分四种：**引擎 → 插件的 call**（必须回响应）、**插件 → 引擎的 notify**（不回响应）、**插件 → 引擎的 call**（必须回响应），以及登录专用的 `auth.*`（见 [§5](#auth-login)）。

## 4. 引擎 → 插件（call，必须回响应） {#engine-to-plugin}

| 方法 | params | result |
| ---- | ------ | ------ |
| `initialize` | `{"config":{},"secrets":{},"externalURL":"","pluginID":""}` | `{"ok":true}`，**15 秒超时** |
| `discover` | `{}` | 期间用 `registerDevice` 推送设备 |
| `play` | `{"externalId","url","title","artist","album","coverUrl","duration","suffix","isPlaylist","tracks"?}` | `{"ok":true}` |
| `pause` / `resume` / `stop` | `{"externalId"}` | `{"ok":true}` |
| `seek` | `{"externalId","position"}`（`position` 单位秒，浮点） | `{"ok":true}` |
| `setVolume` | `{"externalId","volume"}`（浮点） | `{"ok":true}` |
| `getVolume` | `{"externalId"}` | `{"volume": 0.0}` |
| `getPosition` | `{"externalId"}` | `{"position": 0.0,"duration": 0.0}`（秒） |
| `getPlayState` | `{"externalId"}` | `{"playState":"playing\|paused\|stopped\|no_media\|transitioning"}` |
| `shutdown` | `{}` | `{"ok":true}`，随后进程自行退出（3 秒宽限后被强杀） |

`initialize` 的两个关键参数：`config` 是普通配置**加平台注入值**，`secrets` 是独立凭据库（见 [§9 配置表单](#form-config-device)）。每次启动（含登录成功后重启）都会重新下发，令牌类注入值不落盘。

`play` 的 `url` 来自后台「系统设置 → 外部服务 URL」拼接的直链，所以那个地址必须是音箱能直连的，**不能填 `localhost`**（详见 [设备 / 关键前提](/device)）。

## 5. 登录（auth.*） {#auth-login}

登录由**插件实现具体流程，引擎持有会话与落库**：插件只返回「挑战」描述，后台按类型渲染界面，插件永远不要给后台塞 HTML。

| 方法 | params | result |
| ---- | ------ | ------ |
| `auth.begin` | `{"sessionId","method","input":{...}}` | `{"state","challenge",...}` |
| `auth.poll` | `{"sessionId"}` | `{"state","challenge","secrets"?}` |
| `auth.submit` | `{"sessionId","input":{...}}` | `{"state","challenge"}` |
| `auth.cancel` | `{"sessionId"}` | `{"ok":true}` |

`state` ∈ `pending / waiting / done / failed / expired`。**只有 `done` 可以带 `secrets`**，且键必须落在 manifest 的 `auth.produces` 内（它是 `device.secretKeys` 的子集）。

### 5.1 challenge 的五种 kind

`challenge.kind` 是**封闭集合**，引擎在 `begin` / `poll` / `submit` 三处都会校验：

| kind | 字段 | 用途 |
| ---- | ---- | ---- |
| `qr` | `imageUrl`（首选，插件内联的图片）或 `qrText`（登录链接，**由前端编码成二维码**）、`hint`；`url` 可带原图链接 | 扫码登录 |
| `form` | `fields[{key,label,type}]`、`submitLabel` | 验证码、账号密码、Cookie 粘贴 |
| `wait` | `label`、`hint` | 需要在设备上按确认 |
| `message` | `text` | 纯提示 |
| `external` | `url` | 跳厂商授权页 |

未知 kind，或 `kind=qr` 却既没有 `imageUrl` 也没有 `qrText` / `url`，会话会被直接判 `failed`，错误消息里列出允许值。

### 5.2 必须遵守的约定

- **业务失败不要用 RPC error**。验证码错误这类要留在流程里：返回 `state:"waiting"` + `challenge.hint`。只有协议 / 环境错误才 `error`，引擎会把会话置 `failed` 并把消息透给用户。
- **二维码图片由插件取好、以 `data:` URI 内联**（`imageUrl`），不要让浏览器直接访问厂商域名。实测广告过滤 / 隐私清单会把 `account.xiaomi.com` 当跟踪域名拦掉，浏览器里带有的厂商 cookie 也可能让图片请求变成跳转——两者都表现为加载不出来的二维码。内联只占几 KB（帧上限 1 MiB），且不依赖用户浏览器环境。
- **只拿得到登录链接、拿不到图片**时，把链接放进 `qrText`：前端用 `qrcode` 在本地编码成 SVG 二维码（白底自带、暗色主题可扫），插件无需为出图引任何依赖。内联失败时退回 `imageUrl` 为原图链接，并把同一链接放进 `url`，前端会显示成可复制文本。
- **`auth.poll` 必须是纯状态读，不能等上游**。插件应自己在后台维持一条长轮询（`auth.begin` 里起 goroutine，一次一条连接，超时就重发），`auth.poll` 直接返回当前状态。若让宿主每次 poll 临时发起长轮询并按 RPC 预算中止，确认恰好落在被中止的请求上就会丢，表现为「手机上已确认、界面永远转圈」。`timeoutMs` 仍会下发，但只是兼容字段，插件可忽略。
- **每个插件实例只保留一个活跃会话**：再次 `begin` 会先 `auth.cancel` 旧会话，避免旧二维码在新会话里被确认。
- **`done` 之后**引擎校验 → 合并写入 secrets（不清空手工配置的其他键）→ **同步重启插件进程**，让 `initialize` 拿到新凭据；随后状态对前端可继续读（`GET /device-plugins/auth/status`）但不再变化。
- 轮询由**引擎**驱动，HTTP status 是纯读接口，前端多开页面也不会放大对上游的请求。
- 没有 `auth` 声明的插件不受影响，仍走手工填写 secrets。

```mermaid
sequenceDiagram
    participant U as 用户
    participant FE as 前端
    participant ENG as 引擎
    participant PLG as 插件进程
    participant C as 厂商账号服务
    U->>FE: 点「登录」
    FE->>ENG: auth.begin(sessionId, method)
    ENG->>PLG: auth.begin
    PLG->>C: 申请二维码（后台起长轮询）
    PLG-->>ENG: state=waiting, challenge(qr)
    ENG-->>FE: 渲染二维码
    loop 引擎驱动轮询
        FE->>ENG: GET auth/status
        ENG->>PLG: auth.poll
        PLG-->>ENG: 当前 state（纯读，不等上游）
    end
    U->>C: 扫码确认
    PLG->>C: 后台长轮询拿到凭据
    PLG-->>ENG: state=done, secrets{...}
    ENG->>ENG: 校验并合并写入 secrets
    ENG->>PLG: shutdown → 重启，initialize 收到新 secrets
```

## 6. 插件 → 引擎（notify / call） {#plugin-to-engine}

notify **不回响应**：

| 方法 | params |
| ---- | ------ |
| `registerDevice` | `DeviceDescriptor` 对象（见 [§7](#shared-objects)） |
| `unregisterDevice` | `{"externalId"}` |
| `updateState` | `StatePatch` 对象（见 [§7](#shared-objects)） |
| `log` | `{"level":"info\|warn\|error","message":""}` |

call **必须回响应**：

| 方法 | params | result |
| ---- | ------ | ------ |
| `getSecret` | `{"key":"serviceToken"}` | `{"value":"..."}`；密钥不存在时返回错误 code `-32004` |

错误码约定：`-32601` 未知方法、`-32602` 参数错误、`-32004` 密钥不存在、`-32000` 其他错误。

## 7. 共享对象字段 {#shared-objects}

`DeviceDescriptor`：

```json
{"externalId":"<稳定ID>","name":"","protocol":"","model":"","host":"","port":0,
 "capabilities":["play_url","volume"],"metadata":{}}
```

- `externalId` 必须**跨重启稳定**（序列号 / 云设备 ID / MAC），只有 `externalId`、`name` 必填。
- 引擎最终设备 ID = `<pluginID>:<externalId>`。

`StatePatch`：

```json
{"externalId":"","playState":"playing","volume":0.0,"position":0.0,"duration":0.0,"uri":"","online":true}
```

位置 / 时长单位为秒，`playState` 取 [§4](#engine-to-plugin) 表中的枚举值。

`online`（可选）是插件对设备可达性的判定：省略表示这次推送与可达性无关（纯播放状态更新）；显式给 `false` 会把设备标为 `offline`。**云协议类插件应当用它**——例如小米 `device_list` 会返回账号下所有绑定音箱（含云端已离线的），只按「出现在列表里」判在线，会让界面显示在线而点播必然失败。引擎收到可达性变化后会立即刷新投屏设备列表，且显式 `offline` 不会被 `discover` 覆盖成 `online`。

## 8. manifest 约束

### 8.1 必填与格式

- `name` 必须等于插件目录名，且匹配 `^[a-z][a-z0-9_-]{1,63}$`。
- `type` 必须为 `device`；`entry.kind` 必须为 `process`。
- `entry.cmd` 与 `entry.platforms` **二选一**（都缺省则校验失败）：
  - `entry.cmd`：相对插件目录的单个可执行文件路径（禁止路径穿越）。适合「从源码 build 出来指给引擎」的开发包，也是老包写法。
  - `entry.platforms`：`{"<goos>/<goarch>": "bin/<goos>/<goarch>/<binary>"}`。多架构包用它——每个值**必须在 `bin/` 下**（引擎按目录裁剪其它平台时保证不误删共用资源）。安装时只取自己 `GOOS/GOARCH` 对应的那份、跳过其余；包里没有当前平台则在**写入任何文件之前**拒绝，并报出该包支持的平台清单。
- `device.protocols` 非空；`device.configKeys` / `device.secretKeys` 声明需要的配置键与凭据键。
- `permissions.network` 声明需要访问的域名。

### 8.2 登录声明 `auth`（可选）

声明后后台才显示「登录」按钮：

```json
"auth": {
  "methods": [
    {"id":"qr","label":"扫码登录","description":"用米家 App 扫码","expiresIn":180}
  ],
  "produces": ["serviceToken","userId","passToken","deviceId","ssecurity"]
}
```

`methods[].id` 与 `name` 用同一套正则且不可重复；`expiresIn` 是会话存活秒数（缺省 5 分钟，设备插件**不校验上限**）。`produces` 里的每个键**必须同时出现在 `device.secretKeys`**，否则 manifest 校验失败——凭据只有一个白名单，登录只是写入它的第二条路径。

### 8.3 完整示例（小米音箱 manifest）

```json
{
  "name": "xiaomi",
  "title": "小米音箱",
  "version": "0.4.12",
  "type": "device",
  "icon": "icon.svg",
  "entry": { "kind": "process", "cmd": "deviceplugin-xiaomi" },
  "device": {
    "protocols": ["xiaomi_lan"],
    "capabilities": ["play_url", "pause", "resume", "stop", "volume", "state_push", "speak"],
    "configKeys": ["musicApiModels", "audioId", "voiceEnabled", "takeoverMode", "apiKey", "platformUser"],
    "secretKeys": ["serviceToken", "userId", "passToken", "deviceId", "ssecurity"]
  },
  "configInject": [{ "key": "apiKey", "platformKey": "library.token" }],
  "auth": {
    "methods": [
      {"id": "qr", "label": "扫码登录", "description": "用米家 / 小爱音箱 App 扫码", "expiresIn": 180}
    ],
    "produces": ["serviceToken", "userId", "passToken", "deviceId", "ssecurity"]
  },
  "permissions": {
    "network": ["api2.mina.mi.com", "userprofile.mina.mi.com", "account.xiaomi.com", "cn.account.xiaomi.com"],
    "secrets": ["serviceToken", "userId", "passToken", "deviceId", "ssecurity"]
  }
}
```

### 8.4 安装期校验

设备插件在安装时校验：`produces ⊆ device.secretKeys`、`configInject[].key` 已声明且 `platformKey` 非空、`methods[].id` 唯一非空、`formSpec.fields[].key` 唯一非空等。注意设备插件**没有**「表单 `secret:true` 键必须在白名单」这条安装校验——它是在**保存配置时跳过该键并告警**（日志 `secretPatch ignored an undeclared secret key`），凭据存不下来。完整的分类对照见 [插件开发 / §4.6 安装期校验](/plugin-development#auth-config-validate)。

## 9. 配置表单（formSpec） {#form-config-device}

设备插件与刮削插件用**同一套** `formSpec` 契约：控件类型、分组、联动 `visibleWhen`、校验 `rules`、凭据字段等完全一致，详见 [插件开发 / §3 图形化配置](/plugin-development#form-config)。这里只讲设备插件特有的三点：

- **凭据白名单在 `device.secretKeys`**（不是刮削插件的 `auth.secretKeys`）。表单里标 `secret:true` 的键、白名单、`auth.produces` 三处要对齐，否则凭据存不下来或登录写不进去。映射关系与排错见 [插件开发 / §4 认证方式与配置项的关系](/plugin-development#auth-and-config)。
- **普通配置键**建议列入 `device.configKeys[]`。后台把 config 与凭据合并成一个 JSON 文档（CodeMirror 高亮编辑），保存时按 `secretKeys` 拆开分别写入 `config.json` / `secrets.json`。
- **平台注入值 `configInject`**：形如 `{"key":"apiKey","platformKey":"library.token"}`，表示宿主启动时按 `library.token` 给 `apiKey` 填值——既不写用户配置，也不落盘，每次启动重新签发并轮换上一次的。表单里对应字段用 `source:"platform"` + 同一 `platformKey` 显示为只读，用户不要手填（会被覆盖）。`configInject[].key` 必须先在 `configKeys` / `secretKeys` 声明。

> 凭据键必须三处一致；设备插件对表单 `secret:true` 键的校验是「保存时跳过 + 告警」，排查时看服务端日志，而不是期待安装被拒。

## 10. 登录助手与凭据换发（以小米为例）

私有协议音箱通常需要账号凭据。为避免把密码交给服务端，凭据获取拆成**用户本地的独立登录助手**和**插件内部的静默换发**两部分：

```mermaid
flowchart LR
    A["用户电脑：登录助手<br/>（独立二进制）"] -->|扫码 / 轮询 / 换票| B["小米账号服务"]
    A -->|输出 serviceToken / userId /<br/>passToken / deviceId| C["用户粘贴到后台配置"]
    C --> D["服务端设备插件进程"]
    D -->|401 / 999 时用 passToken + deviceId 静默换发| B
```

- **登录助手是独立应用程序**，不是插件的子命令：在用户电脑上运行，输出含续期材料的凭据，密码从不落地、也不经过服务端。它按平台分别构建（macOS / Linux / Windows），不在服务端运行，也不参与 JSON-RPC 协议。
- **自动换发在插件进程内部实现**：共享的协议包（小米为 `internal/xiaomiauth`）由登录助手和插件共用，保证扫码换票与静默续期用同一份实现。插件检测 `401/999` → 换发 → 单次要重试，并发用 `refreshMu` + token 快照去重。
- **这套设计可复用**：登录交互放本地独立程序，长期续期放插件内部，服务端只持有 refresh 材料而非密码。本页 [§5 登录](#auth-login) 的 `auth.*` 是「插件内直接扫码」路径，与「本地助手 + 手工粘贴」是两种可选方案；V1.2.9.3 起小米已支持前者，用户无需再手工粘贴。

## 11. 多架构打包与发布 {#build-and-release}

### 11.1 多架构打包：制品必须与宿主环境匹配 {#multi-arch}

> ⚠️ 这是设备插件打包**最容易踩的坑**，务必认真对待：引擎是**独立进程插件**，二进制必须与运行它的宿主 `GOOS/GOARCH` 一致。一个 zip 要为**每个打算支持的平台各打一份**可执行文件，并在 `entry.platforms` 里逐一声明，键就是 `<goos>/<goarch>`，值必须落在 `bin/` 下。

ZIP 结构（顶层是插件名目录，内含 `manifest.json`、`icon` 等）：

```
xiaomi/
├── manifest.json          # entry.platforms 列出各平台，键 = <goos>/<goarch>
├── icon.svg
└── bin/
    ├── darwin/amd64/deviceplugin-xiaomi
    ├── darwin/arm64/deviceplugin-xiaomi
    ├── linux/amd64/deviceplugin-xiaomi
    └── linux/arm64/deviceplugin-xiaomi
```

对应的 manifest 声明（**打包时由 `cmd/genmanifest` 按实际产物生成**，不要手抄）：

```json
"entry": {
  "kind": "process",
  "platforms": {
    "darwin/amd64": "bin/darwin/amd64/deviceplugin-xiaomi",
    "darwin/arm64": "bin/darwin/arm64/deviceplugin-xiaomi",
    "linux/amd64":  "bin/linux/amd64/deviceplugin-xiaomi",
    "linux/arm64":  "bin/linux/arm64/deviceplugin-xiaomi"
  }
}
```

**安装时引擎如何匹配宿主**（源码 `backend/internal/deviceplugin/install.go`、`manifest.go`）：

- 以运行时 `GOOS/GOARCH`（大小写不敏感、去空格后拼成 `goos/goarch`）为键，在 `entry.platforms` 里**精确查找**当前宿主那一份；例如 Linux x86_64 宿主查 `linux/amd64`、Apple Silicon 查 `darwin/arm64`。
- 找到才继续：解压时**只解压宿主那一份**，其余平台的二进制目录会被裁剪跳过，避免为用不上的架构浪费几十 MB。
- **找不到就直接拒装**：在写入任何文件之前返回 `ErrUnsupportedPlatform`，明确列出「想要 `<宿主平台>`」和「本包支持的平台清单」。所以——

**发布前必须自查**：

1. 目标用户实际跑在什么平台（群晖 / 飞牛多为 `linux/amd64`，ARM NAS 是 `linux/arm64`，Mac 开发机是 `darwin/amd64` 或 `darwin/arm64`），这些都要有对应制品并声明。
2. `entry.platforms` 的**键必须是标准 `<goos>/<goarch>`**（如 `linux/arm64`），值必须在 `bin/` 下且无路径穿越，否则 manifest 校验失败。
3. 二进制要**按平台分别交叉编译**，不能把 x86 的二进制改名塞进 `arm64` 目录——架构不符会在启动时失败。
4. `entry.cmd`（单个可执行文件，老包 / 源码开发用）与 `entry.platforms`（多架构）**二选一**，不要同时用。

卡片图标写在 `manifest.icon`（单文件名，如 `icon.svg`），文件必须随包发布；宿主通过 `GET /rest/api/v1/device-plugins/:id/icon` 代读。不要指望前端按插件 id 内置品牌图——那等于让宿主替某个插件做决定。构建可参考 `mf-plugin-device-xiaomi/build.sh` + `cmd/genmanifest`（它会产出 `<name>/` 顶层目录的 zip、校验 ZIP 内 manifest 与平台二进制，并生成注册表条目）。

### 11.2 发布：走统一注册表 {#publish}

**设备插件和刮削插件共用同一份注册表、同一个插件商店**——条目用 `type` 区分：`scraper`（默认）是刮削 / 搜索插件，`device` 是设备插件。商店会按类型筛选展示，用户在同一处订阅 `registry.json`、一键安装两类插件。小米音箱在社区注册表里就是一条 `type=device` 的条目（见 [第三方插件合集](/plugin-collection)），并非另起炉灶。

发布有两条路径，**都汇入统一注册表**：

- **首选：Release Device Plugins 工作流**。在 `music-free` 仓库手动触发 **Release Device Plugins**（`device-plugin-release.yml`）：它扫描所有 `manifest.type == "device"` 的插件、执行各自 `build.sh`、校验 ZIP 内 manifest 与声明平台的二进制，然后**同时**发布两样东西到 `music-free-plugin` 仓库的一个 GitHub Release：
  - 形如 `xiaomi-0.4.12.zip` 的**安装包**；
  - 一份**自动生成的 `registry.json`**（`{"plugins":[...]}`，每条含 `type=device`、`download_url` 指向该 Release 的 ZIP）。
  - 用户订阅 `https://github.com/AnsGoo/music-free-plugin/releases/download/<tag>/registry.json` 即可在商店一键安装。前置条件：`music-free` 仓库配置 `secrets.PLUGIN_REPO_TOKEN`（对 `music-free-plugin` 有 `contents: write`）。完整细节见 [插件开发 / §11.2 设备插件发布](/plugin-development)。
- **也可：登记到常驻注册表**（社区 jsdelivr 或自建），按 [插件注册表](/plugin-registry) 的条目格式写一条 `type=device` 记录，`download_url` 指向可访问的 ZIP 直链；注意公共 CDN 有缓存，更新后需清一次（见 [插件开发 / §11.1](/plugin-development)）。

> 无论走哪条路径，都要在注册表条目里正确声明 `type=device`、`required`（如 `{"music-free":"^1.2.9"}`）与平台一致的 ZIP；用户也可绕过商店，下载 ZIP 后在「插件 → 设备插件」页手动上传安装（离线环境常用）。

## 12. 已知边界

- 进程插件目前只覆盖**控制面**（播放 / 暂停 / 音量 / 状态 / 播报）；长连接、离线缓存、语音识别由厂商侧或后续插件自行实现。
- 引擎只路由 [§4](#engine-to-plugin) 与 [§6](#plugin-to-engine) 列出的方法；插件自定义方法（如 TTS `speak`）不会透传，需扩展 cast 接口或通用 RPC 通道。
- 密钥由引擎以 `0600` 权限落盘，插件只能通过 `getSecret` 读取；不要把凭据写进 manifest 或源码。后台管理接口在编辑配置时会回显凭据值（仅管理员可见），生产环境务必保护管理接口的访问权限。
- 一个物理音箱同一时间应只有一个控制者，启用插件前请退出其他控制程序（xiaomusic / TrackFerry 等）。
- 后台「外部服务 URL」必须填音箱能直连的地址，不能填 `localhost` 或带网关前缀的地址，否则「投屏成功但没声音」（详见 [设备 / 关键前提](/device)）。
