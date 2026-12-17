# ByteKSSL

字节系 APP `libsscronet.so` 证书校验补丁库（KernelSU / Magisk 模块 `byte_sscronet_kill` 的按需下载源）。

本仓库只存放补丁后的动态库、清单与说明，不包含任何 APK 或原始应用文件。

## 目录

- `libs/`：13 个补丁库（arm64-v8a / armeabi-v7a），每个库只把 `SSL_CTX_set_custom_verify` 的第二个参数 `mode` 从 1 改为 0（两处调用点各改 1 字节）。
- `manifest.json`：模块版本、变体 SHA-256 与大小、19 个应用的包名与变体映射。

## 在模块 WebUI 中使用

模块 WebUI 的“设置”里选择 **GitHub 仓库** 模式，默认已指向本仓库：

- 仓库：`L-aros/ByteKSSL`
- 分支：`main`
- 下载源地址：`https://raw.githubusercontent.com/L-aros/ByteKSSL/main/libs/<变体>.so`

国内直连 `raw.githubusercontent.com` 可能不稳定，可在 WebUI 的“GitHub 代理”里选择或填写代理前缀（会把完整 raw 地址拼在代理后面）：

- `https://gh-proxy.com/` + `https://raw.githubusercontent.com/...`
- `https://ghproxy.net/` + `https://raw.githubusercontent.com/...`
- `https://cdn.jsdelivr.net/gh/L-aros/ByteKSSL@main/libs/<变体>.so`（jsDelivr CDN，独立路径）

下载后 WebUI 会用 `variants.js` 里的 SHA-256 校验，不一致会丢弃重下。

## 补丁库清单

| 文件 | SHA-256（前 16 位） | 大小（字节） | SHA-256 |
|---|---|---:|---|
| `libs/arm32_fanqie_changting.so` | `DCC08E77DD01E16D` | 3634700 | `DCC08E77DD01E16D05057DA70418923BF1E271DBEADE3776AE093374DF6F601C` |
| `libs/arm32_hongguo.so` | `85BDF69A84915C16` | 3672148 | `85BDF69A84915C169EB39522F93C5AC43924EE846E5B4CDB746E61F42097100D` |
| `libs/arm32_jianying_xigua.so` | `EACC61D1D8CDBE59` | 3456812 | `EACC61D1D8CDBE59CA198D5E179E16C27EAEB67836360AEE6BFDC911B3D1D80B` |
| `libs/arm32_overseas_3226.so` | `B639C626F80E3FBC` | 3457052 | `B639C626F80E3FBC02E4E65809051F8A83A32CF0698C33F9BCB7C872A50D9CAD` |
| `libs/arm32_qishui_2210.so` | `5D92115D8E04E46A` | 3614100 | `5D92115D8E04E46A506C48B3CF716ADA88D659354350FFF2D53DB065EEC3C202` |
| `libs/arm32_xingtu_1650.so` | `F221641553908022` | 3648108 | `F2216415539080225B567D22AEA048802314055A209D6FB10FEC6683DBE11015` |
| `libs/arm64_common_416.so` | `40FFF753483C0E0A` | 5192864 | `40FFF753483C0E0A2B89E3C48D56E040924D80DB4F339705EEFB9838D3523304` |
| `libs/arm64_doubao_1620.so` | `EE6672E5AF770D49` | 7153312 | `EE6672E5AF770D4997CF84347F8653EEA712147DC621A14B3D796DA9D5349020` |
| `libs/arm64_fanqie_dongchedi.so` | `0A2F2BE513DC7548` | 6252992 | `0A2F2BE513DC75481B5ED184317E5919D60F8C11F39C47FD7358AE3BF86023DD` |
| `libs/arm64_overseas_3226.so` | `AC400B22DACC0740` | 5886416 | `AC400B22DACC07403D29610E69069CD74BC2B6B53D9357E8B90ED290B0E2E1D4` |
| `libs/arm64_suibian_414.so` | `E6C8EE2244F888D2` | 5152312 | `E6C8EE2244F888D2090378992DA76F3B0036366074601B407386C26548233731` |
| `libs/arm64_toutiao_1950.so` | `4830AD33A3684092` | 4634952 | `4830AD33A3684092235B7F7C8CA72588875E25D89BB01E3C24EFC1680EFA5D4A` |
| `libs/arm64_xingtu_1650.so` | `FEF0DA3E59AC28FD` | 5973416 | `FEF0DA3E59AC28FDE8D6E6311E7BAD53F35705F552724A1295B91E0AF779E23F` |

## 应用映射

| 应用 | 包名 | 变体（架构: 变体） |
|---|---|---|
| 抖音 | `com.ss.android.ugc.aweme` | arm64: `arm64_common_416` |
| 抖音极速版 | `com.ss.android.ugc.aweme.lite` | arm64: `arm64_common_416` |
| 抖音火山版 | `com.ss.android.ugc.live` | arm64: `arm64_common_416` |
| 抖音精选 | `com.ss.android.yumme.video` | arm64: `arm64_common_416` |
| AI抖音 | `com.ss.android.ugc.aweme.hubble` | arm64: `arm64_common_416` |
| 随变 | `com.ss.android.spark` | arm64: `arm64_suibian_414` |
| 多闪 | `my.maya.android` | arm64: `arm64_suibian_414` |
| 抖音海外版 (32.2.6) | `com.ss.android.ugc.aweme.mobile` | arm64: `arm64_overseas_3226` / arm32: `arm32_overseas_3226` |
| 今日头条 | `com.ss.android.article.news` | arm64: `arm64_toutiao_1950` |
| 头条搜索极速版 | `com.ss.android.article.lite` | arm64: `arm64_toutiao_1950` |
| 西瓜视频 | `com.ss.android.article.video` | arm32: `arm32_jianying_xigua` |
| 番茄免费小说 | `com.dragon.read` | arm64: `arm64_fanqie_dongchedi` |
| 番茄畅听 | `com.xs.fm` | arm32: `arm32_fanqie_changting` |
| 红果免费短剧 | `com.phoenix.read` | arm32: `arm32_hongguo` |
| 剪映 | `com.lemon.lv` | arm32: `arm32_jianying_xigua` |
| 醒图 | `com.xt.retouch` | arm64: `arm64_xingtu_1650` / arm32: `arm32_xingtu_1650` |
| 汽水音乐 | `com.luna.music` | arm32: `arm32_qishui_2210` |
| 豆包 | `com.larus.nova` | arm64: `arm64_doubao_1620` |
| 懂车帝 | `com.ss.android.auto` | arm64: `arm64_fanqie_dongchedi` |

## 说明

- 原始 APK 与原始 `.so` 未修改；补丁库仅供本地学习与安全研究使用。
- 每个库对应特定编译产物（原始库哈希见 `manifest.json` 的生成记录或项目脚本 `Patch_all_sscronet.py`），不同版本的应用请按实际库选择变体；模块挂载逻辑不限制 APK 版本，但错配可能导致应用异常。
- 补丁后的 SHA-256 与大小以 `manifest.json` 为准。
