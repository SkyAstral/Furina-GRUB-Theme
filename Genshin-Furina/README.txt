原神 · 芙宁娜 GRUB 主题

以 Wuthering-changli 的左菜单布局为基础。原始背景保持不变；深蓝面板、浅金选中框及标题为独立资源。
推荐分辨率：1920×1080、1600×900、1280×720。preview.png 为 1920×1080 排版示意，并非 GRUB 实机截图。

安装（会修改系统，执行前建议备份 /etc/default/grub）：
1. sudo cp -r Genshin-Furina /usr/share/grub/themes/
2. 编辑 /etc/default/grub，设置：
   GRUB_THEME="/usr/share/grub/themes/Genshin-Furina/theme.txt"
   # 保持现有 GRUB_GFXMODE，不降低分辨率。
   GRUB_TIMEOUT_STYLE=menu
   GRUB_TIMEOUT=5
3. 按发行版更新配置：Debian/Ubuntu 使用 sudo update-grub；Arch 通常使用 sudo grub-mkconfig -o /boot/grub/grub.cfg。
   其他发行版请使用现有的 GRUB 配置更新方式，不要猜测 EFI 下的输出路径。

恢复：还原 /etc/default/grub 中原来的 GRUB_THEME 等设置，再更新 GRUB 配置。
提供的图片版权属于其原作者。主题包未附带官方标志，标题为字体排版。

2026-10-14 可读性与启动调整：
菜单及倒计时改用 Unifont Regular 32，增大行距，文字改为白色/浅金色。
仅保留主题实际使用的 32px 字体，其余字体及原配置移到 backup-*，可恢复。
保持现有 GRUB 分辨率设置；GRUB_GFXPAYLOAD_LINUX=keep。
若启动过渡黑屏，可移除 GRUB_CMDLINE_LINUX_DEFAULT 中的 quiet splash，显示启动日志。
这些调整需要更新 GRUB 配置后重启验证，不保证解决显卡驱动接管引起的黑屏。
原 preview.png 是旧版示意图，不代表修改后的实机效果。

2026-10-14：移除顶部 logo.png 标题组件，保留 32px 菜单字体；取消降低 GRUB 分辨率的配置建议。

顶部文字栏已恢复，仅显示 GENSHIN IMPACT 英文和装饰线；不显示中文标题。

顶部英文文字栏显示尺寸放大至 644×238，为之前的两倍。

2026-10-14 实机照片修正：标题 PNG 预缩放至 644×238，避免 GRUB 原图最小尺寸撑大组件；左侧面板改为不透明，选中项加深，菜单下移并增加行距。保留背景、分辨率及 Unifont Regular 32 字体。主题引用路径不变。

2026-10-14 层级修复：GRUB canvas 反向绘制组件，因此将 panel.png 组件移到最后，避免不透明面板覆盖菜单、标题及倒计时。菜单保留 Unifont Regular 32，终端恢复 Unifont Regular 16，并恢复对应字体文件。需要 sudo update-grub 清理旧配置中已移走字体的引用。启动终端区域用于日志或错误输出，不通过透明化隐藏；实际启动效果需重启验证。

2026-10-14 透明背景调整：移除覆盖左侧 58% 的不透明 panel.png 组件，完整显示原始壁纸；仅菜单区及倒计时区保留半透明深色底（alpha 155/255），确保白色/浅金色文字清晰。字体、菜单位置及选中框保持原样。旧配置保存在 backup-transparent-*。
