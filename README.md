# ESP32-C3 桌面时钟

合宙 AirM2M Core ESP32-C3 + ST7789 240×240 方屏做的桌面小时钟。

**通信全走蓝牙**：PC 连上它推时间、推 Claude Code 的输出。没有 WiFi，也就没有配网、DHCP、IP 地址漂移这一整套问题。

> **代价**：蓝牙上不了互联网，所以时钟的时间来自 PC。PC 关机或不在蓝牙范围内时，时钟靠内部 RTC 继续走（会慢慢漂），PC 一回来就自动校正。

## 功能

- **时间由 PC 推送** —— 连上时推一次，之后每 5 分钟一次
- **两种表盘风格** —— 经典（矢量字体）和像素（自绘 5×7 点阵块），BOOT 长按 3 秒切换，选择存在 NVS 里
- **大号数字表盘** —— `HH:MM` 自适应缩放铺满屏宽，下方是秒和日期
- **中文定时提醒** —— 到点整屏显示提醒语，默认 11:59 提醒吃饭、17:59 提醒下班
- **BOOT 键播 GIF** —— 按一下播一遍，播完自动回到时钟
- **Claude 状态灯** —— 顶部一个彩色圆点表示 Claude 的状态：灰 还没跑过 / 黄 工作中 / **蓝 子 agent 或工作流运行中** / 绿 完成 / 红 出错
  - 字幕文字仍在后台照常接收（BLE 的 STATUS 里能读到），但**不画出来**。想恢复文字回显，把 `src/main.cpp` 里的 `kShowTickerText` 改成 `true`
- **屏幕旋转可配** —— 改 `platformio.ini` 里的 `SCREEN_ROTATION` 即可

## 硬件接线

实测引脚如下（注意：常见的 `airm2m_core_esp32c3_240x240` 配置写的是 **DC=6 / CS=7 / RST=10**，与本机实测**不一致** —— 这三个脚是轮换关系，照抄那套会黑屏）：

| 屏幕 | ESP32-C3 |
|---|---|
| SCL / SCK | GPIO2 |
| SDA / MOSI | GPIO3 |
| CS | GPIO6 |
| DC | GPIO10 |
| RES / RST | GPIO7 |
| VCC | 3.3V |
| GND | GND |
| BLK / LED | 不接（背光由硬件处理，软件不要驱动 GPIO11） |

另外用到的引脚：

- **BOOT 键** = GPIO9（内部上拉，按下为低）
- **板载指示灯** = GPIO12/13，代码里拉低关掉

> GPIO12/13 在 ESP32-C3 上默认是内部 flash 的 SPIHD/SPIWP。本板 flash 跑 **DIO 模式**（启动日志 `SPI Mode : DIO`），只用两根数据线，所以这两个脚空闲可用。**若把 flash 改成 QIO 模式，必须去掉 `initBoardLeds()`**，否则会直接崩。

## 编译烧录

```bash
pio run -t upload      # 编译并烧固件
pio run -t uploadfs    # 把 data/ 打包成 LittleFS 镜像烧进去（首次必须执行）
pio monitor            # 看串口日志
```

烧完后设备会广播名为 **`esp32-clock`** 的 BLE 外设。这时屏幕显示 `waiting for BLE...`，等 PC 连上推时间。

### 依赖

第三方库合计约 158MB，**未纳入版本库**。克隆后需要自行下载到 `lib/`：

| 目录 | 来源 | 版本 |
|---|---|---|
| `lib/LovyanGFX` | https://github.com/lovyan03/LovyanGFX | 1.2.31 |
| `lib/AnimatedGIF` | https://github.com/bitbank2/AnimatedGIF | 2.2.0 |
| `lib/esp_littlefs` | https://github.com/joltwallet/esp_littlefs | v1.22.3 |
| `lib/esp_button` | https://github.com/espressif/esp-iot-solution 的 `components/button` | 4.2.1 |

两个容易踩的坑：

- `lib/LovyanGFX` 必须包含 `src/lgfx/Fonts/` 下的字体（中文靠自带的 efontCN）
- `lib/esp_littlefs` 的 **git 子模块 `src/littlefs/` 在 GitHub tarball 里是空目录**，需额外下载 https://github.com/littlefs-project/littlefs

**下载后还有几处本地改动要重做**（清单写在 `platformio.ini` 顶部注释里）：给 LovyanGFX 加 `srcFilter` 排除未编译的日韩台湾字体、给 AnimatedGIF 加 ESP-IDF 分支、给 esp_littlefs 排除仅 IDF 6+ 需要的源文件等。不照做的话编译不过或构建极慢。

## 配置

**`include/clock_config.h`** —— 只放不含隐私的配置，已进版本库

```cpp
#define TZ_INFO "CST-8"   // POSIX 时区，东八区。只影响 localtime_r 的换算
```

时间本身不在这里配 —— 由 PC 通过蓝牙推送。

**`include/reminders.h`** —— 定时提醒

```cpp
static const Reminder kReminders[] = {
    {11, 59, "该吃饭了"},
    {17, 59, "该下班了"},
};

#define REMINDER_SHOW_SECONDS 60
```

**`sdkconfig.defaults`** —— 蓝牙/无线配置

```ini
# CONFIG_ESP_WIFI_ENABLED is not set   # 不用 WiFi，省 flash 和 RAM
CONFIG_BT_ENABLED=y
CONFIG_BT_NIMBLE_ENABLED=y
CONFIG_BT_NIMBLE_ATT_PREFERRED_MTU=247
```

> lwIP 不能一起关：`esp-tls` 等组件依赖它的 `sys/socket.h`，关掉会编译失败。没有 netif 在用，它基本只是躺在那儿。

## 连接与时间同步

设备是 BLE 外设，广播名 `esp32-clock`。PC 侧跑一个常驻守护进程：

```bash
pip install bleak
python tools/clock-ble-daemon.py
```

它做三件事：

1. 扫描并连上 `esp32-clock`（断了自动重连）
2. 连上时推一次时间，之后每 5 分钟一次
3. 在 `127.0.0.1:8765` 上收本机命令，转发到 BLE

**为什么需要守护进程**：Claude 的 `MessageDisplay` 钩子在关键路径上，超时预算只有 0.6 秒；而 BLE 建连要一两秒。所以钩子只往本机 socket 写一行，真正的连接由守护进程长期持有。

### 开机自启

开机自启指向的是**看门狗** `tools/clock-ble-watchdog.py`，由它来管守护进程。

**用计划任务（登录时触发）而不是启动文件夹。** 因为启动文件夹是靠 Explorer 在登录时
拉起的 —— Explorer 一崩那一步就跳过了，不会补跑。实测踩过：机器异常重启，登录时
Explorer.EXE 连崩两次，之后时钟就再也连不上了（日志停在重启前，没有任何报错）。

创建（当前用户即可，不用管理员）：

```powershell
$pythonw = "C:\Users\Intership003\.platformio\penv\Scripts\pythonw.exe"
$script  = "C:\git-program\esp32-clock\tools\clock-ble-watchdog.py"
Register-ScheduledTask -TaskName "ESP32 clock BLE watchdog" `
  -Action (New-ScheduledTaskAction -Execute $pythonw -Argument ('"' + $script + '"') `
          -WorkingDirectory "C:\git-program\esp32-clock") `
  -Trigger (New-ScheduledTaskTrigger -AtLogOn -User $env:USERNAME) `
  -Settings (New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries `
          -ExecutionTimeLimit ([TimeSpan]::Zero) -MultipleInstances IgnoreNew) `
  -Description "ESP32 desktop clock - keep the BLE daemon alive" -Force
```

看一眼 / 手动触发：

```powershell
Get-ScheduledTask -TaskName "ESP32 clock BLE watchdog"
Start-ScheduledTask -TaskName "ESP32 clock BLE watchdog"
```

看门狗每 10 秒查一次，两个条件都算异常、都会重启守护进程：

- 子进程退出了
- 子进程活着但 `127.0.0.1:8765` 没人监听（卡死）

另外它**只允许一个实例**（占 `127.0.0.1:8766` 当锁）—— 两个看门狗会各起一个守护进程
抢 8765，还会互相把对方当「守护进程挂了」来回杀。

> 加看门狗是有原因的：守护进程曾经在没有任何征兆的情况下退出过，而 `pythonw.exe`
> 下 `sys.stderr` 是 `None`，异常堆栈直接丢掉，日志停在「已推送时间」看不出任何
> 东西 —— 只能靠人发现「钟不走了」。现在两层都会把异常写进
> `%TEMP%\clock-ble-daemon.log`（看门狗的行带 `[watchdog]` 前缀）。
>
> 实测自愈：杀掉守护进程后约 20 秒内被重新拉起并连上设备。
>
> 代价：常驻约 60MB（4 个进程 —— venv 的 `pythonw.exe` 是重定向器，每层会再
> spawn 一个真实解释器）。

## BLE 协议

服务和特征都是 128 位 UUID（`BLE_UUID128_INIT` 是小端，见 `src/ble_clock.cpp` 顶部的说明）：

```
服务   7d9f0001-5a3e-4c1b-9e21-6b0c4c4f4b00
  ├─ CMD    7d9f0002-…   write        指令
  └─ STATUS 7d9f0003-…   read/notify  当前字幕状态（JSON）
```

CMD 负载是 `[opcode][body]`：

| op | body | 作用 |
|---|---|---|
| `A` | 文本 | 追加（实时回显） |
| `R` | 文本 | 整体替换 |
| `S` | `w`/`d`/`f` | 工作中 / 完成 / 失败 |
| `T` | 4 字节小端 Unix epoch | 设置时间 |
| `I` | 会话 ID | 换会话时清空字幕 |
| `M` | `0`/`1` | 显示风格：0 经典 / 1 像素 |

长文本分块发送，每块都带前缀；MTU 协商到 247 时每块约 200 字节。

## 表盘风格

两种，BOOT **长按 3 秒**循环切换（也可以从 BLE 发 `M0` / `M1`）。选中的风格写进 NVS，重启后保持。

| 风格 | 时间 / 秒 | 日期、字幕 |
|---|---|---|
| **经典**（默认） | `FreeSansBold24pt7b` 矢量字体，圆润、铺满屏宽 | 不变 |
| **像素** | 自绘 5×7 点阵，9px 方块，整行 234×63 | 不变 |

像素风的字模在 `src/main.cpp` 的 `kPixelGlyphs`（每行一个字节，低 5 位有效、bit4 在最左）。只收了 `0-9` 和冒号 —— 日期是细笔画小字、字幕是中文点阵字，点阵化收益低、可读性反而变差，所以那两行两种风格共用。

> 为什么自己画字模而不是把矢量字体放大：放大出来是「圆润的大字」，不是像素风。像素风的关键是**方块边缘和整格对齐**。

## 换 GIF

把 GIF 放进 `data/meme.gif` 后执行 `pio run -t uploadfs`。

建议先把 GIF **裁成 240×240**：固件运行时只取中间 240 列居中显示，320 宽的图两侧永远看不到，裁掉能省下约 1/5 的体积。

> 注意：这个 GIF 带透明通道、且用的是「透明 = 沿用上一帧」的帧间增量压缩。**重新编码时不要展开成完整帧**，那会丢掉主要的压缩来源（实测体积不减反增）。

## Claude 状态灯（可选）

原理是 Claude Code 的钩子在几种时刻通知脚本，脚本再经 BLE 告诉设备：

| 钩子 | 作用 |
|---|---|
| `MessageDisplay` | 流式输出逐批触发，送文字（设备收到文字就置「工作中」） |
| `PreToolUse` | 每次工具调用。拉起 `Agent`/`Task`/`Workflow` 时置「子 agent 运行中」（蓝） |
| `PostToolUse` | 子 agent 结束时减计数，回到「工作中」 |
| `Stop` | 一轮结束 → 完成（绿）。**但后台还有工作流在跑时保持蓝色**，不能误导成收工 |
| `StopFailure` | 出错（红） |

**为什么需要 Pre/PostToolUse**：`Workflow` 或 `Agent` 跑起来之后主会话既没有输出流、也不会立刻 Stop，光靠原来那三个钩子，屏幕会一直停在旧状态 —— 20 分钟的审计看起来像「早就干完了」。

子 agent 内部自己调工具也会触发 `PreToolUse`，所以脚本会记一个**每会话的子 agent 计数**（`%TEMP%\claude-clock-agents-<hash>`）：计数大于 0 时普通工具调用不会把蓝色冲成黄色。

文字默认**不显示**（只剩状态灯）。想看到文字，把 `src/main.cpp` 里的 `kShowTickerText` 改成 `true` 重新烧录。

### 启用步骤

**1. 让守护进程跑起来**（见上节）。

**2. 建 hook 配置。** 模板在 `tools/claude-hooks.example.json`，两种装法：

**只在本项目生效**（模板默认按这个写，用 `${CLAUDE_PROJECT_DIR}` 定位脚本）：

```bash
cp tools/claude-hooks.example.json .claude/settings.local.json
```

**在任意项目都生效**（时钟放桌上时更实用）。把整段 `hooks` 合并进 `~/.claude/settings.json`，并把脚本路径改成**绝对路径**（全局配置里 `${CLAUDE_PROJECT_DIR}` 会展开成当前项目，不是这个项目）：

```json
{ "hooks": { "MessageDisplay": [
  { "hooks": [ { "type": "command", "command": "python",
      "args": ["C:/git-program/esp32-clock/tools/claude-status-hook.py"] } ] } ] } }
```

> **两种装法只能选一个。** 同时配会让每轮推送两次。

**3. 重启 Claude Code 会话** —— hook 配置在会话启动时加载。

### 手动测试

不用等 Claude，直接往守护进程发命令就能验证链路：

```bash
echo "R测试文字" | python -c "import socket,sys;s=socket.create_connection(('127.0.0.1',8765));s.sendall(sys.stdin.buffer.read());print(s.recv(64))"
```

## 测试

`tests/` 里是**打真机**的 E2E 测试。

```bash
pip install -r tests/requirements.txt
set ESSPORT=COM5
pytest -v
```

| 文件 | 打什么 |
|---|---|
| `test_boot.py` | 复位真机，断言启动走到蓝牙开始广播（官方 pytest-embedded 的 `dut` 夹具） |
| `test_ble.py` | 通过守护进程发指令，读回设备状态断言（文本、状态、会话、时间） |

守护进程没跑或设备不可达时整体跳过，不会红一片。

> 串口断言只能用 **ASCII**：pexpect 的 encoding 默认是 None，中文模式会被按 ASCII 编码直接抛 `UnicodeEncodeError`。好在关键日志都有 ASCII 部分（`lcd ready`、`advertise`）。

**测不到的**：屏幕像素。渲染回归（「3 数字有丝线」那类）目前只能靠肉眼。

## 已知限制

- **提醒文字只能用 efontCN_24 覆盖到的汉字**，且字形固定、不可缩放。用了字库外的生僻字会显示空白。
- **中文点阵字库占 554KB flash**，所以分区表用了自定义的 `partitions.csv`（app 区 2MB），默认分区表 1MB 装不下。
- **GIF 播放需要 115KB 帧缓冲**，且必须 DMA 可访问 —— 实测堆里凑不出连续的 115200 字节，所以拆成了上下两块各 57600 字节。
- GIF 画面与时钟不能同时显示，播放期间时钟暂停刷新。
- **时间依赖 PC**：蓝牙不通互联网。PC 关机时靠内部 RTC 走，几小时会漂几秒到几十秒，重连后自动校正。
- **蓝牙范围约 10 米**，隔墙会明显缩水。时钟和 PC 最好在同一房间。
- **PC 必须开着蓝牙**。适配器存在但无线电关着时，守护进程会连不上（`Bluetooth radio is not powered on`）。

## 参考资料

- [espressif/esp-idf#12580](https://github.com/espressif/esp-idf/issues/12580) —— 早期 WiFi 版本踩过的软 AP DHCP 缺陷记录。现在这条路径已经整个删掉了，留作背景。
- 引脚与面板参数**均为本机实测**，不是照抄现成配置 —— 见「硬件接线」开头那条警告。
