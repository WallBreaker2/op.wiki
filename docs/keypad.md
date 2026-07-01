# keypad

操作键盘按键

## 接口目录

- [GetKeyState](#getkeystate): 获取指定的按键状态
- [KeyDown](#keydown): 按住指定的虚拟键码
- [KeyDownChar](#keydownchar): 按住指定的键码名称
- [KeyUp](#keyup): 弹起来虚拟键
- [KeyUpChar](#keyupchar): 弹起来按键名称
- [WaitKey](#waitkey): 等待指定的按键按下
- [KeyPress](#keypress): 按住指定的虚拟键码
- [KeyPressChar](#keypresschar): 按住指定的按键名称
- [KeyPressStr](#keypressstr): 按顺序输入字符串
- [SetKeypadDelay](#setkeypaddelay): 设置按键时,键盘按下和弹起的时间间隔

## 接口方法

### GetKeyState

获取指定的按键状态.(前台信息,不是后台)

```c
long GetKeyState(vk_code)
```

| 参数    | 类型 | 描述       |
| ------- | ---- | ---------- |
| vk_code | int  | 虚拟按键码 |

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.GetKeyState(13)
```

### KeyDown

按住指定的虚拟键码

```c
long KeyDown(vk_code)
```

| 参数    | 类型 | 描述       |
| ------- | ---- | ---------- |
| vk_code | int  | 虚拟按键码 |

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.KeyDown(13)
```

### KeyDownChar

按住指定的虚拟键码,字符串形式

```c
long KeyDownChar(key_str)
```

| 参数    | 类型   | 描述                                                              |
| ------- | ------ | ----------------------------------------------------------------- |
| key_str | string | 字符串描述的键码,大小写无所谓，按键具体对应关系[按键码](#keycode) |

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.KeyDownChar("enter")
op.KeyDownChar("1")
op.KeyDownChar("F1")
op.KeyDownChar("a")
op.KeyDownChar("B")
```

### KeyUp

弹起来虚拟键 vk_code

```c
long KeyUp(vk_code)
```

| 参数    | 类型 | 描述       |
| ------- | ---- | ---------- |
| vk_code | int  | 虚拟按键码 |

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.KeyUp(13)
```

### KeyUpChar

弹起来虚拟键,字符串形式

```c
long KeyUpChar(key_str)
```

| 参数    | 类型   | 描述                                                                  |
| ------- | ------ | --------------------------------------------------------------------- |
| key_str | string | 字符串描述的键码,大小写无所谓，按键具体对应关系查看[按键码](#keycode) |

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.KeyUpChar("enter")
op.KeyUpChar("1")
op.KeyUpChar("F1")
op.KeyUpChar("a")
op.KeyUpChar("B")
```

### WaitKey

等待指定的按键按下 (前台,不是后台)

```c
long WaitKey(vk_code,time_out)
```

| 参数     | 类型   | 描述                                                                                 |
| -------- | ------ | ------------------------------------------------------------------------------------ |
| vk_code  | int    | 虚拟按键码,当此值为：0，表示等待任意按键。 鼠标左键是：1,鼠标右键时：2,鼠标中键是：4 |
| time_out | string | 等待多久,单位毫秒. 如果是 0，表示一直等待                                            |

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.WaitKey(66,0)
```

### KeyPress

按住指定的虚拟键码

```c
long KeyPress(vk_code)
```

| 参数    | 类型 | 描述       |
| ------- | ---- | ---------- |
| vk_code | int  | 虚拟按键码 |

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.KeyPress(13)
```

### KeyPressChar

按住指定的虚拟键码,字符串形式

```c
long KeyPressChar(key_str)
```

| 参数    | 类型   | 描述                                                                  |
| ------- | ------ | --------------------------------------------------------------------- |
| key_str | string | 字符串描述的键码,大小写无所谓，按键具体对应关系查看[按键码](#keycode) |

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.KeyPressChar("enter")
op.KeyPressChar("1")
op.KeyPressChar("F1")
op.KeyPressChar("a")
op.KeyPressChar("B")
```

### KeyPressStr

按顺序输入字符串

```c
long KeyPressStr(key_str,delay)
```

| 参数    | 类型   | 描述                                   |
| ------- | ------ | -------------------------------------- |
| key_str | string | 要输入的字符串                         |
| delay   | int    | 每个字符之间的延迟时间，单位通常为毫秒 |

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.KeyPressStr("hello",50)
```

说明：在 `windows` 和 `dx` 后台模式下，`KeyPressStr` 会按字符发送文本。中文、日文等 Unicode 字符不需要拆成虚拟键码；目标窗口是否接收，仍取决于它是否处理文本消息。

### SetKeypadDelay

该函数旨在设置按键时，键盘按下和弹起之间的时间间隔。

```c
long SetKeypadDelay(type,delay)
```

| 参数  | 类型   | 描述                                                             |
| ----- | ------ | ---------------------------------------------------------------- |
| type  | string | 键盘类型，取值： "normal" \| "normal.hd" \| "windows" \| "dx"   |
| delay | int    | 指定键盘按下和弹起之间的时间间隔，单位通常为毫秒（milliseconds） |

当取值为"normal",默认为: 30ms

当取值为"normal.hd",默认为: 30ms

当取值为"windows",默认为: 10ms

当取值为"dx",默认为: 50ms

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.SetKeypadDelay("dx",1000)
```

### 后台键盘模式说明

`BindWindow` 的 `keypad` 参数目前支持：

| 值        | 说明                                     |
| --------- | ---------------------------------------- |
| normal    | 使用系统前台键盘输入                     |
| normal.hd | 使用扫描码方式发送，适合部分前台程序     |
| windows   | 使用窗口消息发送后台按键                 |
| dx        | 使用注入 hook 发送后台按键和字符消息     |

如果目标程序是普通编辑框，`windows` 通常更直接。如果目标程序读取 DirectInput、Raw Input 或自己的键盘状态，`dx` 可能更合适。两者都不是万能模式，游戏和带保护的程序可能会忽略这些输入。

## KeyCode

这里用于查询虚拟按键码，以及 `key_str` 参数当前支持的按键名称。

### 说明

- `KeyPress` / `KeyDown` / `KeyUp` 这类接口可以直接传虚拟键码。
- `KeyPressChar` / `KeyDownChar` / `KeyUpChar` 支持两种写法：
  - 命名键，例如 `ctrl`、`enter`、`menu`
  - 单字符，例如 `a`、`A`、`!`、`[`、`]`
- 单字符输入会按当前键盘布局解析，不要求每个字符都出现在命名键表里。

### 命名键

| key_str | 虚拟键码 |
| ------- | -------- |
| back    | 8        |
| ctrl    | 17       |
| lctrl   | 162      |
| rctrl   | 163      |
| alt     | 18       |
| lalt    | 164      |
| ralt    | 165      |
| shift   | 16       |
| lshift  | 160      |
| rshift  | 161      |
| win     | 91       |
| lwin    | 91       |
| rwin    | 92       |
| space   | 32       |
| cap     | 20       |
| tab     | 9        |
| esc     | 27       |
| enter   | 13       |
| up      | 38       |
| down    | 40       |
| left    | 37       |
| right   | 39       |
| menu    | 93       |
| print   | 44       |
| insert  | 45       |
| delete  | 46       |
| pause   | 19       |
| scroll  | 145      |
| home    | 36       |
| end     | 35       |
| pgup    | 33       |
| pgdn    | 34       |
| f1      | 112      |
| f2      | 113      |
| f3      | 114      |
| f4      | 115      |
| f5      | 116      |
| f6      | 117      |
| f7      | 118      |
| f8      | 119      |
| f9      | 120      |
| f10     | 121      |
| f11     | 122      |
| f12     | 123      |
| num0    | 96       |
| num1    | 97       |
| num2    | 98       |
| num3    | 99       |
| num4    | 100      |
| num5    | 101      |
| num6    | 102      |
| num7    | 103      |
| num8    | 104      |
| num9    | 105      |
| numlock | 144      |
| num.    | 110      |
| num*    | 106      |
| num+    | 107      |
| num-    | 109      |
| num/    | 111      |

### 常见单字符

这些字符通常直接作为单字符传入，不要求出现在命名键表里。

| 字符 | 虚拟键码 |
| ---- | -------- |
| 0    | 48       |
| 1    | 49       |
| 2    | 50       |
| 3    | 51       |
| 4    | 52       |
| 5    | 53       |
| 6    | 54       |
| 7    | 55       |
| 8    | 56       |
| 9    | 57       |
| a    | 65       |
| b    | 66       |
| c    | 67       |
| d    | 68       |
| e    | 69       |
| f    | 70       |
| g    | 71       |
| h    | 72       |
| i    | 73       |
| j    | 74       |
| k    | 75       |
| l    | 76       |
| m    | 77       |
| n    | 78       |
| o    | 79       |
| p    | 80       |
| q    | 81       |
| r    | 82       |
| s    | 83       |
| t    | 84       |
| u    | 85       |
| v    | 86       |
| w    | 87       |
| x    | 88       |
| y    | 89       |
| z    | 90       |
| -    | 189      |
| =    | 187      |
| ~    | 192      |
| [    | 219      |
| ]    | 221      |
| \    | 220      |
| ;    | 186      |
| '    | 222      |
| ,    | 188      |
| .    | 190      |
| /    | 191      |

### 注意

- `menu` 对应的是 `VK_APPS->Application key`，也就是上下文菜单键。
- 像 `A`、`!` 这类需要修饰键的字符，会自动拆成主键加修饰键处理。
- 单字符最终使用当前系统键盘布局解析，实际结果会受输入法和键盘布局影响。

