<img src="keymap-drawer/eyelash60.svg" >

## ESB Dongle 模式（`esb-dongle` 分支）

本分支把 Eyelash60 的分体链路从 BLE 换成 Nordic ESB（2.4 GHz，硬件 ACK 重传），
只保留 **Dongle 模式**（无独立模式/模式切换）：

- **dongle**（nice_nano v2 + SH1106 OLED）：ESB 中心（central），仅 USB 连电脑；屏幕沿用原 dongle_display 布局（`ESB` 链路状态 + 键盘电量 `K xx%` + bongo cat/层名/修饰键）。
- **键盘**（Eyelash60 主控 nice_nano）：ESB 外设（单外设，pipe 0），整个 14x5 矩阵通过 ESB 上报给 dongle。

| 产物 | 刷到 | 说明 |
| --- | --- | --- |
| `eyelash60_dongle.uf2` | dongle（nice_nano v2 + OLED） | ESB central，USB HID，DYA Studio（仅 USB） |
| `eyelash60_peripheral.uf2` | 键盘主控（nice_nano） | ESB peripheral，含 SoftDevice |
| `eyelash60_peripheral_nosd.uf2` | 键盘主控（nice_nano） | 同上，`nrf52840-nosd` 版本 |
| `eyelash60_settings_reset.uf2` | 对应主控 | 清空设置时使用 |

三端固件必须同时更换，不能与旧 BLE 固件混用。

无线参数在 `boards/shields/eyelash60/eyelash60_esb.dtsi`：base-address `E1 4B 7A 55`，
pipe 0 prefix `0xE6`，跳频信道 `0x58..0x61`（88–97），锚点 `59 5D 61`。
dongle 与键盘编译同一个 ESB link 节点，参数不一致时无法通信。

OLED（`boards/shields/eyelash60/eyelash60_dongle.overlay`）：SH1106 128x64，保持原分支的
翻转/反色设置（`inversion-on`，无 `segment-remap`/`com-invdir`）；`width` 固定为 128
（8 的倍数，避免 LVGL 单色刷新区越界到 SH1106 第 131 列后回绕产生左侧白线）。
若实机画面整体偏移 1 像素，可把 `segment-offset` 在 `1` / `2` 之间切换。

显示模块已从外部 `zmk-dongle-display` 改为内嵌 `boards/shields/dongle_display/`（基于上游 main
并做 ESB 适配：电量来自 ESB pipe，标签为 `K`；输出状态显示 `ESB` + ✓/✗）。

### 已知限制

- ESB 帧 48 字节，分体 relay 上限为 type 12 / data 24，部分大包分体 RPC（如 BLE 管理）不可用；
  dongle 本地 DYA Studio（键位/设置/电量历史）仍经 USB 可用。
- ESB 链路无配对、无加密，仅适合同一房间自用，避免在该模式下输入密码。
- 原 keymap 中的 `&bt BT_SEL`、`&bt BT_CLR`、`&out OUT_TOG` 在 ESB dongle 上无蓝牙功能
  （`CONFIG_ZMK_BLE=n`），保留仅为了键位一致。
