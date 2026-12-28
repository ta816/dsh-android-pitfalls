# 踩坑经验手册（脱敏整理版）

> **许可：CC0 1.0 Universal（公有领域贡献）** — 作者已放弃全部著作权及相关权利，可自由复制、修改、分发、商用，无需署名。
> SPDX-License-Identifier: CC0-1.0 · 法律全文见同目录 LICENSE-CC0-1.0.txt 或 <https://creativecommons.org/publicdomain/zero/1.0/legalcode>

> 来源：Android 设备 + DeepSeek Harness（DSH）等长期实测记录汇总，时间跨度约 2026-10 ~ 2026-12。
> 已去除：个人身份/对话与健康家庭信息、本机端口号、路径与文件名、包名、设备型号、账号与密钥等可识别信息；保留全部可迁移的技术事实、判据与教训。
> 厂商私有行为（省电策略、adb 限制等）可能随系统版本/机型变化，换机需重新验证。

## 目录
1. 最高优先级铁律
2. 手机控制通道（Shizuku/rish/shell）
3. Shizuku 增强版经验
4. 输入与文本注入
5. 屏幕判据、点击、读屏、看图
6. 网络、下载、镜像
7. 安装、包管理、工具链
8. 备份、恢复与"遗书"
9. DSH 引擎、插件、配置、模型
10. 隐私、审计与安全体检
11. 已知不可行 / 别再试
12. 事故记录与开放问题

---

## 1. 最高优先级铁律

- **动屏三步**：先报「预计 N 秒 / 上限 M 秒」→ 等用户明确回「开始」→ 结束（无论成败）切回 DSH 并校验。
- **前台判据只认 topResumedActivity**，不看 mCurrentFocus（悬浮窗/覆盖层会骗过它）。
- 每次 tap 前必须**同一次 shell 内**校验目标 App 在前台，否则放弃（曾发生误点到 DSH 界面）。
- 硬时限 + watchdog；watchdog 只准 `kill -TERM`，**不准 `-KILL`**（会绕过收尾 trap）。
- **切回用任务聚焦**（把已有任务切到前台），不要新建 Activity 重进（会重建页面→卡加载页、丢路由跳到新对话）；任务 ID 会变化，每轮重取；失败就明说"请手动切回"，**不许假报成功**；判据不通过不算完轮。
- **失败即停**：同一件事连续失败 2 次就停下报告（Shizuku 冷连接热身除外）。
- **隐私三原则**：动手前不查看个人信息；只读与命令直接相关的最小信息，不做探索性浏览/画像枚举；敏感数据（联系人/短信/通话/相册/聊天/位置/通知/剪贴板/使用记录/其他 App 私有数据/日志全文）默认拒绝，确需先说明并经同意才放行。
- 截图与读图同属高敏操作：仅在任务需要时做，只用于本次任务，不额外留档/扩散。
- 改系统设置的实验：**先保存原值 → 测试 → 立即恢复并回读验证**（改前备份写私有目录）。
- 不改会让用户"失去输入能力"的全局状态：默认输入法、无障碍服务、锁屏、全屏悬浮遮挡；改动前记原值+留回滚。
- 不做：翻墙/VPN、盗版资源下载。
- 新开会话开场：先读交接文档（不会自动加载，必须主动读）→ 报令牌 → 跑护栏+环境自检（dsh-guard && dshenv）。
- 省 token：回复短、结论先行、不贴原始输出；不搞探索式试错；一次问清 ≤3 个问题；能一次 shell 跑完的不拆多次；已验证结论不反复核验。

## 2. 手机控制通道（Shizuku/rish/shell）

- 机制：已授权的 Shizuku 服务 → rish 客户端 → **uid=2000(shell)**（带 input 组），等价 adb shell，无需 USB。入口是封装好的 `phone` 命令（id/focus/apps/verify/inbox/audit/shot/gallery/tap/swipe/key/text/launch/watch/sh/play/nowplaying/ime-guard/self-test/dsh）。
- 依赖：Shizuku 服务必须在运行；重启手机后要重新启动并重新授权；应用换包名不会继承授权。
- **冷连接约 5.5 秒握手超时**：每段流程先热身（id 重试到通）；热了单次约 0.5 秒；手机通道单次调用实测 0.5~1.8 秒。
- 厂商可能限制 adb 权限（提示"使用 Shizuku 的应用无法正常工作"）：需在开发者选项开「USB 调试（安全设置）」（部分机型还有「USB安装」）；验证方式：shell 能成功写安全设置、能 `pm grant`（同值写入无副作用）；对应权限为 GRANT_RUNTIME_PERMISSIONS；开启后需重启服务生效。
- 厂商杀后台狠：给相关 App 都设「省电策略=无限制 / 允许自启动」，否则 Shizuku 会随机掉线（时好时坏）。
- 省电与后台：Doze 白名单（deviceidle whitelist）能把待机桶提到 EXEMPTED(5)，受限桶常见为 RARE(40)；`cmd appops set <pkg> RUN_ANY_IN_BACKGROUND allow` 可解除"禁止后台运行"（被设成 ignore 会导致后台必杀）。系统层改完后，厂商私有的省电策略/自启动仍要用户在界面点；最近任务里给 App 加锁也有帮助。
- Android 16+ 有「本地网络保护」权限，无线调试的发现/配对需要它被授予。
- `input text` 只适合纯 ASCII；中文 IME 活跃时连 ASCII 都会被扭曲（实测 Hello 变乱码）。准确文本不要依赖它。
- 中文输入可用路线（实测）：屏幕范围含真实屏 + 无障碍 setText（原生 `android_ui_input`），不切输入法、不弹键盘；写后逐字核对字段；清空用 clear:true。无障碍未开时该类工具会报错，只剩纯 ASCII 的 shell input（且要先清占位）。
- `am broadcast` 即使没有任何接收者也会打 result=0，**不能当送达证据**。
- 应用无法枚举共享存储（分区存储）：共享存储目录无法被应用枚举（find 恒为空）→ 只能查已知目录。
- 虚拟屏：输入坐标按虚拟屏自身像素；语义树需无障碍；纯特权通道只能坐标操作。

## 3. Shizuku 增强版经验

- 增强版用自有包名安装，可与原版共存；只认原版包名的第三方 App 需要装增强版自带的**兼容中心**（转发 binder/权限请求）；另有占用原版包名的"直替版"，不能与原版同装。
- 删掉原版后，控制通道必须换成**增强版自带的 rish 客户端**（加载器优先找增强版包名）；继续用旧版 rish 会一直超时。
- 界面显示「正在运行 版本 -1 / 再次启动来升级到版本 X」= 当前连上的仍是旧协议服务；重启一次服务才会切到新服务（新服务以新的进程名运行）。
- 并存时可能残留原版的无主服务进程（旧服务未随卸载退出）——无害，重启后消失。
- 首次用新通道会弹授权框，需在屏幕上点允许。
- 增强版文档要点（未逐项实测）：SU 桥接、本地 ADB 代理（固定端口）、透明 shell 拦截、兼容中心、各功能模块可单独开关、Root 模式/设备所有者模式等。

## 4. 输入与文本注入

- **血泪教训**：曾把系统默认输入法切成 App 自带的注入输入法组件、用完没切回 → 用户键盘消失、WebView 收不到按键、无法下新指令，最后只能卸载 App 才恢复。→ **默认禁止启用/切换应用自带 IME**；文本输入优先 shell `input text`（ASCII）。
- 需要非 ASCII 时才考虑 IME 方案，且必须：先保存输入法基线 → 用完立刻恢复 → 长任务/可能崩溃前确认基线还在。
- 异常时先跑 ime-guard：默认输入法一旦变成 App 自己就立即恢复；可同时禁用 enabled_input_methods 里的自建 IME 防误触。
- 已判死：拼音+点候选（`uiautomator dump` 不包含输入法窗口，候选栏看不到；中文 IME 激活时 input keyevent 字母不会落进输入框）。
- 输入框判据：**占位提示（hint）可能被算进字段 text**（搜索类 App 常见）→ 注入前必须先 clear；"发送按钮存在/enabled"不能当"可发送"判据，必须读输入框 `text` 非空。
- 聊天类 App 实测要点：搜索框占位会被算进去，清空后内容恰好等于目标名才点下方同名结果；落点必须是聊天页；聊天页 dump 稀疏/标题不暴露 → 用「聊天信息」类页面核验身份，名字不符就中止；单 Activity 只能靠内容判据；发送前确认输入框文本一致再点发送，发送后输入框应清空且出现该条消息。
- 聊天数据库无 root 读不到：翻旧记录只能靠滚屏逐屏读；只能读当前可见内容，滚动会改屏需先报备。

## 5. 屏幕判据、点击、读屏、看图

- 判断"界面是否到目标页"用**结构判据**（控件构成、activity+内容）；不要拿 Activity 名字（叫 Splash 的也可能是主页）或任务可见性当判据。
- 点列表项要点 **clickable 祖先**中心；若祖先面积 > 文字面积×4，改点文字本身，否则可能点空被吞。
- 取界面：优先无障碍语义树（快）；uiautomator dump 慢（4~11 秒/次，1000+ 节点）且大界面会超时/稀疏（某音乐 App dump 仅 46 节点且无页面标志）→ 不能只靠 dump；必要时截图+视觉模型复核（要在切回前读，切回后屏上已是 DSH）。
- dump 用 `--compressed`；**绝不在循环里重复 dump**。
- 读屏优于截图：`screenread` 把当前屏转纯文本（解析完即删；临时文件放共享数据临时目录——shell 身份写不进应用私有目录，会报成功但 0 字节）；读屏算查看用户信息，只在用户点名时读。
- 归纳类任务：用户把屏停到目标页 → 读屏 → 按格式归纳；只提与任务相关信息，不复述无关内容。
- 看图白名单原则：首选用户直接把图粘贴进对话；其次放进指定收件箱目录；再次用户点名某个文件才读；**默认拒绝**相册/媒体/聊天目录及含"私密/secret/vault/locked"等关键词的路径（命中即拒绝并记审计）。不靠黑名单——普通相册也常混证件/票据/聊天截图。
- 图片/视觉踩坑：免费视觉模型 max_tokens 只能 [1,1024]，超长/密集画面证据会被截断；偶发参数错误改走 CLI；**Android 上 Node 起 Node 子进程必失败**（bad ELF magic / expected absolute path），必须经 bash 包装器；插件更新会覆盖 Android 适配补丁，需重打；改配置后重启引擎工具才可用；Google/Anthropic 系接口被墙超时，国内可用智谱 GLM-4V-Flash / 硅基流动 / 阿里云百炼；截图+读图按隐私规则约束。
- 读 APK 信息：aapt2 在 Termux 源已 404 → 用 python3+zipfile 挖字节码/原生库/资源表里的字符串判断。

## 6. 网络、下载、镜像

- 实测：GitHub 直连约 10KB/s、常被 reset；api.github.com 元数据快（~1s）；Release 资产走 objects 域也慢/不稳；raw.githubusercontent 不稳定；jsDelivr CDN 被墙（fastly 备用 301）。
- **开源加速方案 Xget**（AGPL，有公共实例）：把 `https://github.com/<owner>/<repo>/...` 换成 `https://<Xget实例>/gh/<owner>/<repo>/...`，支持 release/archive/raw。实测探针 130KB/s，16.9MB 整包约 30 秒（~550KB/s）。
- **下 GitHub 前先小探针测速选源**：`curl -r 0-524287 -m 15 -o /dev/null -w '%{http_code} %{size_download} %{speed_download}' <源>`，别直接 curl github.com。
- 已失效/坑：ghproxy.cfd 是挂羊头域名（返回 HTML 假页，别用）；ghproxy.link 只是导航页；多数公共 GitHub 镜像已不通；ghproxy.net 可用但慢（单线程 ~13KB/s，8 线程 ~67KB/s）。
- 断点续传：连接常 reset → `curl -C -` 循环重试（实测有连续 30 次 rc=35 后才成功）；完成后用官方 Release API 的 digest（sha256）校验，对不上删重下。
- 长下载用 **setsid/nohup 脱离工具会话**后台跑（工具的后台 job 会随调用中断消失）；进度写 log 用 tail 看。
- 备用手段：GitHub API 取文件 raw（Accept: application/vnd.github.raw）；取 release 资产（Accept: application/octet-stream，可续传但慢）；Release API 的 digest 字段做校验。
- 国内镜像：npm/pnpm→npmmirror；pip→清华 simple；Termux 包→主源失败自动回退清华；Go/Maven/Docker/Google Fonts 等有对应镜像。
- npm 报 `Unknown env config "store-dir"` 是 pnpm 传的环境变量，无害。
- 安全提醒：免费"加速器/VPN"类 App 隐私风险大（VPN 权限可看全部流量），别装；跨境办公/学习走学校或公司合规线路。

## 7. 安装、包管理、工具链

- 厂商禁止 shell 安装 APK：pm install 静默 255；install-write 不支持路径；stdin 流式失败；file:// 意图被拒等 → **装 APK 只能用户手点**。
- "安装包"列表会扫到备份 APK → 旧版本备份要改名（如 .bak）防止误点重复安装。
- 架构要匹配（arm64 vs x86_64），选错直接崩；App 内"检查更新"可能因资产命名 bug 恒报无对应架构 → 手动下载更稳。
- 两个不同包名的 DSH 版本是两个独立应用（数据不继承），且都占同一固定本地端口 → **不能同时运行**，否则卡加载（EADDRINUSE）；停/卸旧版解决。
- 首次启动等快照解压完成，别强杀（可能半残）；新装应用留足存储（解压 1~2GB，建议余 5GB）。
- 自建包管理器（Termux 包）经验：apt 不可用（无 dpkg 数据库、索引格式下线）→ 自研 dsh-pkg（update/install/--force/list/search/restore）：
  - Termux deb 内是旧的绝对路径前缀→ 必须先暂存解包再 tar 管道展平进前缀；直接解到前缀只会造嵌套树（等于没装）。
  - **绝不改二进制里的路径**；只改文本（含 NUL 视为二进制）。改 ELF 路径会移动段偏移 → coreutils 报废，ls/cat/head/tail/wc/timeout 全变"成功但无输出"（极具欺骗性）→ 用系统自带工具诊断，`install --force` 重装修复。
  - node 递归深拷贝会 SIGSEGV(139) → 用 `tar -cf - . | tar -C <目标> -xf -`。
  - 路径归一化脚本要排除自身源码（曾把替换常量改掉）。
  - 系统自带的 timeout 执行私有目录程序被 SELinux 拒绝。
  - 已装验证：python/pip/rsync/clang/tesseract/ffmpeg/numpy/pillow/jq/ripgrep/tree/tmux/htop/nano/unzip/zip/file/git/openssh/wget/cmake/make/pkg-config 等（累计 97~173 包规模）。
  - 库类包/纯库名视为已装（存在性检查会误判）；缓存 deb 校验魔数 `!<arch>`，坏了删掉重下；版本号带冒号要归一化并带 epoch 回退重试。
  - 装包会覆盖包装脚本 → 装完重放包装器；包装器（git/curl/tesseract）用于注入固定路径/环境变量；tesseract 找旧路径 → 注入 TESSDATA_PREFIX；OCR 不认 P1 文本 PBM，要 P4；测试图用 python3+pillow 渲染。
  - pip 编不出 pillow → 用系统包管理器装 python-pillow。
  - 编译测试不能写 /tmp → 用应用私有临时目录。
  - 共享存储(FUSE)不保存执行位 → 迁移文件后 chmod。
  - **本 App 内跑不了 proot/chroot 的 Linux 用户态**：① 所有 execve 被 LD_PRELOAD 改写为 Android linker 执行；② SELinux 禁止直接 execve 私有目录文件；③ glibc/musl loader 经 Android linker 必失败（Could not find a PHDR）。替代 = 原生 Termux 包；未验证的最后手段 qemu-user（预计慢 5~20 倍）。
  - Android 上默认 bash-sandbox（bwrap/landlock）不可用会 fail closed → 需要换成兼容 Termux 的 shell 插件。
- 应用私有目录 vs 共享存储：卸载会删私有数据（备份必须放共享存储或外部）；共享存储重装后在；运行配置在私有目录——在共享目录改导出的配置不生效，要走「导出→编辑→导入」；控制台可直接改私有配置。
- 工作区路径带空格 → 禁止 `for f in $(ls …)`（会被拆词），用 `while IFS= read -r f; do …; done`。
- 无障碍服务状态会自己漂移（开过又掉）→ 每次现查，不信任旧记录。

## 8. 备份、恢复与"遗书"

- 起因：曾两次把自己写死：① 把前缀里的 ELF 当文本改路径，解释器坏了；② 给工具插件写了半截 confinement（开了 confine 没给 sandboxPolicy）→ 插件挂载抛错、引擎启动卡死。→ 必须有"自己改不坏的地方"的外部副本。
- 暗号「写遗书」= 立即完整备份并逐项校验（由护栏工具自动做）。
- **必须在共享存储**（放 /data 下会被拒：卸载会连私有目录一起删）；内置检查：路径命中 /data、Android/data、Android/obb 直接拒绝执行。
- 双份冗余：主份+镜像；用非本 App 身份能读到 = 确认不是应用私有。
- 内容：每日一份（配置+会话+undo快照+自建工具+包记录 ≈22MB；插件 node_modules ≈59MB；sha256 清单；恢复急救卡）；不随日期清理的底料（装包前的前缀核心库+node ≈135MB；旧版本 APK 备份；profile 尸检包；包记录）。
- 保留：先校验通过（gzip -t / 条目数 / sha256）才删更早日期；默认只留最近 1 天；日备排除 deb 缓存（133MB）。完整备份+生成遗书实测约 14.5 秒。
- **tar.real 不能 exec 子进程** → tar -z/-j 必报 `gzip: Cannot exec...` → 用管道：打包 `tar -cf - … | gzip > x`；解包 `gzip -dc x | tar -x -C 目录`；查看 `gzip -dc x | tar -tf -`。
- 备份含密钥（凭据/视觉配置）→ 不外传、不截图归档；外置盘备份自动排除隐私项（会话/凭证/收件箱），要加参数才包含；`--with-cache` 才备缓存。
- 恢复顺序（App 起不来）：读最新诊断包的 reason → undo_list → undo_restore(mode=id) → 完全起不来 undo_safe_mode on（禁用全部用户插件保证能开）→ 最后才遗书恢复（新 App 控制台先演练，--apply 才真写）→ 重启 → 包管理器 update && restore 重建环境 → 换库换崩解前缀核心包。
- 恢复演练：给沙箱目录即演练、逐文件校验；曾验证关键文件全一致、恢复脚本能解析记录装回。
- 备份工具：rsync 增量 + sha256 校验清单 + 日志；机身备份含会话；外置盘自动排除隐私。

## 9. DSH 引擎、插件、配置、模型

- 改配置/插件文件前快照，改完校验：JSON/YAML 语法 + 不变量（有 confine 必须有 sandboxPolicy）+ 引擎区指纹；违规时从当日快照回写、坏文件隔离。
- 每个会话第一条命令跑护栏（幂等、秒级）：当天没快照就做一份（留 3 天，排除 node_modules），随后自动校验并生成遗书；一并跑环境自检（通道/无障碍/输入法/屏幕范围/镜像/遗书）。
- 已知误报/残留，不要乱动：undo 工具 doctor 把**数组型 bundle patch** 误报"缺 patch，DSH 会中止"（是合法多 patch）→ 别因此改 bundle 清单或进安全模式；个别悬空依赖链接（目标包全机不存在）→ 只在调用时炸，无法重指；设置文件缺失走默认无害。
- undo 工具能力：list / restore(undo|redo|id) / diff / recent / doctor / compact / export / import / prune / safe_mode / snapshot / message_list / message / scan；restore 不销毁当前状态（先存 pre-restore 快照）；safe_mode 只能手动、无自动兜底；崩溃提示会给出可回滚快照；快照含用户插件代码（可回滚坏插件改动）；依赖变更需 `--frozen-lockfile` 同步；会话文件健康扫描/修复（单帧布局 bug 曾致崩溃，可修/隔离）。
- 模型配置：provider 用官方；模型名用正名（旧名会下线/自动路由）；"设置界面保存的默认模型会覆盖配置文件 pin"；配置改动需**重启引擎**才生效（当前会话不受影响）。
- 推理强度参数（reasoningEffort off/low/high/max，默认 high）是首字延迟最大来源；省时改 low/off；可设 maxTokens 上限与 stream 提前出字。价格分时段（工作日高峰 2 倍，其余半价）；搜索/抓取类工具 2026-11 起收费（5元/千次）。
- 性能排序（卡顿真凶）：思考强度 > uiautomator dump(4~11s) > 手机 shell(0.5~1.8s)。新会话最便宜提速；长会话上下文越大首字越慢。
- 插件：可装市场插件（pnpm）；README 版本要求可能高于 peer 软门槛（非硬性）；手工 tarball 安装 + profile 补丁层注册（注意 YAML 语法）；改动后必须重启引擎；`--dump-config` 可验证配置层解析；应急回滚 = 恢复补丁备份 + 删插件目录。
- 插件挂载失败（半截配置）会让引擎卡启动；引擎崩溃/启动卡死会自动生成诊断包（脱敏日志+环境+logcat，令牌替换为 ***）；新任务开新会话，别带几百轮报错历史拖累模型。
- 引擎端口固定：两个 DSH 版本同装/同跑会抢同一端口（卡加载、EADDRINUSE）；停掉一个。
- 未声明的权限不能授权（如 Manifest 没写录音权限就无法录音）；纯 WebView 应用没有任何系统语音助手服务。
- **系统语音助手入口实验（已回滚）**：把某"实体配置项"里的包名/类名改指向目标 App 后，手动长按电源键仍打开原厂助手（shell 注入长按也无效）→ 该配置不是实际入口（或组件类型不被接受回退原厂）。真正入口是系统默认"数字助理角色/VoiceInteractionService"或系统硬编码；要替换需：目标 App 提供带 RECORD_AUDIO 的助手 Service/Activity + 语音识别（DeepSeek 无语音模型，需第三方 STT 或系统识别）+ TTS/显示；root 阶段可用 hook/禁用原厂助手。**结论：只改设置没成功，仅作未来路线。**
- Android 没有 `pm check-permission` 命令（可改用 dumpsys package 看权限授予状态）；adb shell 能 `pm grant` 成功即说明厂商限制已解除。

## 10. 隐私、审计与安全体检

- 三原则同上；敏感命令默认拒绝（退出码 3）并写审计；每次调用留痕（含被拒的）；审计日志主份+镜像，用户可查全部历史记录。
- 安全体检方法论：第三方应用清单 → 多敏感 op 的 AppOps 持有者 → 在机上取交集只看第三方 → 解析包信息找侧载/近期安装 → 可疑包挖 APK 里的域名/中文串/品牌痕迹。
- 一次体检结论（去敏）：未发现恶意软件；三个"看似可疑"查明为耳机控制类（悬浮窗/蓝牙/保活正常）、开源跳广告工具（需无障碍、源码公开）、随机包名侧载媒体类 App（休眠、无危险授权，用户确认无害）。
- 注意权限组合风险：无障碍 + 悬浮窗 + 后台保活 是高敏组合，装前慎重。

## 11. 已知不可行 / 别再试（一次性清单）

- 厂商禁 shell 安装 APK（手点唯一）。
- 本 App 内跑 proot/chroot 的 Linux 用户态。
- 应用枚举共享存储。
- 输入法广播注入（result=0 不代表送达）。
- 拼音+候选中文输入路线。
- `input text` 处理中文/在中文 IME 下的准确 ASCII。
- native 应用直接 spawn node 跑自身（Android 上必失败）。
- aapt2 读 APK 标签（404）。
- 改 ELF 二进制里的路径。
- 用 tar -z/-j（本环境需管道）。
- 用 mCurrentFocus 判前台。
- 用 am start 重建 Activity 来切回（会丢页面状态）。
- 把"发送按钮存在"当可发送。
- 用 dump 单点信息判定页面。
- 无上限的循环重试。
- 在共享目录改导出配置企图生效。
- 两代 DSH 同装同跑。
- 改系统语音助手实体配置项想替换入口（实测无效）。
- 把默认输入法切到自建 IME 不还原。

## 12. 外部存储（OTG / 存储卡）经验

- 拷贝完必须**先 sync 再安全弹出/卸载**，然后才拔线；未安全弹出曾导致 18 个文件全变 0 字节、FAT 坏过一次（卷不可挂载）。
- 连接不稳（多次掉线）时换线 / 用读卡器 / 直接连电脑；卡有索引文件时，拷完要重启设备或触发媒体更新才识别新文件。
- 外置盘备份注意隐私排除项与容量；外置存储上的脚本/可执行文件可能保不住执行位，拷回机身要 chmod。

## 13. 事故记录与开放问题

- 诊断包共 28 个：engine-died × 24、engine-boot-hung × 3、undo-gate × 1。
- 两次"把自己写死"根因：ELF 被改、插件半截 confinement。
- 排查顺序：诊断包 reason → undo 回滚/安全模式 → 遗书恢复。
- 改进结果：护栏（外部日快照+写入门禁）+ 遗书（共享存储+镜像）+ 失败即停 + 每会话首条命令自检。
- 开放问题：厂商隐藏限制只在被测机型实测过（换机重验）；qemu 替代 proot 未验证；视觉模型长输出能力有限；Shizuku 增强版新特性（AVF/设备伪造/网络治理等）未实测；部分配置文件缺失按默认值运行（无害）。

---

**一句话总结**：先备份、先探速、先测权限；判据要硬（topResumedActivity / 输入框 text / sha256 / 结构），改前留原值、改后回读，失败两次就停，结束必须收尾并验证。
