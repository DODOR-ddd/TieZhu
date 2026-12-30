# 贴祝 · 非官方 1.1.1-beta5 ARM64

个人非商业实验版，使用 [NeroNet 2.3.3](https://github.com/RinkaSK/NeroNet)。本项目与腾讯、NeroNet 项目组及 Termux 均无官方关系。只在你自己的设备和账号上使用。

## 安装与使用

只需要安装 TieZhu-1.1.1-beta5-arm64.apk。Android 8.0 或更高版本，64 位 ARM。建议预留 4 GB 空间并使用 Wi-Fi。如果正在使用上一版的外部 Termux 环境，先停止其中的服务，避免重复登录。新版不会访问或删除外部 Termux 文件。

1. 打开贴祝，先阅读使用须知、隐私说明和许可协议，点击「准备扫码登录」并确认。首次下载 Ubuntu 和 Linux QQ，两个安装文件合计约 240 MB，另需下载 Ubuntu 依赖。通知权限方便从通知栏停止服务。安卓 12 以上请在开发者选项里关闭「停用子进程限制」，并在电池设置里允许贴祝后台运行，否则 Linux QQ 的子进程会被系统结束。
2. 等待本机生成 Linux QQ 登录二维码。同一部手机的 QQ 相册扫码会被拒绝；请用另一台设备（电脑/平板/手机）与手机连同一个 Wi-Fi，在浏览器打开贴祝显示的临时局域网地址显示二维码，再用手机 QQ 的相机扫码确认；也可以截图后发到自己的另一块屏幕显示，或直接用另一台设备的 QQ 相机扫手机屏幕。临时地址带随机令牌，只提供当前登录二维码，登录或停止后关闭。二维码和地址请勿转发。相关局域网地址只用于本次登录，不要把它暴露到公网。
3. 回贴祝确认昵称和账号，点「开启悬浮窗」。在系统设置中允许贴祝显示在其他应用上层，再返回贴祝。
4. 打开 QQ，点悬浮球选群，左右滑动表情栏，点消息右边的表情即可提交。操作成功后可在当前浮窗会话里撤销。切换聊天时请在浮窗重新选群。不会自动判断当前 QQ 界面。
5. 长按悬浮球关闭浮窗。要结束整个环境，在首页或服务通知里点「停止本机服务」。若需要退出该设备，请在手机 QQ 设备管理中检查 Linux QQ 的授权，再在贴祝停止后选「清除本机数据」。清除会删除此应用的 Ubuntu、Linux QQ 与本地数据。

## 兼容性和隐私

- 贴祝使用 Termux 项目的 PRoot 在应用私有目录内启动 Ubuntu。无需另装终端，无需 root、无障碍、手机 QQ 安装包修改或手填令牌。安卓系统的授权和 QQ 登录确认需本人操作。
- 本版本是独立集成实验。上游只对 Termux proot-distro 的 Ubuntu 提供实验性支持，详见 [部署说明](https://github.com/RinkaSK/NeroNet/blob/main/docs/PROOT.md)。后台限制、内存不足、16 KiB 页、网络和系统对原生子进程的限制均可能导致安装或登录失败。模拟测试不能保证真机结果。非官方接入可能导致账号受限，建议使用小号。
- 本机另行运行的 Linux QQ 会向腾讯联网。NeroNet 能操作该账号，会保存消息库、媒体、运行日志及 OneBot 配置。前端在本机生成随机访问令牌和端口，使用 127.0.0.1 访问 OneBot。后端私有配置保存服务令牌，前端的令牌副本使用 Android Keystore 加密。到达扫码页时贴祝会临时开启一个带随机令牌的局域网网页，只提供当前 QQ 登录二维码；登录成功或停止服务后关闭。请只在可信 Wi-Fi 使用，不要转发地址或二维码。请勿向任何人提供登录码、登录截图、配置目录或令牌。
- 仅展示最近 25 条群消息中的有效群友消息。提交前复核账号、群、发送者和消息。网络异常时不自动重发。结果以 QQ 中实际显示为准。
- 安装报错时先检查存储与网络，点重试。P 开头表示运行环境检查未通过，D 表示安装阶段失败，R 表示本机进程退出。持续失败时请仅提供错误文字、手机型号和系统版本，避免提供二维码或聊天内容。

## 文件及来源

- AndroidManifest.xml、src 和 res 是安卓应用。assets/setup.sh 负责安装，assets/session.sh 负责启动、等待扫码与停止，assets/scan-qr.sh 只读取虚拟显示作为二维码识别的兜底。应用内「查看诊断信息」会汇总最近的安装、启动、QQ 输出和扫码日志并隐藏长网址和长令牌。
- APK 内含上游完整的 NeroNet Linux ARM64 with Node 发行归档。构建时校验 SHA-256。首次安装解压后调整上层 JavaScript 的 GPU 和代理启动选项，关闭默认「#状态」自动回复。上游的 native 组件、协议、版权及第三方声明保留原样。脚本不会修改 QQ 文件。许可及隐私说明见 assets 目录内的 LICENSE、LICENSE.zh-CN.md、EULA.md、PRIVACY.md。
- APK 不捆绑腾讯 QQ。Ubuntu Base 24.04.5 和腾讯 Linux QQ 3.2.36-55173 的 HTTPS 地址、长度和 SHA-256 在 Bootstrap.java 内固定。Ubuntu 包索引使用 Ubuntu 签名验证，镜像回退至清华镜像。若固定的发行文件下架，需要核实新版本后更新安装器。
- lib/arm64-v8a 为构建好的运行组件。vendor 内有 Termux PRoot 5.1.107.96、talloc 2.5.0 和 libandroid-shmem 0.7 对应源文件与交叉编译配置。native-build.sh 列出临时目录适配及进程清理变更。各组件按其各自许可证提供，详见 assets/COPYING.proot、assets/LICENSE.talloc、assets/LICENSE.libandroid-shmem 和 vendor 内的源码。附带 GPL-3 文本供 LGPL-3 参考。

## 从源码构建

Linux 下使用 JDK 17、Android SDK platform 35、build-tools 35.0.0、bash、curl、zip、openssl 和 sha256sum。配置 ANDROID_HOME 后运行以下命令。构建脚本会下载并校验官方归档。已下载时可设置 NERO_ARCHIVE 为其绝对路径。

```sh
bash build.sh
python3 tests/check_payload.py
bash tests/test.sh
```

若要重新编译原生组件，设置 ANDROID_NDK_HOME 指向 NDK r27c，准备 make、GNU awk、unzip、tar、Python 3 等常用构建工具后先从干净目录执行 bash native-build.sh。默认直接使用 lib 内随附二进制。构建产物位于 out 下。首次自建会创建本地签名，或用 SIGNING_FILE 和 TIEZHU_KEYPASS 指向自己的密钥库和密码。本源码包不含发布签名私钥，自签版不能直接覆盖不同签名的安装。

tests/test.sh 仅使用回环模拟服务，验证账号、选群和贴祝请求等。可传入两个绝对路径，分别对应 Ubuntu Base tgz 和 Linux QQ deb，额外验证哈希及解压。tests/check_payload.py 检查正式 APK、许可、原生文件、安装修改及延迟启动时的脚本行为。测试不登录真实账号。

## 1.1.1-beta5 测试范围

- 已安装的环境复用原有配置。优先等待 QQ 恢复登录，恢复后停止扫码辅助进程。移除了约两小时后主动停止的循环上限，短暂断线会先尝试重连。QQ 要求验证时仍需本人操作。
- 开启悬浮窗时预读上次选择的群。重开面板优先显示一分钟内的内存缓存并刷新，读消息与提交表情各用一个队列。贴祝不把预览写入磁盘，Linux QQ 自身仍保留本地数据。
- 提供 15 个内置表情，新增 🥚 💩 🤡 🐷 🥵。浮窗点「＋」可输入单个 Emoji 或十进制 Unicode 编号（如 129370），点「选用」后再点消息右侧提交。可保存 12 个自定义表情，长按可移除。不支持肤色组合、旗帜或多码点拼接表情。每次点击只操作一条消息、一个表情。撤销状态按本次悬浮窗会话分别记录。不同 QQ 版本可接受的表情和数量以实际结果为准。
- 首页「检查更新」读取 [GitHub Releases](https://github.com/DODOR-ddd/TieZhu/releases) 最近 20 个发布，含测试版。仅接受 v1.1.1-beta5 这类版本标签及对应的 TieZhu-1.1.1-beta5-arm64.apk 文件名。校验 HTTPS、长度、SHA-256、包名、版本与签名后，交由系统确认安装。发布者应沿用同一签名并递增 versionCode。
- 本版已做模拟接口、登录脚本和打包检查。真实扫码、账号恢复、消息延迟和表情支持需要真机反馈。请勿提交含有登录二维码、账号令牌或群消息的截图。

## beta5 诊断和安装修复

- 安装初期尚未生成 supervisor 日志会显示「尚未生成」，诊断页在后台读取日志末尾，避免加载整个大文件。配置文件正文不再进入诊断报告，复制前仍应核对账号及个人信息。
- Ubuntu 软件索引更新使用 15 秒连接/读取超时、一次重试以及每镜像约 3 分钟的总时限。主源失败自动切换清华镜像，双源失败时明确提示换网络后重试。Ubuntu 签名验证保留。已经安装好的环境不需要重新更新索引。
- 真机遇到索引等待时可先查看诊断信息，不需要清除数据。模拟测试只能验证超时切换逻辑，真实源的速度取决于手机网络。

## 下载

[下载 beta5 ARM64 APK](https://github.com/DODOR-ddd/TieZhu/releases/download/v1.1.1-beta5/TieZhu-1.1.1-beta5-arm64.apk) · [完整源码与构建依赖](https://github.com/DODOR-ddd/TieZhu/releases/download/v1.1.1-beta5/TieZhu-1.1.1-beta5-source.zip)

APK SHA-256 `0693c5ccbbca5a7fda7848fc258c0c549b74abd4a62235d508bc91bee5261844`
