# 鹅鸭杀 com.seayoo.ggd 1.1.15 — 逆向数据报告

> 样本：`C:\Users\35557\Downloads\vivo办公套件\鹅鸭杀_1.1.15.apk`
> 采集时间：2026-12-05 18:53 +08:00
> 三态标注：**[Observed]** 工具直接返回 · **[Inferred]** 基于证据推断 · **[Unknown]** 未覆盖

---

## 1. 基础元数据 [Observed]

| 项 | 值 |
|---|---|
| 包名 | `com.seayoo.ggd` |
| 版本 | `1.1.15` (versionCode 31) |
| 签名 | CN=ggd, OU=Combo, O=Seayoo · SHA256 `FD:E6:BA:5A:D8:30:1A:E4:70:E7:7B:25:ED:62:F6:F5:5A:FA:31:DA:BD:A0:D4:A7:4C:D5:51:76:0D:C3` · SHA256withRSA 2048 · 有效期 2024-09-14 → 2124-08-21 |
| 编译 | targetSdk 33 / minSdk 23 / platformBuild 13 |
| Application | `s.h.e.l.l.S` ← 爱加密(ijiami)加固入口 |
| 主 Activity | `com.seayoo.sdk.ComboSDKMainActivity` (launchMode=1, exported) |
| 自定义 Activity | `com.ggd.sdk.MainActivity` |
| build-guid | `1faa3afefad6462c802c9745c8c7e7df` |

## 2. 包体结构 [Observed]

- 大小 1,902,025,499 B (≈1.77 GB)；28,270 条目；解压后 ≈2,036 MB
- 顶层：`assets/` 26,889 · `res/` 1,201 · `lib/` 62 · `META-INF/` 90
- 扩展名 Top：`tex` 12,328 · `icon` 4,607 · `manifest` 2,621 · `skin` 2,267 · `sda` 1,073 · `ui` 1,043 · `effect` 839 · `xml` 728 · `elem` 658 · `atlas` 624 · `role` 328
- 最大条目：`lib/arm64-v8a/libil2cpp.so` 99.1 MB · `lib/x86_64/libil2cpp.so` 101.35 MB · `libunity.so` 24 MB · 多个 `.scene` 28/27 MB

## 3. 技术栈判定

| 层 | 结论 | 依据 |
|---|---|---|
| 引擎 | Unity 2021+ IL2CPP | `libil2cpp.so` + `assets/bin/Data/` + `global-metadata.dat` |
| 热更 | **HybridCLR** | so 内字符串 `HybridCLR.RuntimeApi::GetRuntimeOption` / `InterpreterImage::` / `Method body is null` |
| 网络 | **Unity Netcode for GameObjects (NGO)** + Unity Transport (UTP) | 大量 `Unity.Netcode.Runtime:Unity.Netcode.*` 类型；`ServerRpc`/`ClientRpc` 消息结构 |
| 序列化 | protobuf-net | `protobuf-net.dll` + `ScriptingAssemblies.json` |
| 外层壳 | **爱加密 (ijiami)** | `assets/ijiami.dat` (10.44 MB) + Application `s.h.e.l.l.S` |
| 代码加密 | **CDPH 自定义容器** | 8 个热更 DLL 全部 `CDPH` 魔数；metadata 也被加密 |
| 其他 SDK | 极光推送 / 华为 HMS / 小米 / OPPO / vivo / TapTap / 抖音 / 微信 / QQ / 微博 / Crasheye / 数数(Thinking) / 网易 UU | Manifest meta-data + 权限 |

## 4. 加密体系（关键）[Observed]

### 4.1 热更 DLL（CDPH 容器）
8 个文件位于 `assets/res/hot/`，全部同头：

| 文件 | 大小 |
|---|---|
| `AssetExt.dll.bytes` | 76 KB |
| `Common.dll.bytes` | 2.55 MB |
| `Gameplay.dll.bytes` | 174 KB |
| `Goose.dll.bytes` | 13.56 MB |
| `Loading.dll.bytes` | 97 KB |
| `MiniGame.dll.bytes` | 963 KB |
| `UGC.dll.bytes` | 5.33 MB |
| `UIExtension.dll.bytes` | 47 KB |

**统一头（32 B）**：
```
43 44 50 48 01 00 00 00 01 00 00 00 00 00 00 00
A8 03 26 34 3D 4B 08 22 28 F6 7C BB 0A 4A 42 4D
```
- `CDPH` = magic
- `01 00 00 00` ×2 = version/flag
- `A8 03 26 34 3D 4B 08 22` = **8 字节公共 tag**（与 metadata 共享，疑为 key seed/session tag）[Inferred]
- 0x18 起为高熵密文，**非标准 zlib/gzip/lz4 流**（实测 deflate 解压失败）

### 4.2 global-metadata.dat
```
DA FE 57 13 CC 8B D7 00 A8 03 26 34 3D 4B 08 22 ...
```
- 标准魔数应为 `AF 1B B1 FA`（0xFAB11BAF）→ 已加密
- offset 0x10 同为 `A8 03 26 34 3D 4B 08 22`，与 DLL 共享 → 同一加密套件 [Inferred]

### 4.3 Goose.dll.bytes 内部结构 [Observed]
- 0x18 后大段高熵；0x53F28C 处出现**明文 `BSJB` (.NET metadata 签名)** + `v4.0.30319` + `#~`/`#Strings`/`#US`/`#GUID`/`#Blob` 流表
- 证明：容器内**部分区段是明文 .NET 元数据**，只是 PE 头/方法体被擦除或加密
- 偏移 0xB0000 起可见明文字符串（被截断的类名）：`ActionPlayerContext`、`ActiveChallengeSkiingDuck`、`BurgerKingTask` 等
- `CDPH` 全文仅出现 1 次（偏移 0）

### 4.4 明文类名样本（从 CDPH 容器直接提取）[Observed]
```
ActionPlayerContext / ActionPlayerOwner / ActionSkillItem / ActionSkillPanel
AssassinateMeetingSubSkill / AwakeShootSubSkill
ActiveChallengeSkiingDuck / ActiveGooseBuddiesSquarePopUI
ActivityGooseandDuckHunt / ActivityBurgerKingTaskUI / ActivityDuckBazaarUI
...
```
→ 游戏逻辑类名可读，但方法体 (IL) 需解密

## 5. 明文游戏数据（可直接用）[Observed]

### 5.1 角色/职业 `assets/res/ugceditor/1/game_setting/game_info_career.json`
```json
"careerList": [
  {"id":1,"name":"大白鹅","unitId":20001,...},
  {"id":2,"name":"鸭子","unitId":20002,...}
]
```

### 5.2 技能配置 `assets/res/ugceditor/1/game_setting/game_info_role.json`
- **大白鹅**：闪避(1级,前扑无敌) / 治疗队友(2级,5秒治疗1点) / 投掷板砖(3级,击晕1.5秒) / 隐形(4级,持续3秒)
- **鸭子**：攻击(1级,扇形1点伤害) / 扫描(2级,小地图显示所有鹅瞬时位置) / 钩子(3级,拖拽) / 飞行(4级,移速+50%持续8秒)

### 5.3 其他配置
- `official_map_ids.json`: `[1,2,3,4,2000,100,101,102,502,500,501]`
- `server.json`: `http://192.168.1.1:8001/`（占位/离线默认）
- `config.json`: `app_id=788474`, `screen_orientation=sensorLandscape`
- `assets/res/ugceditor/res_editor_item.json` 104 KB（UGC 物品表，完整）

### 5.4 资产清单 [Observed]
- `assets/res/role/` 978 个 `.role`（角色/Spine 动画）
- `assets/res/scene/` 1,722 项；主地图 `.scene`：paradise_city / egypt_city / mallard_manor / blood_haven / goose_chapel / mayan_temple / mother_goose / amusement_arcade / 各 ugc_* 变体
- `assets/res/action/` 41 个 `.action`（动作/礼包 ID）
- 8 个热更 DLL（见 4.1）

## 6. 网络端点（明文）[Observed]

来自 `assets/ComboSDK.json` + 预解析域名：
```
https://gamer-api.seayoo.com
https://ggd.seayoo.com/app
https://account.seayoo.com
https://api.seayoo.com
https://account-game-api.seayoo.com
https://ggd.seayooassets.com
https://account.ggd.seayoogames.cn
wss.ggd.seayoogames.cn          ← WebSocket 游戏服
dns_id=3217 / dns_key=Q5VawzhUcsWqgDd4 / encrypt_type=aes
```
- scheme: `ggd://` / `seayooggd://` / `https://`
- 推送：JPush `JPUSH_APPKEY=6694f3999d3ef1d2a5e08baa`；小米 `MI-5592039926667`；OPPO `OP-042d26be...`

## 7. 运行时环境 [Observed]

- ADB 在线设备：`127.0.0.1:16384`（V2245A / Android 15 / PD2245）
- **KernelSU root 可用**：`su -c id` → `uid=0(root) context=u:r:ksu:s0`
- 游戏**尚未安装**在设备上（`pm path com.seayoo.ggd` 为空）
- 本机 frida / frida-server / lz4 / zstandard 均未安装；`pip` 可用（Python 3.11）

## 8. 已落盘文件

```
C:\Users\35557\逆向\goose.apk                              # 硬链接到原 APK（ASCII 路径）
C:\Users\35557\逆向\extract\AndroidManifest.txt            # 明文清单
C:\Users\35557\逆向\extract\badging.txt / permissions.txt
C:\Users\35557\逆向\extract\lib_arm64-v8a_libil2cpp.so     # 99 MB
C:\Users\35557\逆向\extract\assets_bin_Data_Managed_Metadata_global-metadata.dat
C:\Users\35557\逆向\extract\assets_res_hot_Goose.dll.bytes # 13.56 MB
C:\Users\35557\逆向\extract\data\                            # 5,354 个配置/清单/资源文件
C:\Users\35557\逆向\extract\il2cpp_strings.txt             # 63,712 条字符串
```

## 9. 三态收尾

- **已答**：包名/版本/签名、包体结构、技术栈、加密体系、明文游戏数据、网络端点、运行时条件
- **部分答**：CDPH 归属 [Inferred 为 HybridCLR 商业版代码加固或易盾 il2cpp 保护，无公开定论]
- **未解**：CDPH 解密算法；`A8 03 26 34 3D 4B 08 22` 语义；被加密的方法体 IL
- **下一步（需运行时）**：装游戏 → 装 frida-server → hook `InterpreterImage::load`(搜 `image can't be init again` 定位) 或 `HybridCLR_RuntimeApi__LoadAssemblyFromBytes` dump 解密后 DLL → 用 frida-il2cpp-bridge / Il2CppDumper 出 `dump.cs` → 定位网络协议与关键逻辑
