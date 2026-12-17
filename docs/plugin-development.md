---
outline: deep
---

# MusicFree 插件开发

MusicFree 插件系统基于 [Extism WASI WASM](https://extism.org/) 实现。插件分两类：**刮削 / 搜索类插件**（WASM，本文档主线）与**设备插件**（独立进程，`type=device`、`entry.kind=process`，用于接入智能音箱等私有协议设备，见 [设备插件开发](/device-plugin-development) 与 [设备](/device)）。

> V1.2.10 新增三项能力，均需在 manifest 中声明才会出现入口：`RemotePlayURL`（在线试听）、`Auth*`（扫码登录）、`formSpec`（表单化配置）。详见 [§3 图形化配置](#form-config)、[§4 认证方式与配置项的关系](#auth-and-config)、§6、§7.9 与 §8。

相关文档：[插件介绍](/plugin) · [注册表协议](/plugin-registry) · [插件编排](/plugin-orchestration) · [第三方插件合集](/plugin-collection) · [发布日志](/changelog)

## 1. 开发前提

| 项       | 说明                                                             |
| -------- | ---------------------------------------------------------------- |
| 宿主     | MusicFree 服务器                                                 |
| 插件形态 | WASI WASM                                                        |
| 必需文件 | `manifest.json` + `entry.wasmPath` 指向的 `.wasm`                |
| 参考实现 | [music-free-plugin](https://github.com/AnsGoo/music-free-plugin) |

## 2. Manifest 规范

```json
{
  "name": "mf-plugin-demo",
  "title": "Demo Plugin",
  "version": "0.1.0",
  "author": "you",
  "repo": "https://example.com/repo",
  "icon": "icon.svg",
  "type": "scraper",
  "description": "Demo scraper plugin",
  "entry": {
    "wasmPath": "plugin.wasm",
    "exportedFunctions": {
      "scraperSong": "ScraperSong",
      "getCover": "GetCover",
      "getLyrics": "GetLyrics",
      "getAlbumInfo": "GetAlbumInfo",
      "getArtistInfo": "GetArtistInfo",
      "fetchPlaylist": "FetchPlaylist",
      "remoteSearch": "RemoteSearch",
      "remoteDownload": "RemoteDownload",
      "remotePlayUrl": "RemotePlayURL",
      "authBegin": "AuthBegin",
      "authPoll": "AuthPoll",
      "authSubmit": "AuthSubmit",
      "authCancel": "AuthCancel",
      "authProbe": "AuthProbe"
    }
  },
  "auth": {
    "secretKeys": ["netease_cookie"],
    "methods": [
      { "id": "netease_qr", "label": "网易云扫码", "expiresIn": 180 }
    ]
  },
  "formSpec": {
    "version": 2,
    "sections": [{ "key": "login", "title": "音源登录" }],
    "fields": [
      {
        "key": "netease_cookie", "label": "网易云 Cookie", "section": "login",
        "valueType": "string", "control": "password", "secret": true,
        "helpText": "也可在卡片上点「登录」扫码写入"
      }
    ]
  },
  "config": {
    "fields": {
      "apiKey": {
        "type": "string",
        "required": true
      }
    }
  }
}
```

**校验要点**

- `name`：`^[a-z][a-z0-9_-]{1,63}$`，且与插件目录名一致
- `entry.wasmPath`：相对路径，禁止 `..` 穿越
- `icon`：本地文件须为单文件名（无路径），可为远程 URL
- `exportedFunctions`：按实际实现的能力声明即可，未实现的键可省略

**`exportedFunctions` 映射**

| manifest 键      | WASM 导出名      | 说明           |
| ---------------- | ---------------- | -------------- |
| `scraperSong`    | `ScraperSong`    | 单曲元数据刮削 |
| `getCover`       | `GetCover`       | 获取歌曲封面   |
| `getLyrics`      | `GetLyrics`      | 获取歌曲歌词   |
| `getAlbumInfo`   | `GetAlbumInfo`   | 获取专辑信息   |
| `getArtistInfo`  | `GetArtistInfo`  | 获取艺术家信息 |
| `fetchPlaylist`  | `FetchPlaylist`  | 歌单解析       |
| `remoteSearch`   | `RemoteSearch`   | 远程搜索       |
| `remoteDownload` | `RemoteDownload` | 远程下载       |
| `remotePlayUrl`  | `RemotePlayURL`  | 在线试听（只返回直链，不下载） |
| `authBegin`      | `AuthBegin`      | 开始登录（返回二维码等 challenge） |
| `authPoll`       | `AuthPoll`       | 轮询扫码结果                   |
| `authSubmit`     | `AuthSubmit`     | 提交表单值（`form` 类 challenge 用，可选） |
| `authCancel`     | `AuthCancel`     | 取消登录会话（可选，纯扫码插件可不导出） |
| `authProbe`      | `AuthProbe`      | 探测已保存凭据是否有效（可选） |

### 2.1 登录 `auth`

`auth` 段声明插件的**登录能力与凭据键**：`auth.methods[].id` 是登录方式标识（刮削插件如 `netease_qr`、`qq_qr`、`qq_wx_qr`、`kugou_qr`；设备插件如 `qr`），宿主据此渲染登录弹窗；`auth.secretKeys`（刮削插件）/ `auth.produces`（设备插件）声明哪些键属于凭据、登录成功后会写入哪些键；`expiresIn` 为二维码会话秒数（缺省 5 分钟）。

这里只列字段定义。**登录方式与凭据字段、普通配置项之间怎么对应、怎么配置才不会装不上或读不到凭据**，是一整套联动规则，见 [§4 认证方式与配置项的关系](#auth-and-config)；WASM 侧五个认证导出函数的数据约定见 §7.10；配置项如何渲染成表单控件见 [§3 图形化配置](#form-config)。

## 3. 图形化配置（配置表单 `formSpec`） {#form-config}

从 **V1.2.10** 起，管理端把插件配置从「一整段 JSON」升级为**表单**：开关是开关、下拉是下拉、凭据走独立的登录/密文通道。表单长什么样完全由插件作者决定，依据就是 manifest 里的 `formSpec` 字段。本章讲**每个配置项对应界面上的什么**、作者怎么写、用户怎么填。

> 适用两类插件：刮削插件（`type: scraper`）与设备插件（`type: device`）用**同一套** `formSpec` 契约，渲染、校验、凭据行为一致。

### 3.1 表单从哪来（优先级）

管理端打开插件的「配置」时，按下面的顺序决定显示表单还是 JSON 编辑器：

1. **手写 `formSpec`**：manifest 里声明了 `formSpec.fields` 且非空 → 原样渲染，作者写的 `required` **真拦截**。
2. **自动推断**：没有 `formSpec` 时，服务端从旧声明推断一张表——刮削插件读 `config.fields`（字段名/类型/`secret`），设备插件读 `configSchema`（JSON Schema 的 `properties` / `enum` / `default`）。推断出的表单只做展示（显示必填星号、把枚举做成下拉/单选），**不加硬校验**，以免存量配置突然保存失败。
3. **JSON 编辑器兜底**：以上都没有、或字段无法解析时，回退到原来的整段 JSON 输入；未在表单里声明的键（例如自定义口令表）也会原样保留。

所以老插件照常可用，只是看不到新控件；想要中文标签、分组、联动、校验，就必须写 `formSpec`。

### 3.2 `formSpec` 结构

`formSpec` 由**分组**和**字段**两层组成，版本固定为 `2`：

```json
"formSpec": {
  "version": 2,
  "sections": [
    { "key": "general", "title": "搜索与下载", "description": "决定搜哪些音源、一次返回多少条" },
    { "key": "login", "title": "音源登录", "description": "下载受登录态限制，酷狗必填" }
  ],
  "fields": [
    {
      "key": "sources", "label": "搜索音源", "section": "general",
      "valueType": "string", "control": "tags",
      "placeholder": "输入后回车添加", "helpText": "留空 = 默认音源"
    },
    {
      "key": "limit", "label": "每个音源返回条数", "section": "general",
      "valueType": "integer", "control": "number", "default": 10,
      "rules": [{ "type": "max", "value": 30, "message": "最多 30 条" }]
    },
    {
      "key": "kugou_cookie", "label": "酷狗 Cookie", "section": "login",
      "valueType": "string", "control": "password", "secret": true,
      "helpText": "也可在卡片上点「登录」扫码写入"
    }
  ]
}
```

- `version`：固定 `2`。
- `sections[]`：`key` 被字段的 `section` 引用；**数组顺序即界面渲染顺序**。`title` 是分组标题，只有一节时不显示节标题。`description` 是节说明，`advanced: true` 把整节收进「高级设置」。
- `fields[]`：一行一个字段，顺序即行顺序。字段怎么渲染，见下表。

### 3.3 配置项 → UI 对照表

这是本章的核心：**字段的每个属性分别控制界面的哪一部分**。

| 字段属性 | 作用到 UI | 说明 |
| -------- | --------- | ---- |
| `key` | （数据键） | 保存进配置 JSON 的键；必填、不可重复、不可为空，须与插件读取时一致 |
| `label` | 行首标签 | 用中文短名；过长会被拆成「标签 + 说明」或在窄列里折行 |
| `valueType` | 值的类型 | 决定存成 `string`/`integer`/`number`/`boolean`/`object`/`array`，与控件**分开**（见 §3.4） |
| `control` | 控件种类 | 决定这一行渲染成输入框/开关/下拉等，取值见 §3.4 |
| `choices` | 选项 | `select`/`radio`/`checkbox` 的选项，每项 `{ label, value, description? }`；`value` 是存储值，`label` 是显示文字 |
| `default` | 初始值 | 配置里没有该键时填入；不在表单里的键不受影响 |
| `placeholder` | 输入提示 | 输入框/下拉的灰色占位文字 |
| `helpText` | 行内说明 | 标签下方的帮助文字，支持长句 |
| `helpUrl` | 「详情」链接 | 指向外部文档 |
| `warning` | 警示条 | 需要用户注意的风险提示 |
| `rules` | 校验 | 见 §3.6；`number` 控件的上下限也直接取这里的 `min`/`max` |
| `section` | 归属分组 | 引用 `sections[].key` |
| `advanced` | 高级区 | `true` 时收进「高级设置」折叠区，默认不打扰普通用户 |
| `secret` | 凭据通道 | `true` 时走独立凭据库、不回显，见 §3.7 |
| `source` | 值来源 | `platform` / `derived`，见 §3.8 |
| `platformKey` | 平台注入键 | 配合 `source: platform`，指明注入哪个宿主键 |
| `readOnly` | 只读 | 展示但不可编辑 |
| `visibleWhen` | 显示条件 | 联动条件，见 §3.5 |
| `items` / `subFields` | 嵌套字段 | 数组元素/子结构的字段描述（对象或数组控件内部） |

### 3.4 `valueType` 与 `control`：为什么分成两个

`valueType` 是**值落盘的 JSON 类型**，`control` 是**用户看到的控件**，两者刻意分开——同样是「一个字符串」，可以是普通文本框、密码框、下拉框，甚至是界面上根本不显示的注入值。把类型写错（例如「逗号分隔的音源列表」用 `array` 类型配 `text` 控件），插件会读到 `["qq" "netease"]` 而不是字符串。

| `control` | 界面控件 | 常见 `valueType` | 备注 |
| --------- | -------- | ---------------- | ---- |
| `text` | 单行输入框 | `string` | 缺省控件；不写 `control` 时按它渲染 |
| `password` | 密码框 | `string` | 圆点遮挡；通常配合 `secret: true` |
| `textarea` | 多行输入框 | `string` | 2–8 行自适应 |
| `number` | 数字框 | `integer` / `number` | 上下限取 `rules` 的 `min`/`max`；`number` 类型步进为 0.1 |
| `switch` | 开关 | `boolean` | 关也是用户的一次选择，不算空值 |
| `select` | 下拉框 | `string` | 用 `choices`；选项多或文字长时用 |
| `radio` | 单选 | `string` | 2–4 个且选项文字 ≤10 字时自动渲染成**分段按钮** |
| `checkbox` | 多选 | `array` | 值为 `string[]` |
| `tags` | 标签输入 | `array` | 逗号/回车分词，可直接敲新值 |
| `json` | 折叠代码框 | `object` / `array` | 失焦或改动后解析，非法 JSON 会就地报错且不覆盖正在编辑的内容 |
| `note` | 纯文字行 | （无值） | 只显示 `helpText`/`label`，不参与保存与校验 |
| `hidden` | 不渲染 | 任意 | 值由平台注入；不参与保存与校验 |
| `user-select` | 用户下拉 | `string` | 选项为系统用户，值是用户 ID；留空表示「启用插件的管理员」 |

未知 `control` 会**降级为普通文本框**而不是丢字段，所以新插件在旧宿主上也不会丢配置。

### 3.5 联动：`visibleWhen`

让某字段只在条件满足时出现，例如「开启语音点播」后才显示「曲库所有者」：

```json
{
  "key": "platformUser", "label": "曲库所有者", "control": "user-select",
  "visibleWhen": { "field": "voiceEnabled", "equals": true }
}
```

条件对象三个谓词可组合，**同时满足才显示**：

- `field`：参照哪个字段的当前值。
- `equals`：值相等（数字与字符串按字符串宽松比较）。
- `in`：值在给定数组内。
- `notEmpty`：参照字段非空。

被隐藏的字段不参与校验，但**不会自动删除**其已保存的值——条件恢复后仍然存在。

### 3.6 校验：`rules`

只有**手写的 `formSpec`** 才会真正拦截；自动推断的表单不加硬校验。规则按顺序检查，取第一条失败：

| `type` | 含义 | `value` 示例 |
| ------ | ---- | ------------ |
| `required` | 不能为空 | 省略 |
| `min` / `max` | 数值下限/上限；非数值时按长度计 | `30` |
| `len` | 长度恰好等于 | `32` |
| `pattern` | 正则匹配（字符串） | `"^https?://"` |
| `enum` | 取值在枚举内 | `["qq", "netease"]` |

`message` 留空时宿主给中文默认文案（如「不能大于 30」）。空值只触发 `required`，其余规则跳过；`note`、`hidden`、`secret` 以及平台/派生来源的字段不参与校验——凭据有效性交给登录流程。前端实时提示，后端保存时**再校验一次**并以此为准。

### 3.7 凭据字段：为什么不能明文回显

标记为 `"secret": true` 的字段（Cookie、Token、API Key 等）走**独立凭据库**，与普通配置彻底分开：

- 接口**不回显明文**，只返回「已配置 / 未配置」状态；表单上显示为已填写但内容隐藏，用户不填就改不到旧值。
- 保存采用**增量补丁**：`set` 里只放用户这次真正改动的键，`clear` 显式清除；没碰过的凭据保持原值——否则「表单里看不到明文，保存时把整张凭据表清空」就是灾难。
- **硬约束**：`secret: true` 的字段必须同时列入 `auth.secretKeys`（刮削插件）/ `device.secretKeys`（设备插件）。刮削插件不满足会**安装被拒**；设备插件安装放行，但保存时该键被跳过并告警，凭据存不下来（详见 [§4.6](#auth-config-validate)）。这是防止凭据被当普通配置明文存的兜底。
- 扫码登录写入的凭据与表单手填的凭据以「最后保存的一份」为准，登录弹窗提供清除入口。五个认证导出函数的数据约定见 §7.10。

### 3.8 平台注入值：界面上看不到、却必须声明

有些值不该让用户填——例如设备插件的 `apiKey` 由服务端按「曲库所有者」身份签发。用 `source` 声明来源：

```json
{
  "key": "apiKey", "label": "曲库凭据", "section": "voice", "advanced": true,
  "helpText": "由服务端在启动插件时自动签发，不需要手工填写",
  "source": "platform", "platformKey": "library.token"
}
```

- `source: "platform"`：宿主在启动插件时按 `platformKey` 注入；既不写入用户配置，也不参与保存/校验。刮削插件的设备令牌、设备插件的 `library.token` 都属此类。
- `source: "derived"`：值由插件自己回报（只读展示）。
- 配合 `readOnly: true` 可以让宿主注入的值可见但不可改。

### 3.9 如何配置：作者与用户各做什么

**插件作者**：在 `manifest.json` 里写 `formSpec`（结构见 §3.2），按 §3.3 为每个键选 `control` 和 `valueType`，用 `section` 分组、`visibleWhen` 联动、`rules` 校验；凭据键加 `secret: true` 并同步到 `auth.secretKeys`；平台注入键标 `source`。打包上传后，管理端「配置」按钮即按此渲染。

**终端用户**：在插件卡片点「配置」，按表单填写并保存；需要登录的插件点「登录」扫码，凭据由服务端保管、不回显；没写进表单的高级键（如自定义口令表）仍可在「直接编辑完整配置」里以 JSON 方式修改。

**排错**：字段没出现 → 检查 `visibleWhen` 是否命中、`control` 是否被当未知值降级；保存报校验错 → 检查 `rules` 与 `default` 是否冲突；凭据保存后读不到 → 按 [§4.5](#auth-config-read) 核对键是否三处对齐。

## 4. 认证方式与配置项的关系 {#auth-and-config}

一个 `manifest.json` 里常常同时出现 `config.fields`、`formSpec.fields`、`auth`、`configInject` 四组看起来都在「配置」的东西。它们**不是各写各的**，而是靠**同一个键名**串成一条链：表单拿它渲染控件、凭据库拿它存密文、登录方式拿它决定写哪个键、运行时拿它把值合进插件。本章把这条链讲透——读完你应该能回答：**我要新增一个需要登录的音源/设备，manifest 里到底该改哪几处、各填什么**。

> 结论先放这里：**凭据键必须三处对齐**（表单 `secret:true` ↔ 凭据白名单 ↔ 登录方式 `produces`），差一处要么**安装被拒**，要么**凭据读不到**。下面逐条拆解。

### 4.1 先分清三种「键」

manifest 里所有配置键，按**存到哪、谁能看到**分成三种，认证方式只和其中第二种打交道：

| 键的种类 | 在哪声明 | 存到哪 | 管理端界面 | 插件怎么读到 | 例子 |
| -------- | -------- | ------ | ---------- | ------------ | ---- |
| **普通配置键** | `config.fields` + `formSpec.fields`（不标 `secret` / `source`） | 普通配置表，**明文** | 表单里可填可看 | `config["key"]` | `sources`、`limit`、`voiceEnabled` |
| **凭据键** | `formSpec.fields` 标 `secret:true` + 凭据白名单（`auth.secretKeys` / `device.secretKeys`）+ 登录方式 `produces` | **独立凭据库**，接口只回「已配置/未配置」 | 密码框（不回显），或点「登录」扫码写入 | 刮削：宿主合并进 `config` 下发；设备：`initialize` 的 `secrets` 参数 | `netease_cookie`、`serviceToken` |
| **平台注入键** | `configInject`（设备）/ `formSpec.fields` 标 `source:platform` | **不落盘**，每次启动由宿主现签发 | 只读展示或完全隐藏 | 启动时的 `config`（或刮削的宿主令牌） | `apiKey` ← `library.token` |

三者用的都是**普通字符串键名**，区别全靠「声明在哪些段」决定。所以同一个名字写错位置，含义就变了——这是配置出错的根源。

```mermaid
flowchart TD
  A["manifest 声明"] --> B["普通配置键<br/>config.fields + formSpec"]
  A --> C["凭据键<br/>secret:true + 白名单 + produces"]
  A --> D["平台注入键<br/>configInject / source:platform"]

  C --> E{"怎么写入凭据?"}
  E -->|"点登录 → 扫码"| F["auth.methods → Auth* 导出/RPC<br/>返回 secrets → 凭据库"]
  E -->|"表单手填"| G["password 框 → 增量 set → 凭据库"]

  F --> H["凭据库（不回显）"]
  G --> H
  D --> I["宿主按 platformKey 现签发"]

  H --> J["运行时下发给插件"]
  I --> J
  B --> J
```

### 4.2 凭据键的「三处对齐」铁律

这是全章最重要的一条。一个凭据键要真正可用，必须在**三个地方用同一个名字**，且满足包含关系：

1. **表单字段**：`formSpec.fields[]` 里有一项，`key` 为该键、`secret: true`、`control: password`。
2. **凭据白名单**：刮削插件写进 `auth.secretKeys[]`；设备插件写进 `device.secretKeys[]`。
3. **登录方式产出**：刮削插件写进对应 `auth.methods[].produces[]`；设备插件写进 `auth.produces[]`。

三者关系：**表单 `secret` 键 ⊆ 白名单 ⊇ `produces` 键**，并且 `produces` 里的每个键都必须先在白名单里。刮削插件在**安装时**强校验这层关系，不满足直接拒装；设备插件对 `produces` / `configInject` 安装时校验，但对表单 `secret` 键是**保存时跳过并告警**（详见 [§4.6](#auth-config-validate) 的分类表）。

为什么这么严格：白名单决定「这个值进独立凭据库、API 不回显」；`produces` 决定「登录成功后允许写哪些键」。表单标了 `secret:true` 却不在白名单，凭据就不会被当密文正确存储——刮削插件直接拒装以防 Cookie 被当普通配置**明文显示**，设备插件则在保存时跳过该键并告警。

### 4.3 刮削插件（type: scraper）怎么配

以 `mf-plugin-gomusicdl` 的真实声明为例。需求：多个音源可扫码登录，部分音源只能手填 Cookie。

**① 凭据白名单**（`auth.secretKeys`）：把所有可能的 Cookie 键列全。

```json
"auth": {
  "secretKeys": ["netease_cookie", "qq_cookie", "kugou_cookie", "kuwo_cookie", "migu_cookie"],
  "methods": [
    { "id": "netease_qr", "label": "网易云扫码登录", "expiresIn": 300,
      "produces": ["netease_cookie"] },
    { "id": "qq_qr", "label": "QQ 音乐扫码（QQ 登录）", "expiresIn": 120,
      "produces": ["qq_cookie"] },
    { "id": "qq_wx_qr", "label": "QQ 音乐扫码（微信登录）", "expiresIn": 300,
      "produces": ["qq_cookie"] },
    { "id": "kugou_qr", "label": "酷狗扫码登录", "expiresIn": 60,
      "produces": ["kugou_cookie"] }
  ]
}
```

**② 表单字段**（`formSpec.fields`）：每个凭据键一个密码框，标 `secret:true`，名字与白名单**完全一致**。

```json
{ "key": "kugou_cookie", "label": "酷狗 Cookie", "section": "login",
  "valueType": "string", "control": "password", "secret": true,
  "placeholder": "浏览器登录 kugou.com 后复制完整 Cookie" }
```

**③ WASM 导出**：在 `exportedFunctions` 里声明 `authBegin` / `authPoll`（扫码登录必需），`authSubmit` / `authCancel` / `authProbe` 按需。数据约定见 [§7.10](#auth-functions)。

从这份声明能读出三条规则：

- **一个键可被多种登录方式写入**：`qq_qr` 与 `qq_wx_qr` 都 `produces: ["qq_cookie"]`——两种扫码方式写同一个凭据键，取决于用户选哪种。
- **没有扫码入口的凭据也能配**：`kuwo_cookie`、`migu_cookie` 在白名单里、表单里也有密码框，但**没有任何 method produces 它们**——用户只能手填。这是合法的：白名单是凭据的「总表」，`produces` 只是「其中哪些能靠登录拿到」。
- **声明了 method 但没导出 `authBegin`**：合法，宿主降级为「手工填凭据 + 测试连接」，不会因此拒绝安装。

**用户侧操作**：卡片点「登录」选扫码方式 → 成功后 `AuthPoll` 返回 `secrets: {"netease_cookie": "..."}`，宿主校验键在白名单后落库；或在「配置」的密码框手工粘贴。两条路写的是**同一个键**，以**最后保存的一份**为准；登录弹窗提供清除凭据入口。

### 4.4 设备插件（type: device）怎么配

设备插件的契约**字段名不同**，是最容易配错的地方。以 `mf-plugin-device-xiaomi` 为例：

```json
"device": {
  "configKeys": ["musicApiModels", "voiceEnabled", "takeoverMode", "apiKey", "platformUser"],
  "secretKeys": ["serviceToken", "userId", "passToken", "deviceId", "ssecurity"]
},
"auth": {
  "methods": [{ "id": "qr", "label": "扫码登录", "expiresIn": 180 }],
  "produces": ["serviceToken", "userId", "passToken", "deviceId", "ssecurity"]
},
"configInject": [{ "key": "apiKey", "platformKey": "library.token" }]
```

对照刮削插件，差异逐条列清：

| 事项 | 刮削插件（scraper） | 设备插件（device） |
| ---- | ------------------ | ------------------ |
| 凭据白名单 | `auth.secretKeys[]` | `device.secretKeys[]`（**不在 auth 段**） |
| 登录产出位置 | `auth.methods[].produces[]`（**每个方式各自声明**） | `auth.produces[]`（**顶层一个总表**，method 里没有 `produces`） |
| 登录方式字段 | `id`/`label`/`description`/`expiresIn`/`produces` | `id`/`label`/`description`/`fields`/`expiresIn`（**无 produces**） |
| 普通配置键 | 由 `config.fields` / `formSpec` 推断 | 建议列入 `device.configKeys[]` |
| 平台注入 | 宿主令牌等 | `configInject[]` + `formSpec` 的 `source:platform` |

**`configInject` 的两条安装校验 + 一条渲染约定**：

- **安装校验**：`configInject[].key` 必须**已经**出现在 `device.configKeys` 或 `device.secretKeys` 里——注入只负责给一个「插件本来就会读的键」填值，不能凭空造键。上例的 `apiKey` 在 `configKeys` 里。
- **安装校验**：`configInject[].platformKey` 必填，取宿主键（如 `library.token`、`library.baseUrl`）。
- **渲染约定**（非校验）：表单里对应的字段用 `source: "platform"` + 同一个 `platformKey`，界面上显示为只读/隐藏，用户不要手填。

**运行时行为**：设备插件启动时，宿主把普通配置 + 平台注入值放进 `initialize` 的 `config` 参数，把凭据单独放进 `secrets` 参数；每次启动都会**重新签发**平台令牌并**轮换掉上一次的**，且注入值**不落盘**。所以不要在表单里手填 `apiKey`（会被覆盖），也不要把令牌写进自定义配置指望它长期有效。

### 4.5 凭据写进去后怎么被插件读到 {#auth-config-read}

写进去只是第一步，还要能被插件在调用能力时拿到：

- **刮削插件**：宿主把凭据库的值**合并进**下发的 `config`（`mergedConfig`：先放普通配置，再用凭据覆盖同名键）。所以插件代码里读 `config["netease_cookie"]` 就能拿到扫码或手填的 Cookie，不必区分来源。`AuthProbe` 定时探测凭据是否有效时，凭据同样经这条合并链下发。
- **设备插件**：`initialize` 的参数是 `config`（含平台注入）与 `secrets`（凭据库）**两个独立字段**，插件从 `secrets` 读凭据、从 `config` 读注入值；登录成功后宿主会**重启插件**，让 `initialize` 看到新凭据。
- **保存是增量补丁**：接口不回显明文，只回「已配置/未配置」；保存时只提交用户这次真正改动的键（`set`）和显式清空的键（`clear`），没碰过的凭据保持原值。因此**不要用「直接编辑完整配置」的整段 JSON 去覆盖凭据库**——那样会把看不到的凭据清空。
- **禁用即全停**：插件禁用后，包括登录、探测在内的全部运行时能力一并跳过，宿主统一返回「插件已被禁用」。

### 4.6 安装期校验：写错会怎样 {#auth-config-validate}

宿主在安装/升级时按下列规则校验，命中即**拒绝安装**并给出原因。排错时先看安装报错，比运行时逐条试快得多：

先分清哪些是**安装期硬校验**（不满足直接拒装），哪些只是**运行时跳过/告警**——两类插件的严格程度不同，别混为一谈。

**安装期硬校验（两类都拒装）**

| 错误写法 | 适用 | 校验规则 | 报错关键信息 |
| -------- | ---- | -------- | ------------ |
| 表单 `secret:true` 的键不在凭据白名单 | 仅**刮削** | `formSpec` 的 secret 键须 ⊆ `auth.secretKeys` | `formSpec key "X" is secret but missing from auth.secretKeys` |
| `auth.methods[].produces` 写了白名单外的键 | 仅**刮削** | `produces ⊆ auth.secretKeys` | `method "X" produces "Y" which is not in secretKeys` |
| `auth.produces` 写了 `device.secretKeys` 外的键 | 仅**设备** | `produces ⊆ device.secretKeys` | 含 `secretKeys` 的校验错误 |
| 声明了 `auth.produces` 却没有任何登录方式 | 仅**设备** | `produces` 至少要有一个 method | `auth.produces requires at least one auth.methods entry` |
| `configInject.key` 未在 `configKeys`/`secretKeys` 声明 | 仅**设备** | 注入键须先存在 | `configInject key "X" must be listed in device.configKeys or device.secretKeys` |
| `configInject` 缺 `platformKey` | 仅**设备** | 必填 | `configInject[X]: platformKey is required` |
| `auth.methods[].id` 重复或为空 | 两类 | id 唯一非空 | `methods id` / `without id` 相关提示 |
| `expiresIn` 为负数 | 两类 | 须 ≥ 0（`0` = 用宿主缺省 300 秒） | `expiresIn must not be negative` / `expiresIn must be within 24h` |
| `expiresIn` 超过 24 小时 | 仅**刮削** | ≤ 86400 秒（设备插件不校验上限） | `auth.methods "X" expiresIn must be within 24h` |
| `formSpec.fields[].key` 重复或为空 | 仅**刮削**（手写 spec） | key 唯一非空 | `formSpec key is duplicated` / `without key` |

**不在安装期拒绝，只是运行时忽略**：设备插件的 `formSpec` 里若出现 `secret:true` 但**没写进 `device.secretKeys`** 的键，安装照样成功；保存表单时该键会被**跳过并写一条告警日志**（`secretPatch ignored an undeclared secret key`），凭据存不下来。所以设备插件同样要保证三处对齐，只是反馈时机在保存时而非安装时——排查时看服务端日志。

### 4.7 完整配置清单

**插件作者（按序自查）**：

1. 列出所有需要凭据的键 → 刮削填 `auth.secretKeys`，设备填 `device.secretKeys`。
2. 每个凭据键在 `formSpec.fields` 加一个字段：`key` 与上一步一致、`secret:true`、`control:password`。
3. 有扫码/表单登录的键 → 刮削在对应 `auth.methods[].produces` 列出，设备在顶层 `auth.produces` 列出；每个登录方式给唯一 `id`，必要时设 `expiresIn`。
4. 导出 `authBegin`/`authPoll`（及按需 `authSubmit`/`authCancel`/`authProbe`），数据约定见 §7.10。
5. 需要宿主注入的键（如 `apiKey`）→ `device.configInject` + `formSpec` 的 `source:platform`，不要在表单里让用户填。
6. 走一遍 [§4.6](#auth-config-validate) 的校验表，确认没有一处键名不一致。

**终端用户**：

1. 装好插件 → 卡片上若有「登录」按钮，优先扫码登录（凭据由服务端保管、不回显）。
2. 没有登录入口的凭据（如酷我/咪咕 Cookie）→ 点「配置」，在对应密码框手工粘贴。
3. 普通选项（音源、条数、开关）在表单里直接改；标「由服务端自动签发」的字段不要填。
4. 想换登录方式或退出 → 在登录弹窗点清除凭据，再重新登录或手填。

### 4.8 常见症状速查

| 症状 | 最可能原因 | 怎么处理 |
| ---- | ---------- | -------- |
| 安装插件直接失败 | 键名三处没对齐 / `configInject` 键未声明 | 看安装报错，对照 §4.6 逐条修 |
| 卡片没有「登录」按钮 | 未声明 `auth.methods`，或声明了但没导出 `authBegin` | 补 method 声明与导出函数；只想手填则无需登录入口 |
| 扫码成功但能力仍报未登录 | `produces` 没覆盖到实际读取的凭据键 | 让 `produces` 指向插件真正读的那个键（见 §4.3 的 `qq_cookie` 例子） |
| 凭据保存后读不到 | 表单 `secret:true` 的键不在白名单，或用整段 JSON 覆盖了凭据库 | 核对 §4.2 三处对齐；改用增量保存 |
| 表单里看不到某个密码框 | `visibleWhen` 未命中 / 该键被当未知控件降级 | 检查联动条件与 `control` 取值（见 §3.5、§3.4） |
| `apiKey` 手填后被清空/被改 | 它是平台注入值 | 不要在表单填，交给 `configInject` 运行时签发（见 §4.4） |

## 5. 通信协议

### 5.1 版本与传输

- 协议版本：`apiVersion = "musicfree.plugin.scraper.v1"`
- 入参 / 出参：UTF-8 **JSON 文本**（经 Extism 传入 WASM）
- 超时：读取 `context.timeoutMs`；宿主若带 deadline，会按**剩余毫秒**覆盖默认值

### 5.2 响应

成功：

```json
{
  "ok": true,
  "data": {}
}
```

失败：

```json
{
  "ok": false,
  "error": {
    "code": "no_match",
    "message": "not found",
    "retryable": false,
    "details": {}
  }
}
```

| `error.code`      | 典型场景       | `retryable` |
| ----------------- | -------------- | ----------- |
| `no_match`        | 未匹配到结果   | `false`     |
| `invalid_config`  | 配置缺失或无效 | `false`     |
| `invalid_request` | 入参不合法     | `false`     |
| `rate_limited`    | 平台限流 / 429 | 建议 `true` |
| `network`         | 网络错误       | 视情况      |
| `timeout`         | 超时           | 视情况      |
| `internal`        | 插件内部错误   | `false`     |

### 5.3 输入骨架 `ScraperCallInput`

各函数按需填充子集；**下文 §7 示例在省略 `apiVersion` / `config` 时，实际调用仍须带上二者**（值与当前插件配置一致）。

```json
{
  "apiVersion": "musicfree.plugin.scraper.v1",
  "config": {},
  "song": { "title": "", "artist": "", "album": "" },
  "album": { "albumName": "", "albumArtist": "" },
  "artist": { "artistName": "" },
  "playlist": { "url": "" },
  "remoteSong": {},
  "context": {
    "songId": "",
    "language": "",
    "timeoutMs": 20000
  },
  "auth": {
    "action": "begin",
    "method": "netease_qr",
    "opaque": "",
    "input": {},
    "secrets": {}
  }
}
```

`auth` 段专用于认证接口（§7.10）：`action` 取 `begin` / `poll` / `submit` / `cancel` / `probe`；`method` 是 `auth.methods[].id`；`opaque` 是插件返回的自包含会话串，宿主每轮原样带回（不解析、不落库）；`input` 是 `submit` 时的表单值；`secrets` 预留未用。

### 5.4 本地封面文件名 {#local-cover}

凡需返回「已落盘封面」的字段（如 `GetCover` 的 `fileName`、`GetAlbumInfo` 的 `albumCover`、`GetArtistInfo` 的 `artistAvatar`）：

1. 先将图片写入宿主映射目录 **`/coverArt`**
2. 再返回文件名：`sha256-<64位小写hex>.(jpg|jpeg|png|webp)`
3. **禁止**用 `http(s)` URL 冒充本地文件

## 6. 能力一览与调用关系

| 函数             | 默认 `timeoutMs` | 主要用途                                        |
| ---------------- | ---------------: | ----------------------------------------------- |
| `ScraperSong`    |            20000 | 单曲元数据刮削                                  |
| `GetCover`       |            20000 | 封面（与当次 `ScraperSong` **同一份**入参字节） |
| `GetLyrics`      |            20000 | 歌词（同上）                                    |
| `GetAlbumInfo`   |            20000 | 专辑页信息                                      |
| `GetArtistInfo`  |            20000 | 艺人页信息                                      |
| `FetchPlaylist`  |            30000 | 外链歌单解析                                    |
| `RemoteSearch`   |            45000 | 远程曲库搜索                                    |
| `RemoteDownload` |            60000 | 下载到 `/cache` 并入库                          |
| `RemotePlayURL`  |            45000 | 解析播放直链用于在线试听（不落盘）              |
| `Auth*`          |            30000 | 认证接口：`AuthBegin` / `AuthPoll` / `AuthSubmit` / `AuthCancel` / `AuthProbe`（详见 §7.10） |

单曲刮削链路（宿主在一次请求中可能依次调用）：

```mermaid
sequenceDiagram
  participant Host as 宿主
  participant WASM as 插件 WASM
  Host->>WASM: ScraperSong(song)
  WASM-->>Host: 元数据 data
  Host->>WASM: GetCover(相同入参)
  WASM-->>Host: fileName → /coverArt
  Host->>WASM: GetLyrics(相同入参)
  WASM-->>Host: text / format
```

## 7. 各函数数据约定

### 7.1 `ScraperSong`

宿主在 `ScrapeSong` **严格模式**下必须先成功调用。`song` 来自曲库（标题 / 艺人 / 专辑）。

**入参**

```json
{
  "apiVersion": "musicfree.plugin.scraper.v1",
  "config": {},
  "song": {
    "title": "xxxx",
    "artist": "xxxx",
    "album": ""
  },
  "context": { "timeoutMs": 20000 }
}
```

**出参 `data`**

```json
{
  "title": "Song Title",
  "artist": "Artist",
  "album": "Album",
  "genre": "",
  "year": 2024,
  "track": 1,
  "discNumber": 1
}
```

### 7.2 `GetCover`

**入参**：与当次 `ScraperSong` 完全相同（`config`、`song`、`context` 等）。

```json
{
  "apiVersion": "musicfree.plugin.scraper.v1",
  "config": {},
  "song": {
    "title": "xxxx",
    "artist": "xxxx",
    "album": ""
  },
  "context": { "timeoutMs": 20000 }
}
```

**出参 `data`**

```json
{
  "fileName": "sha256-<64位小写hex>.jpg",
  "mimeType": "image/jpeg"
}
```

须满足 [§5.4 本地封面文件名](#local-cover)。

### 7.3 `GetLyrics`

**入参**：同 `GetCover`（共用单次刮削的输入字节）。

```json
{
  "apiVersion": "musicfree.plugin.scraper.v1",
  "config": {},
  "song": {
    "title": "xxxx",
    "artist": "xxxx",
    "album": ""
  },
  "context": { "timeoutMs": 20000 }
}
```

**出参 `data`**

```json
{
  "text": "[00:00.00] ...",
  "format": "lrc"
}
```

### 7.4 `GetAlbumInfo`

**入参**

```json
{
  "apiVersion": "musicfree.plugin.scraper.v1",
  "config": {},
  "album": {
    "albumName": "Album Name",
    "albumArtist": "Album Artist"
  },
  "context": { "timeoutMs": 20000 }
}
```

未知 `albumArtist` 会被宿主归一化为空字符串。

**出参 `data`**

```json
{
  "albumName": "",
  "albumArtist": "",
  "albumCover": "",
  "albumReleaseDate": "",
  "albumIntroduction": ""
}
```

`albumCover` 非空时须为 [§5.4](#local-cover) 规定的本地文件名。

**插件要求**：manifest 声明 `getAlbumInfo`；封面须写入 `/coverArt` 并返回本地 `sha256-*.ext` 文件名（与曲目封面规则相同）。

### 7.5 `GetArtistInfo`

**入参**

```json
{
  "apiVersion": "musicfree.plugin.scraper.v1",
  "config": {},
  "artist": { "artistName": "Artist Name" },
  "context": { "timeoutMs": 20000 }
}
```

**出参 `data`**：二选一

- 单条对象：`artistName`、`artistAvatar`、`artistIntroduction`、`nationality`
- 或多候选：`{ "candidates": [ { ... }, ... ] }`

`artistAvatar` 非空时遵循 [§5.4](#local-cover)。

**插件要求**：manifest 声明 `getArtistInfo`；头像须写入 `/coverArt` 并返回符合 [§5.4](#local-cover) 的本地文件名（`sha256-<64位hex>.jpg|jpeg|png|webp`），不得直接返回 http(s) 图片 URL。

### 7.6 `FetchPlaylist`

**入参**

```json
{
  "apiVersion": "musicfree.plugin.scraper.v1",
  "config": {},
  "playlist": { "url": "https://..." },
  "context": { "timeoutMs": 30000 }
}
```

**出参 `data`**

```json
{
  "platform": "",
  "playlistId": "",
  "name": "",
  "description": "",
  "coverUrl": "",
  "coverArt": "",
  "sourceUrl": "",
  "tracks": [
    {
      "id": "",
      "title": "",
      "artist": "",
      "album": "",
      "duration": 0
    }
  ]
}
```

### 7.7 `RemoteSearch`

宿主把用户输入的关键词放在 **`song.title`**（入参中**没有**顶层 `keyword` 字段）；插件从 `song.title` 读取搜索词。

**入参**

```json
{
  "apiVersion": "musicfree.plugin.scraper.v1",
  "config": {},
  "song": { "title": "搜索关键词" },
  "context": { "timeoutMs": 45000 }
}
```

**出参 `data`**：歌曲数组，或 `{ "songs": [ ... ] }`。单条推荐字段：

| 字段                         | 说明                                            |
| ---------------------------- | ----------------------------------------------- |
| `title` / `artist` / `album` | 展示与匹配                                      |
| `platform`                   | 来源平台                                        |
| `bitrate`                    | kbps                                            |
| `format`                     | 如 `mp3`、`flac`                                |
| `quality`                    | 如 `320k`、`Hi-Res`                             |
| `durationSec`                | 时长（秒）                                      |
| `coverUrl`                   | 封面 URL                                        |
| `raw`                        | 平台原始对象；可选放入 `downloadUrl` 等扩展字段 |

示例：

```json
[
  {
    "title": "",
    "artist": "",
    "album": "",
    "platform": "",
    "bitrate": 320,
    "format": "mp3",
    "quality": "",
    "durationSec": 0,
    "coverUrl": "",
    "raw": {}
  }
]
```

### 7.8 `RemoteDownload`

**入参**：`remoteSong` 为前端/API 传入的完整 `record`。

```json
{
  "apiVersion": "musicfree.plugin.scraper.v1",
  "config": {},
  "song": { "title": "", "artist": "", "album": "" },
  "remoteSong": {
    "title": "",
    "artist": "",
    "album": "",
    "platform": "",
    "bitrate": 0,
    "format": "",
    "quality": "",
    "durationSec": 0,
    "coverUrl": "",
    "raw": {}
  },
  "context": { "timeoutMs": 60000 }
}
```

**出参 `data`**

```json
{
  "cachePath": "/cache/....",
  "coverPath": "",
  "metadata": {
    "title": "",
    "artist": "",
    "artists": [],
    "album": "",
    "releaseDate": "",
    "coverUrl": "",
    "lyrics": "",
    "lyricsFormat": ""
  }
}
```

| 字段        | 说明                                                                    |
| ----------- | ----------------------------------------------------------------------- |
| `cachePath` | **必填**（或兼容 `filePath` / `localFilePath`）；宿主据此读取音频并入库 |
| `coverPath` | 可选；插件可访问的封面路径                                              |
| `metadata`  | 可选；入库用补充元数据                                                  |

音频与临时文件应写入 **`/cache`**。

### 7.9 `RemotePlayURL`（在线试听）

在线试听的唯一出口：**只解析可播放直链，不写 `/cache`、不下载整首**。宿主校验直链（禁内网 / 非 http）后签发短时令牌，前端 `<audio>` 通过签名代理流式播放，天然支持 `Range` 拖动。

**入参**：与 `RemoteDownload` 一致（`remoteSong` + `config`），额外带 `quality`（`128k` / `320k` / `flac` / `flac24bit`）。

**出参 `data`**

| 字段           | 必填 | 说明                                                                                              |
| -------------- | :--: | ------------------------------------------------------------------------------------------------- |
| `url`          |  是  | `http/https` 直链；须在声明的 TTL 内可重复访问且支持 `Range`                                       |
| `headers`      |  否  | 防盗链请求头，仅接受白名单键：`Referer`、`User-Agent`、`Origin`、`Cookie`、`Accept`、`Accept-Language`、`Authorization`；单值 ≤ 1 KiB、总计 ≤ 2 KiB |
| `format`       |  否  | `mp3` / `flac` / `m4a` / `ogg` / `wav`                                                             |
| `quality`      |  否  | 实际返回音质标签                                                                                  |
| `expiresInSec` |  否  | 直链有效期；宿主取 `min(15min, 该值)`，且不低于 60 秒                                             |

```json
{
  "ok": true,
  "data": {
    "url": "https://example.com/stream.flac",
    "format": "flac",
    "quality": "flac",
    "expiresInSec": 600,
    "headers": { "Referer": "https://y.qq.com/" }
  }
}
```

**约定**

- 插件未导出该能力时，前端不显示「试听」按钮，只保留「下载」；不存在「先下载整首再本地播放」的降级路径。
- 一次性有效的地址会让拖动进度条断流，请尽量返回可重复访问的 CDN 直链。
- 需要解密才能播放的流（如汽水音乐 PlayAuth）请直接返回 `no_match`，宿主会提示改用下载。

### 7.10 认证接口 `AuthBegin` / `AuthPoll` / `AuthSubmit` / `AuthCancel` / `AuthProbe` {#auth-functions}

刮削插件的扫码登录（V1.2.9 起）由五个**可选**导出函数实现。**会话由宿主持有，插件无状态**：`AuthBegin` 返回的自包含会话串 `opaque`（gomusicdl 里就是 music-lib 的 QRLogin key）由宿主每轮原样带回，插件不要把会话上下文存在 WASM 里。五个函数统一走 §5 的 `{ ok, data, error }` 信封，`data` 为 `AuthStep`。

**入参**（`data` 之外的公共字段见 §5.3，认证相关的是 `auth` 段与 `config`）：

```json
{
  "apiVersion": "musicfree.plugin.scraper.v1",
  "config": { "sources": "qq,netease" },
  "auth": {
    "action": "poll",
    "method": "netease_qr",
    "opaque": "<AuthBegin 返回的串>",
    "input": { "captcha": "1234" }
  }
}
```

| `auth` 字段 | 说明 |
| ----------- | ---- |
| `action`    | `begin` / `poll` / `submit` / `cancel` / `probe`；与调用的函数对应 |
| `method`    | `manifest.auth.methods[].id`（如 `netease_qr`、`qq_qr`、`qq_wx_qr`、`kugou_qr`） |
| `opaque`    | `AuthBegin` 产出的会话串；`poll` / `submit` / `cancel` 必填，宿主原样回传 |
| `input`     | `submit` 时用户在表单填的值（`map[string]string`）；其它动作为空对象 |
| `secrets`   | 预留，当前不下发 |

**出参 `data`（`AuthStep`）**

| 字段        | 说明 |
| ----------- | ---- |
| `state`     | `waiting`（继续轮询）/ `done`（成功）/ `failed` / `expired` |
| `opaque`    | 会话串；`waiting` 时若需更新，宿主下次带回新值 |
| `challenge` | 需要用户交互的一步，见下表；`done` / `failed` 时可省略 |
| `secrets`   | 仅 `state=done` 时返回：`{ "netease_cookie": "..." }`，键须在 `auth.secretKeys` 内，宿主落库后不回显 |
| `hint`      | 展示文案（如「请在手机确认」）；也可放在 `challenge.hint` |
| `error`     | 标准错误对象（§5.2）；`callAuth` 在 `ok=false` 或 `error.code` 非空时直接判失败 |

**`challenge.kind` 五种形状**（前端已全部实现，刮削插件目前主要产出 `qr`）：`qr` / `form` / `wait` / `message` / `external`。字段：

| 字段          | 用于 `kind` | 说明 |
| ------------- | ----------- | ---- |
| `kind`        | 全部        | 上述五种之一 |
| `qrText`      | `qr`        | 二维码内容，前端本地编码；仅当文本本身就是二维码内容（如网易云登录链接）时给 |
| `imageUrl`    | `qr`        | 二维码图片，通常为 `data:` URI |
| `url`         | `qr` / `external` | 二维码对应的网页地址 / 外部跳转地址 |
| `text`        | `message`   | 展示给用户的文字 |
| `fields`      | `form`      | 表单字段数组：`key` / `label` / `type`（text\|password\|number）/ `placeholder` / `required` |
| `submitLabel` | `form`      | 提交按钮文案；用户提交后宿主调 `AuthSubmit`，值放在 `auth.input` |
| `hint`        | 全部        | 辅助说明 |

**各函数约定**

- `AuthBegin`：读 `auth.method`，创建上游会话，返回 `state=waiting` + `opaque` + 首个 `challenge`。二维码图片建议经 WASM 取回转成 `data:` URI 内联（浏览器直连第三方图片会被防外链拦截，且二维码 URL 不等于二维码内容时不能拿 `qrText` 兜底）。
- `AuthPoll`：读 `auth.opaque` 查上游状态；未确认继续 `waiting`（可更新 `challenge` / `hint`），成功返回 `done` + `secrets`，失败 / 超时返回 `failed` / `expired`。
- `AuthSubmit`：`form` 类 challenge 的提交步骤，读 `auth.input`；纯扫码插件可不导出（导出表中的 `authSubmit` 可省略）。
- `AuthCancel`：终止会话；**未导出是合法的**（例如纯扫码插件），宿主直接忽略。`expiresIn`（`manifest.auth.methods[]`，缺省 300 秒）到期由宿主判 `expired` 并停轮询。
- `AuthProbe`：定时探测已保存凭据是否有效（`auth.action=probe`，凭据经 `mergedConfig` 合入 `config` 下发）。未导出时宿主按「无探测能力」跳过。`data` 形状：

```json
{
  "ok": true,
  "data": {
    "results": {
      "netease_cookie": { "valid": true, "vip": false },
      "qq_cookie": { "valid": false, "error": "cookie expired" }
    }
  }
}
```

  `results` 为 `凭据键 → { valid, transient?, vip?, error? }`。`transient=true` 表示网络 / 超时抖动，宿主**不据此判定**登录态失效；其余键明确失效时聚合成「登录已失效」，全部有效则聚合成「正常」。

> 凭据键（`secrets` 的键、`auth.secretKeys`、`formSpec` 里 `secret: true` 的字段）三处须一致。插件禁用后，包括登录在内的全部运行时能力一并跳过，宿主统一返回「插件已被禁用」。

## 8. 运行时权限与最佳实践

**宿主提供**

| 能力        | 说明               |
| ----------- | ------------------ |
| HTTP        | 由宿主管控出站请求 |
| `/coverArt` | 封面持久化目录     |
| `/cache`    | 插件缓存与下载目录 |

**建议**

- 所有外部请求遵守 `context.timeoutMs`
- 配置缺失时返回 `invalid_config`
- 限流 / 429 使用 `rate_limited` 且 `retryable: true`
- 控制 `/cache` 体积，避免无限增长

## 9. 开发

你可以使用你熟悉的任何语言开发插件，但是有几条规则你必须遵守

- 所有的HTTP请求，必须使用`PDK`提供的HTTP客户端
- 只能访问 `/coverArt` 和 `/cache` 目录

| 语言       | 示例目录                                                 |
| ---------- | -------------------------------------------------------- |
| Python     | `plugin/mf-plugin-lastfm/`                               |
| Go         | `plugin/mf-plugin-spotify/`、`plugin/mf-plugin-qqmusic/` |
| Rust       | `plugin/mf-plugin-netease/`                              |
| TypeScript | `plugin/mf-plugin-apple-music/`                          |

以下各节结构一致：**环境搭建 → manifest 与示例代码（以 `ScraperSong` 为例）→ 构建 → 打包安装**。

---

### 通用约定（所有语言）

1. **目录名** 必须等于 `manifest.json` 中的 `name`（如 `mf-plugin-demo`）。
2. **导出函数名** 在 WASM 中一般为 PascalCase（如 `ScraperSong`），在 manifest 的 `exportedFunctions` 里用 camelCase 键映射（如 `"scraperSong": "ScraperSong"`）。
3. **输入输出** 均为 UTF-8 JSON，统一 envelope：
   - 输入需包含 `apiVersion: "musicfree.plugin.scraper.v1"`，以及 `config`、`song` 等字段。
   - 成功：`{ "ok": true, "data": { ... } }`
   - 失败：`{ "ok": false, "error": { "code": "...", "message": "...", "retryable": false } }`
4. **HTTP** 由宿主注入，插件内通过各 PDK 的 HTTP 能力访问外网。
5. **封面** 若实现 `GetCover`，须先写入 `/coverArt/`，再返回 `sha256-<64hex>.(jpg|jpeg|png|webp)` 文件名（不可返回 URL）。

---

### 9.1 Python

PDK：[extism/python-pdk](https://github.com/extism/python-pdk)  
参考：`plugin/mf-plugin-lastfm/`

#### 环境搭建

1. 安装 Python 与 pip：

```bash
python3 --version
python3 -m pip --version
```

2. 安装 `extism-py`：

```bash
python3 -m pip install --user extism-py
```

3. 安装 binaryen（必须包含 `wasm-merge` 与 `wasm-opt`）：

```bash
# macOS (Homebrew)
brew install binaryen

# Ubuntu / Debian
sudo apt-get update && sudo apt-get install -y binaryen
```

4. 确保 PATH 包含用户本地 bin（避免找不到 `extism-py`）：

```bash
export PATH="$HOME/.local/bin:$PATH"
which extism-py
which wasm-merge
which wasm-opt
```

#### 示例代码

**manifest.json**（节选；完整字段见仓库 `mf-plugin-lastfm/manifest.json`）：

```json
{
  "name": "mf-plugin-demo",
  "title": "demo (Python)",
  "version": "0.1.0",
  "author": "music-free",
  "repo": "https://example.com/mf-plugin-demo",
  "icon": "icon.svg",
  "description": "demo scraper: track metadata, album/artist info, covers",
  "entry": {
    "wasmPath": "plugin.wasm",
    "exportedFunctions": {
      "scraperSong": "ScraperSong",
      "getCover": "GetCover",
      "getAlbumInfo": "GetAlbumInfo",
      "getArtistInfo": "GetArtistInfo"
    }
  },
  "config": {
    "fields": {
      "api_key": {
        "type": "string",
        "required": true
      }
    }
  }
}
```

**plugin.py**（`ScraperSong` 最小骨架）：

```python
import extism

API_VERSION = "musicfree.plugin.scraper.v1"

def _input():
    data = extism.input_json()
    if data.get("apiVersion") != API_VERSION:
        raise Exception("invalid apiVersion")
    return data

def _ok(payload):
    extism.output_json({"ok": True, "data": payload})

def _err(code, message, retryable=False):
    extism.output_json({
        "ok": False,
        "error": {"code": code, "message": message, "retryable": retryable},
    })

@extism.plugin_fn
def ScraperSong():
    try:
        data = _input()
        song = data.get("song") or {}
        title = (song.get("title") or "").strip()
        artist = (song.get("artist") or "").strip()
        if not title or not artist:
            _err("invalid_request", "song.title and song.artist are required")
            return

        api_key = (data.get("config") or {}).get("api_key", "").strip()
        if not api_key:
            _err("invalid_config", "missing config.api_key")
            return

        # 示例：通过 Extism HTTP 请求远程 API
        url = f"https://example.com/search?title={title}&artist={artist}&key={api_key}"
        resp = extism.Http.request(url, meth="GET")
        # 解析 resp，组装曲目元数据（title/artist/album/genre/year 等）
        _ok({
            "title": title,
            "artist": artist,
            "album": "",
            "genre": "",
            "year": 0,
        })
    except Exception as e:
        _err("network", str(e), retryable=True)
```

要点：

- 使用 `@extism.plugin_fn` 装饰导出函数，函数名与 manifest 中 `exportedFunctions` 的 **值** 一致（如 `ScraperSong`）。
- 读入：`extism.input_json()`；写出：`extism.output_json(...)`。
- HTTP：`extism.Http.request(url, meth="GET")`（亦支持 POST 等，见 PDK 文档）。

#### 构建

```bash
cd plugin/mf-plugin-demo
extism-py plugin.py -o plugin.wasm
# 或使用仓库脚本
chmod +x build.sh && ./build.sh
```

产物：`plugin.wasm`。与 `manifest.json`、`icon.svg` 一并打成 ZIP 上传或复制到 `plugins.root/<name>/`。

---

### 9.2 Go

PDK：[extism/go-pdk](https://github.com/extism/go-pdk)  
参考：`plugin/mf-plugin-spotify/`

#### 环境搭建

1. 安装 Go（建议 1.25+，与仓库 `go.mod` 一致）：

```bash
go version
```

2. 添加 WASI 构建目标（Go 1.24+ 使用 `wasip1`）：

```bash
# 构建脚本已使用 GOOS=wasip1 GOARCH=wasm，无需单独 rustup
```

3. （可选）安装 Extism CLI，用于本地调用调试：

```bash
curl -fsSL https://extism.org/install.sh | bash
extism --version
```

4. 在插件目录拉取依赖：

```bash
cd plugin/mf-plugin-demo
go mod init musicfree-plugin-demo   # 新建插件时
go get github.com/extism/go-pdk@v1.1.3
go mod tidy
```

#### 示例代码

**manifest.json**：

```json
{
  "name": "mf-plugin-demo",
  "title": "demo (Go)",
  "version": "0.1.0",
  "author": "music-free",
  "repo": "https://example.com/mf-plugin-demo",
  "icon": "icon.svg",
  "description": "demo scraper implemented with Go PDK",
  "entry": {
    "wasmPath": "plugin.wasm",
    "exportedFunctions": {
      "scraperSong": "ScraperSong",
      "getCover": "GetCover"
    }
  },
  "config": {
    "fields": {
      "client_id": { "type": "string", "required": true },
      "client_secret": { "type": "string", "required": true }
    }
  }
}
```

**main.go**（`ScraperSong` 最小骨架）：

```go
package main

import (
	"fmt"

	pdk "github.com/extism/go-pdk"
)

type callInput struct {
	APIVersion string                 `json:"apiVersion"`
	Config     map[string]interface{} `json:"config"`
	Song       struct {
		Title  string `json:"title"`
		Artist string `json:"artist"`
		Album  string `json:"album"`
	} `json:"song"`
}

type callOutput struct {
	OK    bool        `json:"ok"`
	Data  interface{} `json:"data,omitempty"`
	Error *struct {
		Code      string `json:"code"`
		Message   string `json:"message"`
		Retryable bool   `json:"retryable"`
	} `json:"error,omitempty"`
}

func outputOK(data interface{}) int32 {
	_ = pdk.OutputJSON(callOutput{OK: true, Data: data})
	return 0
}

func outputErr(code, message string, retryable bool) int32 {
	_ = pdk.OutputJSON(callOutput{
		OK: false,
		Error: &struct {
			Code      string `json:"code"`
			Message   string `json:"message"`
			Retryable bool   `json:"retryable"`
		}{Code: code, Message: message, Retryable: retryable},
	})
	return 0
}

//go:wasmexport ScraperSong
func ScraperSong() int32 {
	var in callInput
	if err := pdk.InputJSON(&in); err != nil {
		return outputErr("invalid_request", err.Error(), false)
	}
	if in.APIVersion != "musicfree.plugin.scraper.v1" {
		return outputErr("invalid_request", "invalid apiVersion", false)
	}

	clientID := fmt.Sprintf("%v", in.Config["client_id"])
	if clientID == "" {
		return outputErr("invalid_config", "missing client_id", false)
	}

	// 示例：pdk.NewHTTPRequest + pdk.HTTPRequest
	// req := pdk.NewHTTPRequest(pdk.MethodGet, "https://example.com/...")
	// resp := req.Send()

	return outputOK(map[string]interface{}{
		"title":  in.Song.Title,
		"artist": in.Song.Artist,
		"album":  in.Song.Album,
	})
}

func main() {}
```

要点：

- 使用 `//go:wasmexport ScraperSong` 导出（函数名与 manifest 映射值一致）。
- 输入：`pdk.InputJSON(&in)`；输出：`pdk.OutputJSON(...)`。
- 包名必须为 `main`，且保留空的 `func main() {}`。
- HTTP：`pdk.NewHTTPRequest` / `req.Send()`（见 `mf-plugin-spotify` 中 Spotify token 与 search 实现）。

#### 构建

**build.sh**：

```bash
#!/usr/bin/env bash
set -euo pipefail
go mod tidy
GOOS=wasip1 GOARCH=wasm go build -buildmode=c-shared -o plugin.wasm ./...
echo "Built: plugin.wasm"
```

```bash
chmod +x build.sh && ./build.sh
```

产物：`plugin.wasm`。打包方式同「通用约定」。

---

### 9.3 Rust

PDK：[extism/rust-pdk](https://github.com/extism/rust-pdk)（crate：`extism-pdk`）  
参考：`plugin/mf-plugin-netease/`

#### 环境搭建

1. 安装 Rust 工具链：

```bash
curl https://sh.rustup.rs -sSf | sh
source "$HOME/.cargo/env"
rustc --version
cargo --version
```

2. 添加 WASI target：

```bash
rustup target add wasm32-wasip1
```

3. （可选）Extism CLI：

```bash
curl -fsSL https://extism.org/install.sh | bash
```

#### 示例代码

**Cargo.toml**（库类型须为 `cdylib`）：

```toml
[package]
name = "musicfree-plugin-demo"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
extism-pdk = { version = "1.4", features = ["http"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
```

**manifest.json**：字段约定同 Python/Go 示例，`exportedFunctions` 映射到 `ScraperSong` 等符号名。

**src/lib.rs**（`ScraperSong` 最小骨架）：

```rust
use extism_pdk::*;
use serde::Deserialize;
use serde_json::{json, Value};

const API_VERSION: &str = "musicfree.plugin.scraper.v1";

#[derive(Debug, Deserialize)]
struct ScraperCallInput {
    #[serde(rename = "apiVersion")]
    api_version: String,
    #[serde(default)]
    config: serde_json::Value,
    #[serde(default)]
    song: SongInput,
}

#[derive(Debug, Default, Deserialize)]
struct SongInput {
    #[serde(default)]
    title: String,
    #[serde(default)]
    artist: String,
    #[serde(default)]
    album: String,
}

fn ok_value(data: impl serde::Serialize) -> FnResult<Json<Value>> {
    Ok(Json(json!({ "ok": true, "data": data })))
}

fn err_value(code: &str, message: &str, retryable: bool) -> FnResult<Json<Value>> {
    Ok(Json(json!({
        "ok": false,
        "error": { "code": code, "message": message, "retryable": retryable }
    })))
}

#[plugin_fn]
pub fn ScraperSong(Json(input): Json<ScraperCallInput>) -> FnResult<Json<Value>> {
    if input.api_version != API_VERSION {
        return err_value("invalid_request", "invalid apiVersion", false);
    }
    if input.song.title.trim().is_empty() || input.song.artist.trim().is_empty() {
        return err_value("invalid_request", "song.title and song.artist are required", false);
    }

    // 示例：HTTP（启用 extism-pdk 的 http feature）
    // let req = HttpRequest::new("https://example.com/...")
    //     .with_method(HttpMethod::GET);
    // let resp = req.send()?;

    ok_value(serde_json::json!({
        "title": input.song.title,
        "artist": input.song.artist,
        "album": input.song.album,
        "genre": "",
        "year": 0
    }))
}
```

要点：

- 使用 `#[plugin_fn]` 宏导出；参数/返回值常用 `Json<T>` 包装。
- `Cargo.toml` 中 `[lib] crate-type = ["cdylib"]`。
- 启用 `extism-pdk` 的 `http` feature 后使用 `HttpRequest`（见 `mf-plugin-netease`）。

#### 构建

```bash
cd plugin/mf-plugin-demo
rustup target add wasm32-wasip1
cargo build --release --target wasm32-wasip1
# 将 target/wasm32-wasip1/release/<crate_name>.wasm 复制为 plugin.wasm
cp target/wasm32-wasip1/release/musicfree_plugin_demo.wasm plugin.wasm
```

仓库 `mf-plugin-netease/build.sh` 已封装上述步骤。产物文件名在 manifest 的 `entry.wasmPath` 中声明（通常为 `plugin.wasm`）。

---

### 9.4 TypeScript

PDK：[extism/js-pdk](https://github.com/extism/js-pdk)（编译器 `extism-js`）  
参考：`plugin/mf-plugin-apple-music/`

#### 环境搭建

1. 安装 Node.js 20+ 与 pnpm：

```bash
node --version
pnpm --version
```

2. 安装 `extism-js` 与 binaryen：

```bash
# 推荐：Extism 官方安装脚本（含 extism-js，通常在 ~/.local/bin）
curl -fsSL https://extism.org/install.sh | bash

# macOS
brew install binaryen

export PATH="$HOME/.local/bin:$PATH"
which extism-js
which wasm-merge
which wasm-opt
```

3. 在插件目录安装 npm 依赖（含 `@extism/js-pdk` 类型与构建工具）：

```bash
cd plugin/mf-plugin-demo
pnpm install
```

#### 示例代码

**manifest.json**（可仅声明 `scraperSong`，与 Apple Music 示例一致）：

```json
{
  "name": "mf-plugin-demo",
  "title": "demo (TypeScript)",
  "version": "0.1.0",
  "author": "music-free",
  "repo": "https://example.com/mf-plugin-demo",
  "icon": "icon.svg",
  "description": "demo scraper with TypeScript PDK",
  "entry": {
    "wasmPath": "plugin.wasm",
    "exportedFunctions": {
      "scraperSong": "ScraperSong"
    }
  },
  "config": {
    "fields": {}
  }
}
```

**src/index.d.ts**（Extism 宿主能力声明，见 `mf-plugin-apple-music`）：

```typescript
declare const Host: {
  inputString(): string;
  outputString(s: string): void;
};
```

**src/index.ts**（`ScraperSong` 最小骨架）：

```typescript
type ScraperCallInput = {
  apiVersion?: string;
  config?: Record<string, unknown>;
  song?: { title?: string; artist?: string; album?: string };
};

function readInput(): ScraperCallInput {
  return JSON.parse(Host.inputString() || "{}");
}

function out(value: unknown): number {
  Host.outputString(JSON.stringify(value));
  return 0;
}

function ScraperSong(): number {
  const input = readInput();
  if (input.apiVersion !== "musicfree.plugin.scraper.v1") {
    return out({
      ok: false,
      error: { code: "invalid_request", message: "invalid apiVersion" },
    });
  }
  const title = (input.song?.title ?? "").trim();
  const artist = (input.song?.artist ?? "").trim();
  if (!title || !artist) {
    return out({
      ok: false,
      error: { code: "invalid_request", message: "title and artist required" },
    });
  }

  // 示例：fetch 经 PDK 转译的 HTTP（或自行拼 URL 后由宿主请求）
  return out({
    ok: true,
    data: { title, artist, album: input.song?.album ?? "" },
  });
}

module.exports = { ScraperSong };
```

**package.json** 构建脚本示例（与仓库一致）：

```json
{
  "scripts": {
    "build:js": "tsdown --config tsdown.config.ts && mv dist/index.iife.js dist/index.js",
    "build:wasm": "extism-js dist/index.js -i src/index.d.ts -o plugin.wasm",
    "build": "pnpm run build:js && pnpm run build:wasm"
  },
  "devDependencies": {
    "@extism/js-pdk": "^1.1.1",
    "tsdown": "latest",
    "typescript": "^5.8.0"
  }
}
```

要点：

- 先由 `tsdown`（或其它打包器）将 TS 编译为 **单文件 IIFE** `dist/index.js`，再由 `extism-js` 生成 `plugin.wasm`。
- 必须通过 `module.exports = { ScraperSong, ... }` 导出与 manifest 一致的符号名。
- 输入输出使用 `Host.inputString()` / `Host.outputString()` 传递 JSON 字符串。

#### 构建

```bash
cd plugin/mf-plugin-demo
pnpm install
chmod +x build.sh && ./build.sh
# 或
pnpm run build
```

产物：`plugin.wasm`。打包方式同「通用约定」。

---

日志：插件内诊断建议写 **stderr**（如 Python `print(..., file=sys.stderr)`、Go `fmt.Fprintf(os.Stderr, ...)`），宿主在 `logging.capture_plugin_wasi: true` 时会汇入统一日志。

## 10. 打包与联调 {#packaging}

目录结构：

```text
mf-plugin-demo/
  manifest.json
  plugin.wasm
  icon.svg
```

1. 构建得到 `plugin.wasm`，与 `manifest.json` 放入同一目录。
2. 目录名 = `manifest.name`。
3. 通过管理端上传 ZIP 安装。
4. 在前端「元数据刮削」中配置插件 JSON（字段与 `manifest.config.fields` 对应），测试单曲刮削。

## 11. 发布

发布 = **托管 ZIP** + **登记到注册表**，两步都做完用户才能在插件商店里一键安装。注册表协议与字段见 [插件注册表](/plugin-registry)。

### 11.1 刮削 / 搜索插件（WASM）

1. **打包**：按 [§10](#packaging) 得到目录 `mf-plugin-demo/`（`manifest.json` + `plugin.wasm` + `icon.svg`），目录名 = `manifest.name`，压缩为 ZIP（如 `mf-plugin-demo-0.1.0.zip`）。
2. **托管 ZIP**：上传到可公网访问、直链可下载的位置——GitHub Releases、jsDelivr、npm 静态资源或自建对象存储均可。记下 **http(s) 直链**。
3. **登记注册表条目**：在 `registry.json` 新增一条，至少填 `name` / `title` / `version` / `download_url`（直链）；建议填 `description`、`author`、`license`、`repository`、`features`、`icon`。字段含义与校验见 [§3 注册表字段](/plugin-registry)。`version` 与 ZIP 内 `manifest.json` 保持一致，升级时两者一起改。
4. **发布注册表**：
   - **加入公共注册表**：向 [music-free-plugin](https://github.com/ansgoo/music-free-plugin) 提交 PR，把条目合入 `artifact/registry.json` 并把 ZIP 放进 `artifact/`。
   - **自建注册表**：自己托管一份 `registry.json`，把 URL 发给用户在「插件商店 → 订阅注册表」里添加；也可只在本机实例单独订阅。
5. **刷新缓存**：公共注册表走 jsDelivr 时有 CDN 缓存，更新后不生效就清一次：

   ```text
   https://purge.jsdelivr.net/npm/musicfree-plugin@latest/artifact/registry.json
   ```

> 老插件（无 `formSpec`）同样按以上流程发布，只是管理端会以 JSON 编辑器呈现配置（见 §3.1）；想要表单化配置先按 §3 补 `formSpec` 再发版。

### 11.2 设备插件（独立进程）

设备插件与刮削插件**共用同一份注册表、同一个商店**，条目用 `type` 区分（`scraper` 默认 / `device`），商店按类型筛选展示，用户订阅同一个 `registry.json` 即可一键安装两类插件（小米音箱在社区注册表里就是一条 `type=device` 条目，见 `/plugin-collection`）。

打包时**必须为每个要支持的宿主各打一份二进制**：`entry.platforms` 以 `<goos>/<goarch>` 为键、值落在 `bin/` 下（如 `linux/amd64`、`darwin/arm64`）。安装时引擎按自身 `GOOS/GOARCH` 精确匹配、只解压宿主那份，包里没有当前平台会在写入任何文件前拒装并列出支持平台清单。详见 [设备插件开发 / §11.1 多架构打包](/device-plugin-development#multi-arch)。

发布途径：

- **Release Device Plugins 工作流**：在 `music-free` 仓库手动触发 Actions → **Release Device Plugins**（`device-plugin-release.yml`），它扫描所有 `manifest.type == "device"` 的插件、执行各自 `build.sh`、校验 ZIP 内 manifest 与声明平台的二进制，然后把形如 `xiaomi-0.4.12.zip` 的安装包**和一份自动生成的 `registry.json`** 一起发布到 [music-free-plugin](https://github.com/AnsGoo/music-free-plugin) 的一个 GitHub Release。用户订阅 `.../releases/download/<tag>/registry.json` 即可在商店一键安装。前置条件：`music-free` 仓库配置 `secrets.PLUGIN_REPO_TOKEN`（对 `music-free-plugin` 有 `contents: write`）；Release tag 可手动指定，留空自动生成 `device-plugins-<UTC 时间>`。
- **登记到常驻注册表**：也可按 §11.1 把一条 `type=device` 条目写进社区 jsdelivr 或自建注册表，`download_url` 指向 ZIP 直链；公共 CDN 更新后记得清缓存。
- 用户也可绕过商店，下载 ZIP 后在「插件 → 设备插件」页手动上传安装（离线环境常用）。
