# mios-flasher-ios 同步上游新版本 SOP

> 上游每发一版 Android 刷机工具，iOS 这边的完整同步流程。本仓库已按此流程对齐到 **v1.6.2**。
> 最后更新：2026-12-21。配套一键脚本：`scripts/sync_upstream.py`。

---

## 0. 一句话记住

**判断"协议变没变"是整个流程的核心**：没变就只换资源文件 + 改校验值；变了才需要移植代码。
绝大多数更新（v1.5→v1.6.2 全部）都只是固件/主题内容更新，协议层零改动。

---

## 1. 环境准备（一次性）

| 工具 | 用途 | 本机安装位置 |
| --- | --- | --- |
| Python 3.9+ | 一键脚本 | 系统已有 |
| JDK 17 | jadx 运行依赖 | `C:\Program Files\Eclipse Adoptium\jdk-17.0.21.10002-hotspot` |
| jadx 1.5.7 | APK 反编译 | `D:\Downloads\Compressed\jadx-1.5.7.zip`（解压后用 `bin/jadx.bat`） |
| git | 版本控制 | 系统已有 |

> Windows 的 bash 里 java 不在 PATH，脚本会自动探测 JDK；手动用时需：
> `export JAVA_HOME="/c/Program Files/Eclipse Adoptium/jdk-17.0.21.10002-hotspot"`
> `export PATH="$JAVA_HOME/bin:$PATH"`

**仓库与权限**：
- 上游（只读）：`ampm801031-ux/ninebot-tft-miui-firmware`
- iOS 原仓库（无写权限）：`Wwwht123/mios-flasher-ios`
- 你的 fork（有写权限）：`Kennics/mios-flasher-ios` — 推送和 Actions 都在这
- 本地 remote：`origin` = 你的 fork，`upstream` = 原仓库
- 提交身份（本仓库局部）：`Kennics` / `Kennics@users.noreply.github.com`

---

## 2. 标准流程（每次更新）

假设上游发了新版本 `vX.Y.Z`，当前iOS仓库对齐的是 `vA.B.C`。

### 第 0 步：开工前先发预下载清单（必做）

在下载/分析之前，先运行：
```
python scripts/sync_upstream.py vX.Y.Z vA.B.C --prepare
```
把输出清单（每个 APK 的文件名、大小、SHA-256、下载链接、存放目录）发给用户，让用户用自己的下载器提前下好放进清单目录。**等用户确认文件就位再继续后续步骤。**

> 原因：GitHub 直连慢/断连，让用户先下能省掉大量等待（用户明确要求）。脚本会自动校验 SHA 并复用用户下好的文件，不会重复下载。

### 第 1 步：拉新包

下载上游新 APK：
```
gh release download vX.Y.Z --repo ampm801031-ux/ninebot-tft-miui-firmware
```
或浏览器打开 Release 页手动下 `miosflasher_vX.Y.Z.apk`。

> **实战经验**：GitHub Release 直连在国内很慢甚至断连。两个办法：
> ① 让用户自己下载后放进工作目录（脚本会自动复用，前提是 SHA 对得上）；
> ② 8 段 Range 并行下载（实测从 30KB/s 提速到几 MB/s）：
> ```bash
> URL="https://github.com/.../releases/download/vX.Y.Z/miosflasher_vX.Y.Z.apk"
> TOTAL=15687664; PARTS=8; SIZE=$((TOTAL/PARTS))
> for i in $(seq 0 7); do
>   START=$((i*SIZE)); END=$(( (i==7) ? TOTAL-1 : (i+1)*SIZE-1 ))
>   curl -fsSL -r ${START}-${END} -o part_$i "$URL" &
> done; wait
> cat part_0 ... part_7 > miosflasher.apk; sha256sum miosflasher.apk
> ```

### 第 2 步：判协议是否变了（核心）

反编译新旧 APK，比对四项：`static final` 常量、方法集合、字符串字面量、类字段。

```bash
jadx -d dec_old --no-res miosflasher_vA.B.C.apk
jadx -d dec_new --no-res miosflasher_vX.Y.Z.apk
diff -rq dec_old/sources dec_new/sources | grep differ
```

**判定规则**（v1.6.0→v1.6.2 实战）：
- 类文件数应完全一致（2740=2740）。类清单有增删 = 协议可能变了。
- 差异文件里，`kotlin*` / `kotlinx*` / `androidx*` / `com/google*` / `android/support*` 是**第三方库反编译噪声**（jadx 不稳定输出，如多一行 WARN 注释、方法名 `close`→`cancel` 但实现体相同），**不算改动**。这正是 SOP 原文说的 "Method not decompiled 是反编译失败不是改动"。
- 只关注 `com/mios/` 下的差异。v1.6.2 唯一实质差异是 `MainActivity.java`，且仅改了 `SHA256_MIOS_TFT`/`SIZE_MIOS_TFT` 常量和界面文案 → **协议零改动**。
- 若 `com/mios/` 下出现方法集合/字符串/字段实质差异 → 必须把新逻辑移植进 `MiOSFlasherCore` 并补测试。

> 一键脚本已内置这套比对逻辑（`protocol_diff`），会自动过滤库噪声。

### 第 3 步：换资源 + 改代码

从 APK 提取资源并算校验值：
```bash
unzip -j -o miosflasher.apk 'assets/*' -d App/Resources
sha256sum App/Resources/*
```

**必须改的 7 个文件**（SOP 原文只提了 AppModel，实际这 7 个都要改，漏一个就编译失败或版本错乱）：

| 文件 | 改什么 |
| --- | --- |
| `.github/workflows/build-ipa.yml` | 下载 URL、APK 文件名、**5 个资源 SHA 清单**、IPA 文件名里的版本号 |
| `App/AppModel.swift` | `miosAsset` 的 `expectedSize`/`expectedSha256`、所有版本号文案 |
| `App/Views/ContentView.swift` | 版本号文案、特性说明行（按上游 release notes 更新） |
| `project.yml` | `MARKETING_VERSION` → 新版本，`CURRENT_PROJECT_VERSION` +1 |
| `PackageValidationTests.swift` | 固件 size/MD5、EVA 主题 size/CRC32（**注意只改 EVA，BMW/KTM 若未变则不动**） |
| `App/Resources/README.md` | 版本号文案 |
| `README.md` | 头部版本号 + 加一段"vX.Y.Z 同步记录"表格 |

**校验值怎么算**（Python，脚本已自动化）：
- 资源 SHA：`hashlib.sha256`
- 固件整包 MD5：`hashlib.md5(整个 bin)`
- 固件分区大小：D2X5 头 128 字节后是 ZIP，`zipfile.ZipFile(bin[128:])` 读各分区 `file_size`
- 主题 CRC32：`zlib.crc32(整个 ntm) & 0xFFFFFFFF`

> **注意**：Release 附件的资源与 APK 内 `assets/` 资源实测 SHA 一致，用哪个算都行，但 CI 是从 APK 内提取的，校验清单要按 APK 内的值。

### 第 4 步：验证 + 云编译

```bash
# 本地能做的（Windows 无 Swift，跳过 swift test）
git diff                      # 逐项核对改动
python -c "import yaml; yaml.safe_load(...)"   # 或肉眼查 YAML 缩进/无 tab

# 提交推送（触发 macos-15 Actions）
git add -A && git commit -m "sync upstream vX.Y.Z: ..."
git push origin main
```

Actions（约 5 分钟）会跑：核心测试 → xcodegen → xcodebuild → 签名 → IPA 验证。
全绿后在 Actions 页面底部 Artifacts 下载：`MiOSFlasher-ipa`（unsigned + adhoc）、`MiOSFlasher-ipa-hotspot`（带热点权限）。

> 想挂 Release：打 tag `git tag vX.Y.Z-ios && git push origin vX.Y.Z-ios`，会再触发一次编译并自动把 IPA 挂到 Release。

### 第 5 步：成果复核（拿到 IPA 后必做）

解包 IPA 核对内置资源确为新版本，别只看文件名：
```bash
unzip -t MiOSFlasher-ipa.zip          # zip 完整性
unzip -q MiOSFlasher-ipa.zip
unzip -q out/MiOSFlasher-*.ipa 'Payload/MiOSFlasher.app/*' -d extracted
sha256sum extracted/Payload/MiOSFlasher.app/mios-tft.bin   # 必须等于官方 SHA
python3 -c "import plistlib; print(plistlib.load(open('.../Info.plist','rb'))['CFBundleShortVersionString'])"
```
这次 v1.6.2 实测：`mios-tft.bin` SHA `c00844a2…`、版本 `1.6.2`、build `16`，5 个资源全对。

### 第 6 步：签名安装（用户自己操作）

- **普通用户**：Sideloadly 导入 `unsigned.ipa` → 填自己 Apple ID → 签名安装 → 手机信任证书。免费账号 7 天过期需续签。
- **TrollStore 环境**：直接装 `adhoc.ipa`，永久有效。
- **hotspot 版**：带 `NEHotspotConfiguration` 权限，仅 TrollStore 等特殊环境生效，普通 Sideloadly 用不上。

装后使用：BLE 连接 → 首次配对 60 秒内按车把键 → 读 Wi-Fi 参数 → 手动连车机热点 → 刷固件/管主题。
**刷前确认 TFT 版本 2.5.15（0x025F）；新 .ntm 不覆盖旧槽位，先删旧槽位。**

---

## 3. 一键脚本用法

```bash
# 开工前：只输出预下载清单（链接/SHA/存放路径），发给用户提前下好
python scripts/sync_upstream.py vX.Y.Z vA.B.C --prepare

# 用户下好后：预览（不写文件，只看会改什么 + 所有校验值）
python scripts/sync_upstream.py vX.Y.Z vA.B.C --skip-protocol

# 实际执行（含反编译比对）
python scripts/sync_upstream.py vX.Y.Z vA.B.C \
  --jadx /path/to/jadx.bat --apply
```

脚本做：拉包（自动复用本地已下好的 APK）→ 反编译比对 → 提取资源算全部校验值 → 改 7 个文件 → 打印报告。
**脚本不 commit、不 push、不触发 Actions**；改完务必人工 `git diff` 复核，再按第 4 步推送。

参数：
- `--prepare`：只输出预下载清单，不下载不改动（开工前第一步用）
- `--jadx PATH`：jadx 路径（不传则从 PATH 找）
- `--skip-protocol`：跳过反编译比对（赶时间或已确认协议没变；此时清单里旧版 APK 标为可选）
- `--workdir DIR`：临时工作目录（默认 `~/mios-sync-work`）
- `--apply`：实际写文件；不加则只预览

---

## 4. 踩坑记录（都是这次真实遇到的）

1. **推送 403**：Kennics 对 Wwwht123 无写权限。解法：用 GitHub API 自动 fork 到 Kennics（`POST /repos/Wwwht123/mios-flasher-ios/forks`），origin 指向 fork。
2. **fork 落后于上游**：GitHub fork 创建时是旧快照（7bd38fb），本地 clone 的是新 HEAD（66a075b）。因为是 fast-forward，直接 push 成功。
3. **git 无提交身份**：报 `unable to auto-detect email address`。解法：`git config user.name/email`（本仓库局部）。
4. **大文件下载慢**：见第 1 步的 8 段并行下载。用户明确要求：下载卡住先暂停让用户自己下，不要硬等。
5. **测试期望值正则误伤**：`totalBytes` 正则会匹配全部 3 个主题，必须 `count=1` 只改 EVA；数字格式化别用 `f"{n:,}".replace(",","_")`（会把参数分隔逗号也换掉），用 `f"{n:_}"`。
6. **CI 从 APK 内取资源**：workflow 里 `unzip -j apk 'assets/*'`，所以校验清单必须对应 APK 内资源，不是 Release 附件（虽然实测两者一致）。
7. **Fixtures 不进 git**：测试固件/主题夹具被 `.gitignore` 忽略，本地放进去能跑 `swift test`，CI 里会自动 XCTSkip。

---

## 5. 版本对照速查（截至 v1.6.2）

| 资源 | v1.6.0 | v1.6.2 |
| --- | --- | --- |
| `mios-tft.bin` | 4,158,692 B / `b8b2cee6…` | 4,160,624 B / `c00844a2…` |
| `eva_system01.ntm` | 414,576 B / `fb5975c7…` | 439,936 B / `549f2597…`（flags 0x15ff） |
| `bmw_id8.ntm` | 950,664 B / `d0bfc31a…` | 未变 |
| `ktm_track_big.ntm` | 482,000 B / `de5bf4ad…` | 未变 |
| 原厂回滚包 | 3,995,664 B / `5e1ad2ce…` | 未变 |
| 固件整包 MD5 | `36d046fd…` | `99a17341…` |
| EVA 主题 CRC32 | `0x214E4A33` | `0x6963D93A` |
| 协议层 | — | 零改动 |
