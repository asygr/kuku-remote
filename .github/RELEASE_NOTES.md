# KuKu Remote `v0.1.9.069` (2027-01-02)

**Add Native Windows 11 ARM64 Support, Fix French AZERTY & Non-QWERTY ISO Keyboard Physical Scancode Mapping, Fix Touch Keymap Viewport Drag Pass-Through & Cancel Jump Guard & 1 More Updates**  
*新增 Windows 11 ARM64 原生支持、修复法语 AZERTY 等 ISO 非 QWERTY 键盘物理扫描码映射、修复触控虚拟键位视角区拖动误透传直触与取消跳变等 4 项更新*

### 🐛 Bug Fixes
- **`input`**: Fix French ISO AZERTY and other non-QWERTY keyboards being interpreted as QWERTY on remote hosts (#144): inject layout-dependent keys via physical PS/2 Set-1 scancodes + KEYEVENTF_SCANCODE resolved against the foreground HKL on Windows, map physical scanCode before layout VK in Windows WH_KEYBOARD_LL hooks (Full & Lite) with VK_OEM_8 and AltGr multi-tab guards, prefer physical evdev+8 keycodes on Linux X11 XTest, and add macOS ISO IntlBackslash (0x64) mapping
- **`ui`**: Fix Touch Keymap viewport camera zone accidentally forwarding direct touch drags when 'Block direct touch' is unchecked (#143): movements past the 6px drag threshold now drive relative camera look only while non-dragged taps forward a single tap on release, and harden pointercancel/lostpointercapture to skip camera delta updates so reset (0, 0) cancel coordinates cannot cause sudden view jumps.
- **`agent-cli`**: Align mcp_allow_file_write with mcp_allow_terminal_exec on headless Linux kuku-remote-agent when --allow-mcp or Cloud enrollment allow_mcp is enabled so kuku remote cp works out of the box without MCP_SCOPE_DENIED, while preserving read-only profiles (terminal_exec=false) and explicit --no-mcp-write / --allow-mcp-write overrides

### ✨ Improvements & Architecture
- **`windows`**: Add native Windows 11 ARM64 (aarch64-pc-windows-msvc / win-arm64) support: map aarch64 Windows clients to the win-arm64 update slot, enforce host-matched PE64 machine architecture verification (AMD64 0x8664 vs ARM64 0xAA64) during CorePatch OTA, and add GitHub windows-11-arm CI and release jobs (#63)

### 📋 中文更新说明
- **[优化 · `windows`]** 正式新增 Windows 11 ARM64（aarch64-pc-windows-msvc / win-arm64）原生客户端支持：客户端自动识别 win-arm64 更新槽位，系统服务与核心补丁（CorePatch）PE64 校验按主机架构严格区分 AMD64（0x8664）与 ARM64（0xAA64）防跨架构误刷，并接入 GitHub windows-11-arm 零警告门禁与发布流（#63）
- **[修复 · `input`]** 修复法语 ISO AZERTY 等非 QWERTY 键盘远控输入被误识别为 QWERTY 的问题（#144）：Windows 被控端改按物理 PS/2 Set-1 扫描码配合 KEYEVENTF_SCANCODE 与前景窗口 HKL 注入，Windows 主控端 WH_KEYBOARD_LL（Full/Lite）优先按物理 scanCode 映射并缓存吞并释放键码（补齐 VK_OEM_8 与 AltGr 多标签防误触），Linux X11 XTest 优先走物理 evdev 键码（evdev+8），macOS 补齐 ISO IntlBackslash（0x64）映射
- **[修复 · `ui`]** 修复触控虚拟键位「视角触控区」在未勾选「屏蔽该区域直触点击」时拖动同时误触发画布直触的问题（#143）：超过 6px 拖动阈值后仅执行镜头旋转，未拖动直接抬起时再补发点击透传；同时加固 pointercancel / lostpointercapture 取消事件不触发镜头位移计算，避免浏览器归零坐标导致视角甩动。
- **[修复 · `agent-cli`]** 修复 Linux 无头被控端（kuku-remote-agent）开启 --allow-mcp 或云端一键接入授权（allow_mcp）后，虽已放开 terminal_exec 但 mcp_allow_file_write 仍保持 false 导致 kuku remote cp 返回 MCP_SCOPE_DENIED 的问题；在 mcp_allow_terminal_exec 开启时自动对齐 file_write 权限，保留只读模式（terminal_exec=false）与显式 --no-mcp-write / --allow-mcp-write 细粒度覆盖能力

### 🙏 Community Contributors & Acknowledgements / 社区贡献致谢

- **[@star2000](https://github.com/star2000)** ([#143](https://github.com/kukuvm/kuku-remote/pull/143)): Keep touch keymap viewport camera drags out of direct touch input · 修复视角触控区未屏蔽直触点击时误透传拖动行为

### 📦 Official Build Artifacts & Verification

- **Windows x64**: `KuKu-Remote-windows-x64-setup.exe`, `KuKu-Remote-windows-x64.msi`, `kuku-windows-x64.exe`
- **Windows 11 ARM64 (`aarch64`)**: `KuKu-Remote-windows-arm64-setup.exe`, `kuku-windows-arm64.exe`
- **macOS Apple Silicon (`arm64`)**: `KuKu-Remote-0.1.9.069-arm64.dmg`, `kuku-darwin-arm64`, `kuku-remote-agent-darwin-arm64`
- **macOS Intel (`x86_64`)**: `KuKu-Remote-0.1.9.069-x64.dmg`, `kuku-darwin-x64`, `kuku-remote-agent-darwin-x64`
- **Linux (`x86_64` & `aarch64`)**: `.deb`, `.AppImage`, static `kuku-remote-agent-*`, `kuku-linux-*`
- **Android (`arm64-v8a`, fixed release keystore SHA-256)**: `full`, `controller`, `agent` APKs
- **iOS / iPadOS 14+ (`arm64`)**: `KuKu-Remote-ios-arm64-unsigned.ipa`
- **Verification**: Every binary and Split OTA archive is accompanied by `.sha256`, `SHA256SUMS.txt`, and GitHub Build Provenance Attestation.
