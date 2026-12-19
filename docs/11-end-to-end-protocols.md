# 11 · 端到端全链路与逐跳协议：从按键到上屏

> 01–06 章按层讲零件，本章按**时间顺序**把它们串成一条线并落到协议细节：一次按键每一跳交给谁、数据长什么样、用什么协议/接口、函数调用和消息签名是什么、实测的 trace 长什么样。
> 标本：Debian 13 GNOME Wayland（**Mutter / GNOME Shell 48.7**，IBus **1.5.32**）+ 青简（**qingjian 0.4.1**，Rust `zbus` 写的 IBus 前端 + 独立 Server）+ 终端（kitty 0.45.0）/ GTK4 4.18.6。
> 源码定位：Mutter 在 `src/` 与 `clutter/clutter/`（本机同版本源码）；GNOME Shell JS 从 `/usr/lib/gnome-shell/libshell-16.so` 的 GResource 抽出；IBus 在 `third_party/ibus/`（1.5.35 快照，协议面与 1.5.32 一致）；青简在 `apps/linux/ibus/`、`apps/linux/server/`、`crates/qingjian-platform/`（v0.4.1 源码）。

## 1. 总览：一次按键要经过 8 跳

以「GNOME Wayland + 客户端启用 text-input-v3 + 当前输入源是 IBus 引擎（青简）」的主链路为例：

```
  ① 物理键盘                 HID Usage / AT Set2 scancode
      │
      ▼
  ② 内核 input 子系统        atkbd/usbhid → input core → evdev
      │  /dev/input/eventN ：struct input_event（type=EV_KEY, code=KEY_*, value=1/0/2）
      ▼
  ③ libinput（mutter 进程内，MetaSeatImpl 线程）
      │  库 API：LIBINPUT_EVENT_KEYBOARD_KEY（key=evdev code, state, time_us, seat_key_count）
      │  mutter 组装 ClutterKeyEvent（keysym/state/xkb keycode=evdev+8/unicode…）
      ▼
  ④ Mutter / Clutter 事件循环（meta_display_handle_event）
      │  ├─(a) meta_wayland_text_input_update → ClutterInputFocus 过滤
      │  │        → GNOME Shell 的 Clutter.InputMethod（GJS：js/misc/inputMethod.js）
      │  │        → D-Bus（IBus 私有总线）→ ibus-daemon → zbus 引擎（qingjian-linux-ibus）
      │  │        → Unix socket + JSON → qingjian-linux-server
      │  │        ← 回程：CommitText / UpdatePreedit* / UpdateLookupTable 信号
      │  │            → Shell：commit → Clutter IM 事件 → text-input-v3 → 应用
      │  │            → Shell：lookup table → IBus.Panel 服务（候选窗，Shell 自绘）
      │  └─(b) 未被吃掉的键：meta_wayland_compositor_update / handle_event
      │             → MetaWaylandKeyboard → wl_keyboard.key + modifiers → 应用
      ▼
  ⑤ 应用（Wayland 客户端）   text-input-v3 的 commit_string/preedit_string（字）
                             和/或 wl_keyboard.key（键，应用侧 XKB 自己翻译）
```

三个贯穿全章的编号/字段约定（**最容易对错号的地方**）：

| 项 | 值 / 规则 | 谁定义的 |
| --- | --- | --- |
| evdev keycode | `KEY_*`，如 `KEY_A=30`、`KEY_LEFTCTRL=29`、`KEY_N=49` | `include/uapi/linux/input-event-codes.h` |
| X / XKB keycode | **evdev keycode + 8**（`meta_xkb_evdev_to_keycode`；反之 `- 8`） | X11 历史（最小 keycode 8）+ xkbcommon evdev 规则 |
| 两个 Clutter 访问器 | `event.get_key_code()` = XKB keycode（+8）；`event.get_event_code()` = evdev | `meta_key_event_new_from_evdev` |
| IBus `ProcessKeyEvent(keyval, keycode, state)` | `keyval` = **经 XKB 翻译后的 keysym**（受修饰键影响，如 Shift+a→`A`）；`keycode` = **evdev**（GNOME Shell 传 `get_key_code() - 8`）；`state` = XKB 有效修饰掩码 + IBus 私有位 | IBus `ibuskeys.h` / `ibustypes.h` |
| XKB 修饰掩码 | bit0 Shift、bit1 Lock(Caps)、bit2 Control、bit3 Mod1(Alt)、bit4 Mod2(Num)、bit6 Mod4(Super)…；IBus 额外：bit24 HANDLED、bit25 FORWARD/IGNORED、**bit30 RELEASE**（抬起） | `third_party/ibus/src/ibustypes.h` |
| XKB keysym | 如 `a=0x61`、`Return=0xff0d`、`Shift_L=0xffe1`、Unicode 键 `0x01000000\|码点` | `xkbcommon-keysyms.h` |

> **两套 XKB 状态**（06 章提过，本章会反复撞见）：compositor 里有两份互相独立的状态——`MetaSeatImpl->xkb`（seat 级，**造 Clutter 事件时**用它算 keysym/mods）和 `MetaWaylandKeyboard->xkb_info.state`（**Wayland 客户端侧**，由 `meta_wayland_keyboard_update()` 按「实际下发/回注给客户端的事件」增量更新）。应用自己还有第三份（从 `wl_keyboard.keymap` 拿到 keymap 自己维护）。

---

## 2. 跳 1：内核——把设备编码变 keycode，仅此而已

细节见 02 章，这里只留**契约**：

- 驱动层：`atkbd`（AT/PS2 scancode 查表）/ `usbhid+hid`（HID Usage）→ `input_dev` → `input_event()`。内核知道「哪颗键按下/抬起」，不知道它是什么字符。
- 用户态契约 = `/dev/input/eventN` 里的 `struct input_event`（`include/uapi/linux/input.h`，x86_64 下 24 字节）：

  | 字段 | 类型 | 含义 |
  | --- | --- | --- |
  | `time` | `struct timeval` | 时间戳（16 字节） |
  | `type` | `__u16` | `EV_KEY=1`、`EV_SYN=0`、`EV_MSC=4`（`MSC_SCAN` 带原始 scancode）|
  | `code` | `__u16` | `KEY_A=30` 等 |
  | `value` | `__s32` | `1` 按下、`0` 抬起、`2` 自动重复 |

- 一个「逻辑键事件」= `EV_MSC/MSC_SCAN` + `EV_KEY` + `EV_SYN/SYN_REPORT`（包边界）。按下、重复、抬起是三个独立事件。
- 拦截手段：`EVIOCGRAB` 独占（xremap 抓物理键盘，再通过 `/dev/uinput` 造虚拟键盘把改过的键送回来，02 章）；打开设备的进程读到的就是这份 `input_event` 流。

---

## 3. 跳 2：libinput 与 ClutterKeyEvent

### 3.1 libinput 的「协议」是库 API

libinput 不是线上协议，是 compositor 进程内链接的库（udev 后端自动发现 `/dev/input/eventN`）。它把 evdev 事件包成 `libinput_event`，mutter 在 `src/backends/native/meta-seat-impl.c::process_device_event()` 的 `LIBINPUT_EVENT_KEYBOARD_KEY` 分支里这样取（mutter 48.7）：

```c
key = libinput_event_keyboard_get_key (key_event);            // evdev keycode（KEY_*）
key_state = libinput_event_keyboard_get_key_state (key_event)
              == LIBINPUT_KEY_STATE_PRESSED;
seat_key_count = libinput_event_keyboard_get_seat_key_count (key_event);
/* 多把键盘同时按下同一个键时，只有 seat 级状态变化才继续处理 */
if ((key_state == PRESSED && seat_key_count != 1) ||
    (key_state == RELEASED && seat_key_count != 0)) break;
meta_seat_impl_notify_key_in_impl (seat_impl, device, time_us, key, key_state, TRUE);
```

libinput 不做键盘布局翻译、不做自动重复（键盘重复由 compositor 自己定时发 `AUTOREPEAT_VALUE` 的伪事件，见 `meta-seat-impl.c` 的 `repeat_source`）。

### 3.2 mutter 造 ClutterKeyEvent（`meta_seat_impl_notify_key_in_impl`）

`src/backends/native/meta-seat-impl.c:476`（`MetaSeatImpl` 在独立输入线程里）：

1. 重复 press/release 去重（`update_button_count`，防虚拟设备重发）；
2. `keycode = meta_xkb_evdev_to_keycode(key)`（= evdev+8）；`keysym = xkb_state_key_get_one_sym(seat_impl->xkb, keycode)`；
3. `meta_key_event_new_from_evdev()`（`src/backends/native/meta-xkb-utils.c:42`）构造 `ClutterKeyEvent`；
4. 更新 **seat 级** XKB 状态：`xkb_state_update_key(seat_impl->xkb, keycode, XKB_KEY_DOWN/UP)`（注意：这一步发生在造事件之前/同时，所以事件携带的是**当前**修饰状态）；
5. `queue_event()` → `_clutter_event_push()` 排进主循环。

`ClutterKeyEvent` 的关键字段（也是下一跳 GNOME Shell 能拿到的全部信息）：

| 字段（C） | 访问器（GJS） | 内容 |
| --- | --- | --- |
| `keyval` / `sym` | `event.get_key_symbol()` | XKB keysym（经修饰键生效后；如 `e` / `E` / `Shift_L=0xffe1`） |
| `hardware_keycode` / `key` | `event.get_key_code()` | XKB keycode = evdev+8 |
| `key`（evdev） | `event.get_event_code()` | evdev keycode |
| `state` | `event.get_state()` | 有效修饰掩码（ClutterModifierType ≈ X11 mask），另带 raw `pressed/latched/locked` |
| `unicode_value` | `event.get_key_unicode()` | keysym 转 UTF-32（不可打印为 0） |
| `time_us` | `event.get_time()` | 微秒时间戳 |
| `flags` | — | `CLUTTER_EVENT_FLAG_REPEATED`（自动重复）、`INPUT_METHOD`（输入法回注）等 |

> **重要**：`ClutterKeyEvent` 是 compositor 内部事件，不是 Wayland 协议消息；Wayland 客户端永远看不到它（客户端看到的是后面 `wl_keyboard.key` 或 text-input 的结果）。

---

## 4. 跳 3：Mutter 主线程——一个事件过滤器把路分成两条

`MetaDisplay` 初始化时给 Clutter 挂了一个**全局事件过滤器**（`src/core/events.c`，`clutter_event_add_filter(event_callback)`）——所有事件（包括键盘）在送达 stage actor 之前先经过 `meta_display_handle_event(display, event, event_actor)`（`src/core/events.c:228`）。与输入法相关的顺序（48.7 的 `events.c:302-309` 附近）：

```c
/* ① 文本输入/输入法过滤：仅当焦点客户端启用了 text-input-v3 时生效 */
if (wayland_text_input && !drag &&
    meta_wayland_text_input_update (wayland_text_input, event))
    return CLUTTER_EVENT_STOP;               /* 被输入法接管：原事件就此结束 */

/* ② Wayland 客户端侧键盘状态（wl 侧 XKB）+ 全局快捷键等 */
if (wayland_compositor)
    meta_wayland_compositor_update (wayland_compositor, event);
...
if (!meta_compositor_get_current_window_drag (compositor) &&
    meta_keybindings_process_event (display, window, event))
    return CLUTTER_EVENT_STOP;               /* mutter/GNOME 全局快捷键吃掉 */

/* ③ 送给 Wayland 客户端：wl_keyboard.key + modifiers */
if (meta_wayland_compositor_handle_event (wayland_compositor, event))
    return CLUTTER_EVENT_STOP;
```

### 4.1 路径 (a)：text-input-v3 过滤（有输入法的客户端）

`meta_wayland_text_input_update()`（`src/wayland/meta-wayland-text-input.c:897`）：

```c
if (!text_input->surface || !clutter_input_focus_is_focused (text_input->input_focus))
    return FALSE;                           /* 没启用 text-input 的客户端：不走输入法 */
if (event_type == CLUTTER_KEY_PRESS || event_type == CLUTTER_KEY_RELEASE) {
    gboolean filtered = clutter_input_focus_filter_event (text_input->input_focus, event);
    if (!filtered)
        meta_wayland_text_input_focus_flush_done (text_input->input_focus);
    return filtered;
}
```

`clutter_input_focus_filter_event()` → `clutter_input_method_filter_key_event()`（`clutter/clutter/clutter-input-method.c:451`）：**带 `CLUTTER_EVENT_FLAG_INPUT_METHOD` 标志的事件直接放行（`return FALSE`，防重入过滤）**；否则调用 GJS 侧 `Clutter.InputMethod` 的 `filter_key_event` vfunc（GNOME Shell 的 `InputMethod.vfunc_filter_key_event`）。

GNOME Shell 的实现是**异步**的（`js/misc/inputMethod.js`，GJS + libibus 绑定）：

```js
vfunc_filter_key_event(event) {
    if (!this._context) return false;
    if (!this._currentSource) return false;
    let state = event.get_state();
    if (state & IBus.ModifierType.IGNORED_MASK) return false;

    if (event.type() === Clutter.EventType.KEY_RELEASE)
        state |= IBus.ModifierType.RELEASE_MASK;

    this._context.process_key_event_async(
        event.get_key_symbol(),
        event.get_key_code() - 8, // XKB keycode → evdev
        state, -1, this._cancellable,
        (context, res) => {
            let retval = context.process_key_event_async_finish(res);
            this.notify_key_event(event, retval);
        });
    return true;      // 先截住原事件，稍后按异步结果决定吃/放
}
```

随后发生什么取决于 `retval`：

- **`retval === true`（输入法吃掉）**：`clutter_input_method_notify_key_event(im, event, TRUE)` 什么都不做（`clutter-input-method.c:321` 只有 `if (!filtered) {...}`）——原事件就此消失，客户端收不到；**Wayland 客户端侧修饰键状态也不会更新**（`meta_wayland_compositor_update` 没跑）。这是「输入法吃掉修饰键事件会让 Wayland 客户端修饰键状态失步」的机制根源（04/06 章提到的「谁截住了键」在协议层的精确位置）。
- **`retval === false`（放行）**：`clutter_input_method_notify_key_event(im, event, FALSE)` 复制一份事件、打上 `CLUTTER_EVENT_FLAG_INPUT_METHOD`，`clutter_event_put()` **重新排队**回主循环。这份副本再次走到 `meta_display_handle_event`：
  - `meta_wayland_text_input_update` → `filter_key_event` 见到 `INPUT_METHOD` 标志 → 返回 FALSE（不被二次过滤）；
  - 接着 `meta_wayland_compositor_update()` 更新 **Wayland 客户端侧** XKB 状态（`meta_wayland_keyboard_update`：`update_pressed_keys` 去重 + `xkb_state_update_key(xkb_info.state, …)`）；
  - 然后 `meta_wayland_compositor_handle_event()` → `meta_wayland_keyboard_handle_event()`（`meta-wayland-keyboard.c:674`）：
    - `notify_key()` → `wl_keyboard_send_key(resource, serial, time, key=evdev, state)`（`wl_keyboard.key`）；
    - 若修饰状态变了 → `wl_keyboard_send_modifiers(depressed, latched, locked, group)`。

> **顺序约束**：`clutter_input_method_notify_key_event` 注释写明「依赖 IM 按收到事件的顺序通知回来」——异步输入法如果先回 release 再回 press，压回队列的顺序就会反转（就是本仓库 12 月排查的「空格连发/乱序」那类问题）。GNOME Shell 后来用事件队列按序放行来兜底。

### 4.2 路径 (b)：没有 text-input 的客户端 / 非键盘事件

- 客户端没绑定 text-input-v3 或没 `enable`：`text_input->surface` 为空 → `meta_wayland_text_input_update` 直接 FALSE，**输入法完全不参与**，键直接经 ②③ 走 `wl_keyboard`。
- 非键盘事件（鼠标、以及后面的 IM commit/preedit 事件 `CLUTTER_IM_*`）：`meta_wayland_text_input_update` 不看它们；到 `meta_wayland_seat_handle_event_internal`（`meta-wayland-seat.c:492`）的 switch 里，`CLUTTER_IM_COMMIT/DELETE/PREEDIT` 转给 `meta_wayland_text_input_handle_event`（见 §9）。

---

## 5. 跳 4：GNOME Shell 的输入法桥（GJS ↔ IBus）

### 5.1 两个独立的 `IBus.Bus`

GNOME Shell 里有两条到 IBus 总线的连接，职责不同（`js/misc/inputMethod.js` 与 `js/misc/ibusManager.js`）：

| 角色 | 代码 | IBus.Bus 用途 |
| --- | --- | --- |
| 输入法（Clutter.InputMethod 实现） | `inputMethod.js` `InputMethod._init()` | `IBus.Bus.new_async()` → `create_input_context_async('gnome-shell')`：**一个名为 gnome-shell 的输入上下文**，所有 Wayland text-input 客户端的按键都通过它询问输入法 |
| IBus Manager + 面板 | `ibusManager.js` `IBusManager` | 管理引擎列表 / 切换全局引擎（`ListEngines`、`SetGlobalEngine`），并**占用 `org.freedesktop.IBus.Panel` 服务名**、注册 `IBus.PanelService`（对象路径 `/org/freedesktop/IBus/Panel`）——GNOME 里候选窗和 preedit 面板数据的接收方（因为 ibus-daemon 以 `--panel disable` 启动，`ibusManager.js:112`），由 `js/ui/ibusCandidatePopup.js` 画候选窗 |

### 5.2 `InputMethod` 的 vfunc ↔ `IBus.InputContext` 方法

| Clutter.InputMethod vfunc（Mutter 调 Shell） | Shell 里对 IC 的调用（D-Bus 方法） | 触发时机 |
| --- | --- | --- |
| `vfunc_focus_in(focus)` | `this._context.focus_in()` + `update()`（内部 `set_capabilities` / `set_content_type` / `set_cursor_location`） | 带 text-input 的客户端获得键盘焦点 |
| `vfunc_focus_out()` | `this._fullReset()`（`set_content_type(0,0)`、`set_cursor_location(0,0,0,0)`、`reset()`）+ `this._context.focus_out()` | 失焦 |
| `vfunc_reset()` | `this._context.reset()` | 文本输入被重置 |
| `vfunc_set_cursor_location(rect)` | `this._context.set_cursor_location(x, y, w, h)` | 应用更新光标矩形（text-input `set_cursor_rectangle`）|
| `vfunc_update_content_purpose/hints` | `this._context.set_content_type(purpose, hints)` | 应用声明终端/密码框等（→ **写 IC 的 `ContentType` 属性**，见 §6.4 注）|
| `vfunc_set_surrounding(text, cursor, anchor)` | `this._context.set_surrounding_text(IBus.Text, cursor, anchor)` | 应用上报前后文（text-input `set_surrounding_text`）|
| `vfunc_filter_key_event(event)` | `this._context.process_key_event_async(keyval, keycode-8, state)` | 每次按键（见 §4.1）|

### 5.3 IC 的信号 → Shell 回调（字怎么出来）

| IC 信号（`org.freedesktop.IBus.InputContext`，来自 ibus-daemon） | `inputMethod.js` 处理 | 去向（Clutter → 应用） |
| --- | --- | --- |
| `CommitText(IBusText)` | `_onCommitText` → `this.commit(text.get_text())` | Clutter `CLUTTER_IM_COMMIT` 事件 → text-input `commit_string`（§9） |
| `UpdatePreeditTextWithMode(IBusText, u cursor, b visible, u mode)` | `_onUpdatePreeditText` → `this.set_preedit_text(preedit, pos, anchor, mode)` | Clutter `CLUTTER_IM_PREEDIT` → text-input `preedit_string` |
| `ShowPreeditText()` / `HidePreeditText()` | `_onShowPreeditText` / `_onHidePreeditText` | 同上（visible 切换） |
| `ForwardKeyEvent(u keyval, u keycode, u state)` | `_onForwardKeyEvent` → `this.forward_key(keyval, keycode + 8, state, time, press)` | 合成一个 `INPUT_METHOD` 标志的键事件排回队列（引擎要求「把某键还给应用」） |
| `DeleteSurroundingText(i offset, u nchars)` | `_onDeleteSurroundingText` → `this.delete_surrounding(offset, nchars)` | text-input `delete_surrounding_text` |
| `RequireSurroundingText()` | `this.request_surrounding()` | 向 text-input 客户端要 surrounding |

> Shell 的 IC 在 `_onConnected()` 里设了 `this._context.set_client_commit_preedit(true)`，所以 daemon 发的是带 `mode` 的 `UpdatePreeditTextWithMode` 变体；Shell 再把 preedit 经 text-input 交给**客户端自己画**（`client_commit_preedit`）。候选窗不走 text-input，而是 §6.5 的 Panel 服务。

---

## 6. 跳 5：D-Bus / IBus 总线与 ibus-daemon 路由

### 6.1 IBus 总线：ibus-daemon 自己就是端点

IBus **不走桌面 session bus**。`ibus-daemon` 用 `GDBusServer` 在一个 unix socket 上监听（`bus/server.c`），并在进程内实现了名字注册/匹配规则路由（`bus/dbusimpl.c`）和 `org.freedesktop.IBus` 服务本身（`bus/ibusimpl.c`）。

- 地址发现：环境变量 `IBUS_ADDRESS`，或文件 `$XDG_CONFIG_HOME/ibus/bus/<machine-id>-<host>-<display>`（内容 `IBUS_ADDRESS=unix:path=...` + `IBUS_DAEMON_PID=...`；Wayland 会话 host 固定 `unix`、display 取 `WAYLAND_DISPLAY`，见 `src/ibusshare.c`）。
- GNOME 由 systemd 用户服务 `org.freedesktop.IBus.session.GNOME.service` 拉起 `ibus-daemon --panel disable ...`（`ibusManager.js:27,112`）。
- 引擎进程是独立进程：daemon 读 `/usr/share/ibus/component/*.xml`（青简的 `/usr/share/ibus/component/qingjian.xml`：`<exec>/usr/bin/qingjian-linux-ibus --ibus</exec>`、引擎名 `qingjian`、layout `us`），把 `IBUS_ADDRESS` 等环境给它，拉起来后引擎在总线上占住组件名（青简：`org.freedesktop.IBus.Qingjian`；`bus/component.c`、青简 `ibus/service.rs`）。

### 6.2 D-Bus 消息速览

IBus 用到的 D-Bus 机制（所有方法/信号都是标准 D-Bus 消息）：

| 概念 | 示例 | 说明 |
| --- | --- | --- |
| 方法调用 | `destination=:1.0 path=/org/freedesktop/IBus/InputContext_2 interface=org.freedesktop.IBus.InputContext member=ProcessKeyEvent` + 体 `(uuu)` | 带头部的 `method call`，`serial` 用于配对回复 |
| 方法返回 | `reply_serial=35` + 体 `(b)` | `method return`（或 `error`） |
| 信号 | `sender=:1.4 path=/org/freedesktop/IBus/Engine/Qingjian/1 interface=org.freedesktop.IBus.Engine member=CommitText` + 体 `(v)` | 广播（`destination` 为空），需要 match rule 订阅 |
| 类型签名 | `u`=uint32、`b`=bool、`s`=string、`i`=int32、`v`=variant、`a{sv}`=字典、`(uu)`=结构体、`o`=object path | 签名错了不会报错，只是静默收不到（青简 `ibus/variant.rs` 的注释就记了这条坑）|
| 属性 | `org.freedesktop.DBus.Properties.Set("org.freedesktop.IBus.Engine", "ContentType", (uu))` | 写属性也是方法调用，走 `Properties` 接口 |

### 6.3 总线上的对象与接口（谁提供什么）

| 总线名 / 对象路径 | 接口 | 提供方 | 职责 / 关键接口 |
| --- | --- | --- | --- |
| `org.freedesktop.IBus` `/org/freedesktop/IBus` | `org.freedesktop.IBus` | ibus-daemon | `CreateInputContext(s client_name) → o`、`SetGlobalEngine(s)`、`GetGlobalEngine() → v`、`ListEngines/ListActiveEngines`、信号 `GlobalEngineChanged(s)` |
| 任意 `/org/freedesktop/IBus/InputContext_<N>` | `org.freedesktop.IBus.InputContext` | ibus-daemon（每个客户端 IC 一个对象） | 方法 `ProcessKeyEvent(u keyval, u keycode, u state) → b`、`FocusIn()`、`FocusOut()`、`Reset()`、`SetCapabilities(u)`、`SetCursorLocation(iiii)`、`SetSurroundingText(v,u,u)`、`SetEngine(s)`；属性写 `ContentType (uu)`、`ClientCommitPreedit (b)`；信号见下表 |
| `org.freedesktop.IBus.Qingjian` `/org/freedesktop/IBus/Factory` | `org.freedesktop.IBus.Factory` | 引擎进程（zbus） | `CreateEngine(s name) → o`（daemon 为输入上下文要引擎对象时调） |
| 同上 `/org/freedesktop/IBus/Engine/Qingjian/<n>` | `org.freedesktop.IBus.Engine` | 引擎进程（zbus，每上下文一个对象） | 方法 `ProcessKeyEvent(u,u,u) → b`、`FocusIn/FocusInId`、`FocusOut/FocusOutId`、`Reset`、`Enable/Disable`、`SetCapabilities(u)`、`SetCursorLocation(iiii)`、`SetContentType(u,u)`*、`CandidateClicked(u,u,u)`、`PropertyActivate(s,u)`；信号 `CommitText(v)`、`UpdatePreeditText(v,u,b,u)`、`Show/HidePreeditText`、`UpdateLookupTable(v,b)`、`Show/HideLookupTable`、`UpdateAuxiliaryText(v,b)`、`Show/HideAuxiliaryText`、`ForwardKeyEvent(u,u,u)` |
| `org.freedesktop.IBus.Panel` `/org/freedesktop/IBus/Panel` | `org.freedesktop.IBus.Panel` | GNOME Shell（IBusManager） | 方法（daemon→Panel）：`UpdatePreeditText`、`Show/HidePreeditText`、`UpdateAuxiliaryText`、`UpdateLookupTable(v,b)`、`Show/HideLookupTable`、`FocusIn(o) `、`FocusOut(o)`、`SetCursorLocation(iiii)`…；信号（Panel→daemon）：`PageUp`、`PageDown`、`CursorUp/Down`、`CandidateClicked(u,u,u)`、`PropertyActivate(s,i)` |

\* 注：`ContentType` 在 IBus 的 Engine 接口 XML 里是**只写属性**（`<property name='ContentType' type='(uu)' access='write'/>`）；ibus-daemon 用 `org.freedesktop.DBus.Properties.Set` 去写它（`bus/engineproxy.c:1343`）。青简 0.4.1 的 zbus 接口把 `set_content_type(purpose, hints)` 生成成了一个**普通方法** `SetContentType`（`gdbus introspect` 可见，无属性）——隔离环境实测对它 `Properties.Set ContentType` 会得到 `UnknownProperty 'ContentType'`，直接调 `SetContentType(8,0)` 才会进代码（并且立刻把会话判成密码框、拒收按键）。这是 IBus 协议搬到 zbus 时的一个签名细节坑。

IC 侧信号（`org.freedesktop.IBus.InputContext`，ibus-daemon 发给客户端）：

```
CommitText(v text)
UpdatePreeditText(v text, u cursor_pos, b visible)
UpdatePreeditTextWithMode(v text, u cursor_pos, b visible, u mode)
ShowPreeditText() / HidePreeditText()
UpdateLookupTable(v table, b visible) / ShowLookupTable() / HideLookupTable()
UpdateAuxiliaryText(v text, b visible) / ShowAuxiliaryText() / HideAuxiliaryText()
ForwardKeyEvent(u keyval, u keycode, u state)
DeleteSurroundingText(i offset, u nchars) / RequireSurroundingText()
RegisterProperties(v) / UpdateProperty(v)
```

`v` 里装的是 IBus 自己的可序列化对象（`IBusText`、`IBusLookupTable`…，签名见 §7.4）。

### 6.4 一次 `ProcessKeyEvent` 在 ibus-daemon 里怎么走

`bus/inputcontext.c:1077` `_ic_process_key_event`（daemon 收到 IC 方法调用）：

```
IC.ProcessKeyEvent(keyval, keycode, state)
   │
   ├─ 1)`bus_ibus_impl_process_key_event()`：先查 daemon 的全局快捷键（触发键等；命中直接回 TRUE）
   ├─ 2) 若该 IC 没焦点：做 focus 兜底（必要时给这个 IC focus_in）
   ├─ 3) 若 `context->has_focus && context->engine && !fake`：
   │        bus_engine_proxy_process_key_event(engine, keyval, keycode, modifiers, cb)
   │          └─ D-Bus 方法调用：Engine.ProcessKeyEvent(keyval, keycode, modifiers) → b
   │        （异步回调里把引擎的 bool 作为 IC 方法调用的返回值）
   └─ 4) 否则直接回 FALSE（没焦点/没引擎/假 IC：键不开输入法，应用自己收）
```

**引擎信号 → IC 信号 / Panel 方法** 的中转（`bus/inputcontext.c:3008` 的 `engine_signals[]` 表 + 各回调）：

| Engine 信号 | 转发给 IC（`org.freedesktop.IBus.InputContext`） | 转发给 Panel（GNOME Shell） |
| --- | --- | --- |
| `CommitText(v)` | `CommitText(v)` | — |
| `UpdatePreeditText(v,u,b,u)` | `UpdatePreeditTextWithMode(v,u,b,u)`（`client_commit_preedit` 时；否则 `UpdatePreeditText`） | `UpdatePreeditText(v,u,b)` |
| `ShowPreeditText` / `HidePreeditText` | 同名信号 | `Show/HidePreeditText` |
| `UpdateLookupTable(v,b)` | （主送 Panel；实测 IC 未收） | `UpdateLookupTable(v,b)` |
| `Show/HideLookupTable` | 同 | 同 |
| `UpdateAuxiliaryText(v,b)`、`Show/Hide…` | （主送 Panel） | 同名方法 |
| `ForwardKeyEvent(u,u,u)` | `ForwardKeyEvent(u,u,u)` | — |
| `DeleteSurroundingText(ii)`、`RequireSurroundingText` | 同名信号 | — |

引擎对象生命周期：daemon 在输入上下文拿到焦点/请求引擎时（`bus_input_context_request_engine` → `factory_proxy.CreateEngine("qingjian")` → 引擎返回对象路径）按需创建；`FocusIn/FocusOut` 等也转给该引擎对象。青简的 `Factory.CreateEngine` 每次在 `ObjectServer` 里 `server.at("/org/freedesktop/IBus/Engine/Qingjian/<n>", IBusEngine::new(...))` 挂一个新对象（`ibus/factory.rs`）。

### 6.5 实测 trace：敲 `n` `i` `Space` 上屏「你」

隔离环境（headless GNOME Shell + 私有 ibus-daemon + 青简官方 0.4.1；`dbus-monitor --address "$IBUS_ADDRESS"`，节选成员名与参数，`IC`=/org/freedesktop/IBus/InputContext_N，`ENG`=/org/freedesktop/IBus/Engine/Qingjian/1，`PANEL`=/org/freedesktop/IBus/Panel）：

```text
# 按 n（keyval=110 'n', keycode=49 evdev, state=0），按下 / 抬起各一次
CALL IC    ProcessKeyEvent(110, 49, 0)
CALL ENG   ProcessKeyEvent(110, 49, 0)          # daemon→青简前端(zbus)
SIG  ENG   HidePreeditText
SIG  ENG   UpdatePreeditText("n", cursor=1, visible=true, mode=0)  + ShowPreeditText
SIG  ENG   UpdateLookupTable(table, true) + ShowLookupTable
SIG  ENG   UpdateAuxiliaryText("", …) + ShowAuxiliaryText
SIG  IC    UpdatePreeditTextWithMode("n", 1, true, 0)               # daemon→Shell
CALL PANEL UpdateLookupTable(table, true)                           # daemon→Shell 面板
CALL PANEL UpdateAuxiliaryText(…)
RET  IC    boolean true                          # 吃掉了，应用收不到原始键
CALL IC    ProcessKeyEvent(110, 49, 1073741824)  # 0x40000000 = RELEASE
CALL ENG   ProcessKeyEvent(110, 49, …) → RET true（preedit 维持 "n"）
# 按 i（105, 23）：preedit "ni"，候选表更新，同上
# 按 Space（32, 57）：
CALL IC    ProcessKeyEvent(32, 57, 0)
CALL ENG   ProcessKeyEvent(32, 57, 0)
SIG  ENG   CommitText(IBusText "你")
SIG  ENG   HidePreeditText / UpdatePreeditText("", …, false) / HideLookupTable / HideAuxiliaryText
SIG  IC    CommitText(IBusText "你")             # → Shell 提交「你」
SIG  IC    HidePreeditText
SIG  IC    UpdatePreeditTextWithMode(…, false)
CALL PANEL UpdateLookupTable(table, false) / UpdateAuxiliaryText(…, false, …)
CALL IC    SetCursorLocation(x,y,w,h) → CALL ENG SetCursorLocation + CALL PANEL SetCursorLocation
RET  IC    boolean true
CALL IC    ProcessKeyEvent(32, 57, 1073741824)   # Space 抬起（再次空帧）
```

对照：`Ctrl+E` / 字母键被吃掉或放行的判据，就是 `IC.ProcessKeyEvent → RET boolean`：`true` 不进 `wl_keyboard`，`false` 才会走 §4.1 的放行路径。在一个「单击 Shift 切中英」的实验里，`Shift_L` 按下回 `false`（放行）、抬起回 `true`（被青简吃掉，触发切换）——正是 04 章「截住点」在真实协议里的样子。

---

## 7. 跳 6：青简 IBus 前端（Rust + zbus）

### 7.1 进程与启动

```rust
// apps/linux/ibus/src/main.rs
let runtime = tokio::runtime::Builder::new_multi_thread().enable_all().build()?;
runtime.block_on(async {
    let client = Shared::default();                 // 与 Server 的连接（懒连）
    let _conn = ibus::service::serve(client).await?; // 连 IBus 总线直到进程退出
    tokio::signal::ctrl_c().await?;
});
```

`ibus::service::serve()`（`ibus/service.rs`）：找总线地址（`IBUS_ADDRESS` → 地址文件 → 扫目录挑活着的）→ `zbus::Connection::Builder::address(addr)` → 在 `/org/freedesktop/IBus/Factory` 挂 `IBusFactory`、占总线名 `org.freedesktop.IBus.Qingjian` → `build().await`。

组件 XML（`ibus/component.rs`）装包时落 `/usr/share/ibus/component/qingjian.xml`：

```xml
<component>
  <name>org.freedesktop.IBus.Qingjian</name>
  <exec>/usr/bin/qingjian-linux-ibus --ibus</exec>
  <engines><engine>
    <name>qingjian</name><layout>us</layout><longname>青简</longname>…
  </engine></engines>
</component>
```

### 7.2 zbus 层：`#[zbus::interface]` 做了什么

青简前端不手写 D-Bus 线格式，用 **zbus 6.3**（`Cargo.toml`）。`#[zbus::interface(name = "...")]` 在编译期生成：

- 该接口的**自省 XML**（`org.freedesktop.DBus.Introspectable.Introspect` 可见）与按 `interface + member` 的路由；
- D-Bus 类型 ↔ Rust 类型映射：`u u32`、`b bool`、`s String`、`o OwnedObjectPath`、`v zbus::Variant`；`(sa{sv}sv)` 这类结构体用 `zbus::Structure` 手工拼（`ibus/variant.rs`）；
- 返回值错误用 `zbus::fdo::Result<T>`（`org.freedesktop.DBus.Error.*`）。

```rust
//  factories.rs
#[zbus::interface(name = "org.freedesktop.IBus.Factory")]
impl IBusFactory {
    async fn create_engine(&self, name: String,
                           #[zbus(object_server)] server: &ObjectServer)
                           -> zbus::fdo::Result<OwnedObjectPath> {
        let path = format!("/org/freedesktop/IBus/Engine/Qingjian/{}", n);
        server.at(&path, IBusEngine::new(self.client.clone(), path.clone())).await?;
        Ok(path)
    }
}

// engine.rs
#[zbus::interface(name = "org.freedesktop.IBus.Engine")]
impl IBusEngine {
    async fn process_key_event(&mut self, keyval: u32, _keycode: u32, state: u32,
                               #[zbus(signal_emitter)] emitter: SignalEmitter<'_>) -> bool { … }
    async fn focus_in(&mut self, #[zbus(signal_emitter)] emitter: SignalEmitter<'_>) { … }
    …
    #[zbus(signal)] async fn commit_text(emitter: &SignalEmitter<'_>, text: Variant<'_>) -> zbus::Result<()>;
    #[zbus(signal)]
    async fn update_preedit_text(emitter: &SignalEmitter<'_>, text: Variant<'_>,
                                 cursor_pos: u32, visible: bool, mode: u32) -> zbus::Result<()>;
    #[zbus(signal)] async fn update_lookup_table(emitter: &SignalEmitter<'_>, table: Variant<'_>, visible: bool) -> zbus::Result<()>;
    …
}
```

`gdbus introspect` 实测（隔离环境里青简 0.4.1 的引擎对象）看到的正是：

```
interface org.freedesktop.IBus.Engine {
  methods: ProcessKeyEvent(u,u,u)->b, FocusIn, FocusOut, Reset, SetContentType(u,u),
           Enable, Disable, SetCapabilities(u), SetCursorLocation(iiii), PageUp, PageDown,
           CursorUp, CursorDown, CandidateClicked(u,u,u), PropertyActivate(s,u), Destroy
  signals: CommitText(v), UpdatePreeditText(v,u,b,u), ShowPreeditText, HidePreeditText,
           UpdateLookupTable(v,b), ShowLookupTable, HideLookupTable, UpdateAuxiliaryText(v,b),
           ShowAuxiliaryText, HideAuxiliaryText
}
```

**`spawn` 语义（zbus 的默认值是个坑）**：zbus 的接口方法默认 `spawn = true`——**每个收到的 D-Bus 方法调用都 spawn 一个独立 task** 在 tokio 上执行；方法带 `&mut self` 时 zbus 用接口级 `RwLock` 串行化方法体，但多个 task **抢锁顺序不等于消息到达顺序**，于是同一批到达的 press/release 可能以相反顺序被处理和回复。实测并发发两对 `ProcessKeyEvent`，100 轮里 6 轮成对反转；接口加 `spawn = false` 后 0/100（见仓库 `homelab/troubleshooting/xremap-ibus-key-order/` 的排查；这是 IBus + 异步 zbus 组合的通用注意点）。对输入法这种「事件必须按序」的服务，要么 `spawn = false` 严格串行，要么像 Fcitx5 插件那样自己做 FIFO 队列。

### 7.3 按键翻译（IBus 字段 → 协议内 `KeyEvent`）

`engine.rs::process_key_event`：

1. `let release = key::is_release(state)`（`state & (1<<30)`）；
2. `let event = key::to_key_event(keyval, state)`（`apps/linux/ibus/src/key/`）：
   - `KeyModifiers`：从 X11 掩码取位——Shift bit0、Lock bit1、Control bit2、Mod1(Alt) bit3、Mod4(Super) bit6；
   - `virtual_key`：功能键映射成 Windows 风格键码（`BACKSPACE 0x08`、`RETURN 0x0d`、`LEFT 0x25`…、小键盘 `0x60+`）；Shift+数字行（keysym 是 `@!…`）折回数字键码但 `character` 保留符号；字母/符号 keysym 原样；
   - `character = keysym::to_char(keyval)`：Latin-1 段原样、`0x0100_0000|码点` 转字符、KP 数字转 `'0'..'9'`；功能键/修饰键 `None`；`ISO_Left_Tab` 补 Shift 位；
   - `repeat = false`（IBus 不区分重复）。
3. 通过 `Shared::with_session(&self.context, |conn, session| …)` 把事件送给 Server：`LinuxEvent::Key { event, release, … }`；若 `!release && event.modifiers.has_command_key() && outcome==Passthrough && preedit 非空`，先 `deactivate` 把拼音原样上屏再放行（GNOME Wayland 上应用先挪焦点、Shell 后通知输入法的时序坑，见 `engine.rs` 注释）；
4. 用 `reply` 驱动界面（`present_frame`）：
   - `reply.commit` 非空 → 发 `CommitText(IBusText)` 信号；
   - `frame.preedit` 非空 → `UpdatePreeditText(...)` + `ShowPreeditText`，空则 `HidePreeditText` + `UpdatePreeditText("", …, false, CLEAR)`；
   - `frame.candidates` 非空 → `UpdateLookupTable(table, true)` + `ShowLookupTable`，否则 hide；
   - 组句期间 `Poller` 按 80 ms 定时 `Poll` Server 拿重排后的帧。

### 7.4 IBus 的 GVariant 对象签名（zbus 侧手工拼）

| 对象 | 签名 `(…)` | 字段 |
| --- | --- | --- |
| `IBusText` | `(sa{sv}sv)` | 类型名 `"IBusText"`、附件字典、文本、属性变体 |
| `IBusAttrList` | `(sa{sv}av)` | 类型名、附件、`IBusAttribute` 数组 |
| `IBusAttribute` | `(sa{sv}uuuu)` | 类型名、附件、kind、value、start、end（**按字符下标，不是字节**）|
| `IBusLookupTable` | `(sa{sv}uubbiavav)` | 每页大小、光标位置、光标可见、循环、方向、候选、标签…（`ibus/variant.rs` 顶部表）|

例：`UpdatePreeditText` 的 `mode` 参数不能省——ibus-daemon 按 `(vubu)` 解，少一个字段会静默丢弃（青简源码注释里的真实坑）。

---

## 8. 跳 7：青简 Server 的进程间协议（Unix socket + JSON）

### 8.1 连接与帧

- 地址：`$QINGJIAN_SOCKET` 覆盖，否则 `$XDG_RUNTIME_DIR/qingjian.sock`（`crates/qingjian-platform/src/protocol/linux/socket.rs`）；Server 端要求 socket 所在目录属主是自己且 others 不可写（0700）。
- 前端连上后用 `SO_PEERCRED` 校验对端 uid == 自己 uid（`client/connection.rs::same_user`）。
- 帧格式（`crates/qingjian-platform/src/protocol/codec.rs`）：**4 字节小端长度前缀 + UTF-8 JSON**；单帧上限 16 MiB；读/写超时 200 ms（输入法宁可这次放行/重连也不能卡住用户按键）。
- **一问一答严格配对**：`LinuxEvent` 与 `OpenSession`/`Poll` 有回包，`CloseSession` 与展示回执没有；一次请求失败前端就丢弃整条连接（会话表清空，下次按键重连）。

### 8.2 会话建立与消息样例

前端每个 IBus 输入上下文（engine 对象路径）映射一条连接上的一个 `SessionId`；`Shared` 管理连接/会话/能力缓存（能力跨重连保留并在重开会话时先补报——Server 收到能力前拒收按键）。

| 方向 | 消息（serde 默认外部标签 JSON，示意） |
| --- | --- |
| → / ← | `{"OpenSession":{"session":1,"app":null,"protocol":11}}` → `{"SessionOpened":{"session":1,"input":{…}}}`（协议 ≥ 6 才回） |
| → | `{"LinuxHello":{"session":1,"context":"/org/freedesktop/IBus/Engine/Qingjian/1","generation":1,"version":3}}` → ← `{"LinuxHello":…}` |
| → | `{"LinuxEvent":{"session":1,"event":{"Capabilities":{"sensitive":false,"password":false,"disabled":false}}}}` |
| → | `{"LinuxEvent":{"session":1,"event":{"Focus":{"focused":true}}}}` |
| → | `{"LinuxEvent":{"session":1,"event":{"Key":{"event":{"virtual_key":110,"character":"n","modifiers":{"ctrl":false,"shift":false,"alt":false,"win":false,"caps":false,…},"repeat":false},"release":false,"surrounding":null,"selection_supported":false}}}}` |
| ← | `{"KeyResult":{"session":1,"outcome":"Consumed","commit":null,"frame":{"preedit":…,"candidates":…,"auxiliary":…},"english":null,"caret":null,"identity":{"generation":1,"context":"…","revision":N}}}` |
| → / ← | 组句期间 `{"Poll":{"session":1}}` → `{"Update":{"frame":…}}`（前端 80 ms 轮询） |
| → | 候选窗点击：`{"LinuxEvent":{"session":1,"event":{"Candidate":{"identity":{…revision…},"index":0}}}}`（`DisplayIdentity` 防过期点击） |

> 协议版本两个：`PROTOCOL_VERSION = 11`（Windows/共用 `ClientMessage/ServerMessage`）与 `LINUX_UI_PROTOCOL = 3`（Linux 面板扩展 `LinuxEvent`/`LinuxHello`）。Server 端的分派在 `apps/linux/server/src/dispatch/linux.rs`：焦点/能力/按键/候选/翻页/停用等事件；按键处置 `KeyOutcome::Consumed | Passthrough`，顺带 `commit` 文本、`frame`（preedit/候选/辅助行）、`english`（中英模式）等。

---

## 9. 跳 8：回程——字怎么落到应用（Wayland text-input-v3）

### 9.1 commit / preedit：Shell 的 Clutter IM 事件 → text-input-v3

`inputMethod.js` 收到 IC 信号后调用 Clutter 的方法（C 侧 `clutter_input_method_*`，`clutter/clutter/clutter-input-method.c`）：

- `this.commit(text)` → `clutter_input_method_commit()`（:266）→ 产生 `CLUTTER_IM_COMMIT` 事件（`CLUTTER_EVENT_FLAG_INPUT_METHOD`）`clutter_event_put` 回队列；
- `this.set_preedit_text(preedit, cursor, anchor, mode)` → `CLUTTER_IM_PREEDIT`；
- `this.delete_surrounding(offset, nchars)` → `CLUTTER_IM_DELETE`；
- `this.forward_key(keyval, keycode+8, state, time, press)` → 合成带 `INPUT_METHOD` 标志的 `ClutterKeyEvent` 排回队列（走 §4 的放行路径）。

这些事件在 `meta_display_handle_event` 里不被 text-input 的按键过滤处理，而是走到 `meta_wayland_seat_handle_event_internal()`（`meta-wayland-seat.c:492`）的 switch：`CLUTTER_IM_COMMIT/DELETE/PREEDIT` → `meta_wayland_text_input_handle_event()` → `clutter_input_focus_process_event()` → 虚函数表（`src/wayland/meta-wayland-text-input.c:324` 附近注册）：

| Clutter IM 事件 | `MetaWaylandTextInputFocus` 回调 | 发给客户端的 v3 事件 |
| --- | --- | --- |
| `CLUTTER_IM_COMMIT` `text` | `…_commit_text` | `zwp_text_input_v3_send_preedit_string(NULL,0,0)` + **`commit_string(text)`** |
| `CLUTTER_IM_PREEDIT` `text,cursor,anchor` | `…_set_preedit_text` | `preedit_string(text, cursor_begin, cursor_end)`（UTF-8 字节偏移） |
| `CLUTTER_IM_DELETE` `offset,len` | `…_delete_surrounding` | `delete_surrounding_text(before_length, after_length)`（字节） |
| — | 每次变更后 `defer_done` | `done(serial)`（空闲时 `flush_done` 发出；每次 `filter_key_event` 放行时也 flush） |

`zwp_text_input_v3` 的客户端侧协议（`/usr/share/wayland-protocols/unstable/text-input/text-input-unstable-v3.xml`）：

| 角色 | 消息 |
| --- | --- |
| 应用 → compositor（requests） | `enable`、`disable`、`set_surrounding_text(text, cursor, anchor)`、`set_text_change_cause`、`set_content_type(hint, purpose)`、`set_cursor_rectangle(x,y,w,h)`、**`commit`**、（`destroy`） |
| compositor → 应用（events） | `enter(surface)`、`leave(surface)`、`preedit_string(text, cursor_begin, cursor_end)`、`commit_string(text)`、`delete_surrounding_text(before_length, after_length)`、**`done(serial)`** |

要点：v3 是**双缓冲**的——应用发 `enable/disable/set_*` 只是改 pending state，`commit` 才生效；服务端处理完一批变更后发 `done(serial)`，应用在收到 `done` 前不应再发新的 `commit`。compositor 侧整个状态机在 `MetaWaylandTextInput`（`meta-wayland-text-input.c`：`enter/leave/enable/disable/set_cursor_rectangle/commit` 的请求处理函数 + `pending_state`）。

客户端实现例子：
- **kitty**（`glfw/wl_text_input.c`，见本机 kitty 源码）：`enter` → `zwp_text_input_v3_enable` + `set_content_type(TERMINAL)` + `commit`；`commit_string` → 合成一个 `GLFW_IME_COMMIT_TEXT` 文本事件交给终端引擎插入；`preedit_string` → 预编辑显示；`done` 校验 `serial == commit_serial`（不匹配的旧 done 只做本地清理不回传 cursor）。
- **GTK4**：`GtkText` 的 Wayland IM context 把 `preedit_string/commit_string` 变成 `Preedit`/`Commit` 送到 `GtkText` 的编辑缓冲区。

### 9.2 未被吃掉的键：第二遍走 `wl_keyboard`

见 §4.1 的 (b) 分支：`notify_key_event(event, false)` 的 `INPUT_METHOD` 副本 → `meta_wayland_compositor_update()` 更新 `xkb_info.state`（按 `update_pressed_keys` 去重 + `xkb_state_update_key`）→ `meta_wayland_keyboard_handle_event()` → `notify_key()`：

- `wl_keyboard.key(serial, time, key=evdev code, state)`（`meta-wayland-keyboard.c:236` 广播给焦点 surface）；
- 修饰变了 → `wl_keyboard.modifiers(serial, depressed, latched, locked, group)`；
- 焦点进入时 `wl_keyboard.keymap(format=1, fd, size)` 把 xkb keymap 文本（`xkb_keymap_get_as_string`，mmap）发给客户端；`repeat_info(rate, delay)` 在绑定/变化时发。

客户端（GTK/Qt/kitty…）自己维护 XKB 状态（`wl_keyboard.modifiers` 更新 mask），用 `keycode + 8` 查 keymap 得 keysym/文字，交给控件。**两条通道并存**：`wl_keyboard` 是「键」，`text-input-v3` 是「字」（与 04 章的结论一致，这里给出了它的精确协议路径）。

### 9.3 应用自己当 IBus 客户端（`GTK_IM_MODULE=ibus`）

不走 text-input：GTK 的 `im-ibus.so` 用 libibus 在 IBus 总线上建自己的 `InputContext`（`CreateInputContext("gtk-im-context-ibus")`），把按键直接 `IC.ProcessKeyEvent` 发给 ibus-daemon，自己 `FocusIn/SetCursorLocation` 上报——**compositor 的输入法过滤不参与**（04/06 章的 B2 路线）。GNOME 的 `IBus.Panel` 仍是候选窗接收方（`UpdateLookupTable` 等同样发给 Shell）。同机两套并存（kitty 走 B1、GTK 应用走 B2）时，ibus-daemon 侧按焦点 IC 给引擎派活。

### 9.4 候选窗（Panel 服务）

引擎的 `UpdateLookupTable` 经 ibus-daemon 变成对 `org.freedesktop.IBus.Panel` 的 `UpdateLookupTable(IBusLookupTable, visible)` 方法调用 → GNOME Shell `IBusManager` 的 `PanelService` → `ibusCandidatePopup.js` 用 `lookupTable.get_candidate(i).get_text()` / `get_label(i)` 渲染；光标位置来自 `SetCursorLocation(x,y,w,h)`（IBus 坐标系，来自 text-input 的 `set_cursor_rectangle` 经 Shell `vfunc_set_cursor_location` 上报）。点候选：`PanelService` 发 `CandidateClicked(index, button, state)` 信号 → daemon → 引擎对象上的**方法** `CandidateClicked(index, button, state)` → 青简前端打给 Server `LinuxEvent::Candidate { identity, index }`（带 `DisplayIdentity.revision` 防止过期帧）→ 回 `KeyResult.commit` → `CommitText` 回程。

---

## 10. 三条完整时序（按编号念一遍）

### 时序 A：纯英文直通（无 text-input / 无输入法）

```
1 键盘 EV_KEY KEY_A(30) value=1 + SYN_REPORT  →  evdev
2 libinput: LIBINPUT_EVENT_KEYBOARD_KEY key=30 PRESSED → MetaSeatImpl
3 ClutterKeyEvent(PRESS, keyval='a', keycode=38, evdev=30, state=0)
4 meta_display_handle_event：text-input 无焦点 → 不干预；
  meta_wayland_compositor_update → xkb_info.state 更新；
  快捷键未命中 → meta_wayland_compositor_handle_event
5 wl_keyboard.key(serial, time, 30, 1) → 应用（+ 首次焦点时已有 keymap）
6 应用 XKB: keycode 38 → keysym 'a' → 插入 "a"
```

### 时序 B：拼音「n i Space → 你」（B1：Wayland text-input + GNOME Shell + IBus + 青简）

```
 1  n 按下（evdev 49）→ libinput → ClutterKeyEvent(keyval='n', keycode=57, evdev=49, state=0)
 2  meta_display_handle_event → meta_wayland_text_input_update →
    Shell InputMethod.vfunc_filter_key_event：state|=0（按下）；
    IC.ProcessKeyEvent(110, 49, 0)  [D-Bus：Shell → ibus-daemon]
 3  daemon → 总线：ENG.ProcessKeyEvent(110, 49, 0)  [daemon → org.freedesktop.IBus.Qingjian]
 4  青简 zbus 前端：to_key_event('n') → KeyEvent{virtual_key:110, character:'n', shift:false…}
    → Unix socket JSON：LinuxEvent::Key(release=false)  →  Server
 5  Server(core)：进组句，"n" 候选… → KeyResult{outcome:Consumed, frame:preedit "n"+候选}
 6  前端回布尔 true；present_frame → 发信号（ENG 对象上）：
    UpdatePreeditText("n",1,true,0)、ShowPreeditText、UpdateLookupTable、ShowLookupTable、
    UpdateAuxiliaryText、ShowAuxiliaryText
 7  daemon 路由：→ IC 信号 UpdatePreeditTextWithMode("n",1,true,0)；
    → Panel 方法 UpdateLookupTable/UpdateAuxiliaryText；→ IC.ProcessKeyEvent 回复 true
 8  Shell InputMethod：UpdatePreedit → set_preedit_text("n",1,1,mode)
    → CLUTTER_IM_PREEDIT → text-input-v3：preedit_string("n",1,1) + done(N)
    → 客户端画预编辑；候选窗由 Shell 的 PanelService/ibusCandidatePopup 画
    （SetCursorLocation 同时经 IC→ENG 与 Panel 送达，见 trace）
 9  n 抬起：keyval 110 / keycode 49 / state 0x40000000（RELEASE_MASK）
    → 同样一路走到 Server（release=true）：只更新状态，不回 commit
10  i 按下（105, 23）：同 2–8，preedit "ni"，候选表更新
11  Space 按下（32, 57）：
    IC.ProcessKeyEvent(32,57,0) → ENG.ProcessKeyEvent(32,57,0) → Server
    Server：选首候选「你」→ KeyResult{outcome:Consumed, commit:"你", frame 空}
    前端：emit CommitText("你") + HidePreeditText + UpdatePreeditText(空) + 隐藏候选表
    daemon：→ IC 信号 CommitText("你")、HidePreeditText、UpdatePreeditTextWithMode(空,false)；
            → Panel 隐藏方法；IC 方法回复 true
    Shell：_onCommitText → this.commit("你") → CLUTTER_IM_COMMIT
      → meta_wayland_text_input_handle_event → commit_text 回调
      → zwp_text_input_v3：preedit_string(NULL,0,0) + commit_string("你") + done(M)
    客户端（kitty/GTK）：把 "你" 写入缓冲区
12  Space 抬起：state 带 RELEASE_MASK → 又一帧空状态
```

### 时序 C：单击 Shift 切中英（修饰键被吃的后果）

```
 Shift_L 按下(keyval=0xffe1, keycode=50, state=0)：青简判定是切换键按下→放行
   → Shell notify(false) → 回注副本 → wl_keyboard.key(42, pressed) + modifiers(Shift)
 Shift_L 抬起(state=0x40000000)：青简 toggle_english()，v0.4.1 返回 Consumed(true)
   → Shell notify(true) → 事件消失（不重注入）→ 客户端侧 xkb_info.state 的 Shift 永远没抬起
   → 之后 Ctrl+E 到应用前，Shell 会以 state=Shift|Ctrl 送去，或（依客户端）根本看不到
修复（Server 补丁）：切换照做但抬起保持 Passthrough(false) → 回注 → wl_keyboard 收到抬起
   → modifiers 清 Shift → 客户端 XKB 状态重新对齐。
```

---

## 11. 分层观测：每跳看什么、用什么命令

| 跳 / 层 | 观测工具 | 能看到什么 | 关键判读 |
| --- | --- | --- | --- |
| 内核 evdev | `sudo evtest` / `evemu-record`；`cat /proc/bus/input/devices` | `EV_MSC/MSC_SCAN`、`EV_KEY code= value=`、`EV_SYN` | 键到没到内核、有没有被别的进程 `EVIOCGRAB` 抢走 |
| libinput / mutter | `libinput list-devices`、`libinput debug-events`（另开会话）、`MUTTER_DEBUG=input-events` | `LIBINPUT_EVENT_KEYBOARD_KEY`；mutter 的 `` `Queuing key-press` `` 日志 | 设备在不在 seat；有没有被 seat_key_count 去重掉 |
| Clutter 事件 | `MUTTER_DEBUG=input-events,wayland` | `ClutterKeyEvent` 键值/修饰、事件入队顺序 | `INPUT_METHOD` 标志的二次事件、顺序反转 |
| Wayland（应用侧） | `WAYLAND_DEBUG=1 <app>`、`wev`、kitty `--debug-keyboard` | `zwp_text_input_v3` 的请求/事件、`wl_keyboard.key/keymap/modifiers`；kitty 打印每个键的 mods | 应用侧看到的 `mods` 是否和物理一致；text-input 的 `done(serial)` 配对 |
| IBus 总线（D-Bus） | `dbus-monitor --address "$IBUS_ADDRESS"`（`ibus address` 可查地址）、`gdbus introspect --address "$IBUS_ADDRESS" --dest org.freedesktop.IBus.Qingjian --object-path /org/freedesktop/IBus/Engine/Qingjian/1` | IC/ENG/Panel 的方法调用、信号、`boolean` 回复 | `ProcessKeyEvent` 回复 `true` 还是 `false`（谁吃掉了键）；引擎自省 XML 的签名 |
| 青简前端（zbus） | `RUST_LOG=debug`（引擎 stderr）、`--ibus-xml`、`--check`（不经 IBus 直连 Server 打键） | `按键`/`拿到焦点` 日志、组件 XML、自检候选 | 前端是否连上总线/Server；模型/面板帧 |
| 青简 Server | `QINGJIAN_SOCKET=…`、日志 `~/.local/state/qingjian/logs/`；抓 socket 帧（4B 长度+JSON） | `OpenSession/LinuxHello/KeyResult` 的 JSON | `outcome`、`commit`、`frame`；200 ms 超时/重连 |
| 候选窗 | 看 `UpdateLookupTable` 方法调用（Panel）、`SetCursorLocation` | 候选表内容/位置 | 没候选 = 没发/被静默丢弃（vanilla 签名错） |

---

## 12. 本章小结与速查表

| # | 跳 | 交换的协议/接口 | 关键数据形态 |
| --- | --- | --- | --- |
| 1 | 键盘→内核 | HID/AT scancode → `input_dev` | scancode → `KEY_*` keycode |
| 2 | 内核→用户态 | evdev 字符设备 ABI（`struct input_event` + ioctl） | `type=EV_KEY, code, value 1/0/2` + `SYN_REPORT` |
| 3 | libinput→mutter | 进程内 C 库 API（`libinput_event_keyboard_*`）| evdev code + state + time + seat_key_count |
| 4 | mutter/Clutter | `ClutterKeyEvent`（内部事件结构，全局过滤器 `meta_display_handle_event`）| keysym、xkb keycode(=evdev+8)、state、unicode、flags |
| 5 | Wayland 输入法过滤 | `ClutterInputMethod` vfunc + GNOME Shell GJS（`InputMethod`）| `filter_key_event(event)` → `notify_key_event(event, retval)`；consumed=丢弃，否则带 `INPUT_METHOD` 标志回注 |
| 6 | Shell↔ibus-daemon↔引擎 | D-Bus（IBus 私有总线：`GDBusServer`；IC / Engine / Factory / Panel 接口）| `ProcessKeyEvent(u,u,u)→b`；`CommitText(v)`、`UpdatePreeditTextWithMode(v,u,b,u)`、`UpdateLookupTable(v,b)`；`IBusText/IBusLookupTable` 结构化 `v` |
| 7 | 引擎前端↔Server | Unix socket + 4B LE 长度 + JSON（同步一问一答，200 ms）| `LinuxEvent::Key{event,release}` → `KeyResult{outcome,commit,frame,identity}` |
| 8 | 字回应用 | Wayland `zwp_text_input_v3`（双缓冲 + `done(serial)`）| `commit_string(text)`、`preedit_string(text,cb,ce)`、`delete_surrounding_text` |
| 9 | 键回应用（未吃） | `wl_keyboard`（`wl_seat` 家族）| `wl_keyboard.key(evdev,state)`、`modifiers`、`keymap`（fd, xkb v1）|
| 10 | 候选窗 | IBus `Panel` 接口（daemon→Shell 方法是更新，Shell→daemon 信号是点击）| `UpdateLookupTable`、`SetCursorLocation`、`CandidateClicked` |

一句话串起来：**内核给 keycode，libinput/mutter 加 XKB 翻译成 Clutter 事件；Clutter 过滤器先把键交给 GNOME Shell（经 D-Bus 找 ibus-daemon、再找 zbus 引擎，引擎再经 Unix socket 找独立 Server）；吃掉的键变成 `CommitText/UpdatePreedit` 信号，由 Shell 折成 text-input-v3 的「字」发给应用；放行的键带着 `INPUT_METHOD` 标志回注，走 `wl_keyboard` 的「键」路径；候选窗走 Panel 服务，由 Shell 自绘。**

（相关章节：分层观测工具与故障树见 [08-debugging.md](08-debugging.md)；本章对应的理论层见 [04-wayland-ime-protocols.md](04-wayland-ime-protocols.md) 与 [06-ime-chains.md](06-ime-chains.md)。）
