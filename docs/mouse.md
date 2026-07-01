# mouse

操作鼠标

## 接口目录

- [GetCursorPos](#getcursorpos): 获取鼠标位置
- [MoveR](#mover): 鼠标相对于上次坐标移动
- [MoveTo](#moveto): 鼠标移动到指定坐标
- [MoveToEx](#movetoex): 鼠标移动到指定随机坐标
- [LeftClick](#leftclick): 按下鼠标左键
- [LeftDoubleClick](#leftdoubleclick): 双击鼠标左键
- [LeftDown](#leftdown): 按住鼠标左键
- [LeftUp](#leftup): 弹起鼠标左键
- [MiddleClick](#middleclick): 按下鼠标中键
- [MiddleDoubleClick](#middledoubleclick): 双击鼠标中键
- [MiddleDown](#middledown): 按住鼠标中键
- [MiddleUp](#middleup): 弹起鼠标中键
- [RightClick](#rightclick): 按下鼠标右键
- [RightDoubleClick](#rightdoubleclick): 双击鼠标右键
- [RightDown](#rightdown): 按住鼠标右键
- [RightUp](#rightup): 弹起鼠标右键
- [XButton1Click](#xbutton1click): 按下鼠标侧键 1
- [XButton1DoubleClick](#xbutton1doubleclick): 双击鼠标侧键 1
- [XButton1Down](#xbutton1down): 按住鼠标侧键 1
- [XButton1Up](#xbutton1up): 弹起鼠标侧键 1
- [XButton2Click](#xbutton2click): 按下鼠标侧键 2
- [XButton2DoubleClick](#xbutton2doubleclick): 双击鼠标侧键 2
- [XButton2Down](#xbutton2down): 按住鼠标侧键 2
- [XButton2Up](#xbutton2up): 弹起鼠标侧键 2
- [Wheel](#wheel): 垂直滚轮滚动指定距离
- [HWheel](#hwheel): 水平滚轮滚动指定距离
- [WheelDown](#wheeldown): 滚轮向下滚
- [WheelUp](#wheelup): 滚轮向上滚
- [GetCursorShape](#getcursorshape): 获取当前鼠标形状特征
- [SetMouseDelay](#setmousedelay): 设置鼠标单击或者双击时,鼠标按下和弹起的时间间隔

## 接口方法

### GetCursorPos

获取鼠标位置

```c
long GetCursorPos(x,y)
```

| 参数 | 类型  | 描述                  |
| ---- | ----- | --------------------- |
| x    | int\* | 变参指针: 返回 X 坐标 |
| y    | int\* | 变参指针: 返回 Y 坐标 |

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
var x, y int
op.GetCursorPos(&x,&y)
printf("x:%d,y:%d",x,y)
```

### MoveR

鼠标相对于上次的位置移动 rx,ry.

```c
long MoveR(rx,ry)
```

| 参数 | 类型 | 描述                |
| ---- | ---- | ------------------- |
| rx   | int  | 相对于上次的 X 偏移 |
| ry   | int  | 相对于上次的 Y 偏移 |

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.MoveR(rx,ry)
```

### MoveTo

把鼠标移动到目的点(x,y)

```c
long MoveTo(x,y)
```

| 参数 | 类型 | 描述   |
| ---- | ---- | ------ |
| x    | int  | X 坐标 |
| y    | int  | Y 坐标 |

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.MoveTo(x,y)
```

### MoveToEx

把鼠标移动到目的范围内的任意一点

```c
string MoveToEx(x,y,w,h)
```

| 参数 | 类型 | 描述              |
| ---- | ---- | ----------------- |
| x    | int  | X 坐标            |
| y    | int  | Y 坐标            |
| w    | int  | 宽度(从 x 计算起) |
| h    | int  | 高度(从 y 计算起) |

**返回值**

类型：`string`

返回要移动到的目标点. 格式为 x,y. 比如 MoveToEx 100,100,10,10,返回值可能是 101,102

**示例**

```c
// 移动鼠标到(100,100)到(110,110)这个矩形范围内的任意一点.
op.MoveToEx(100,100,10,10)
```

注: 此函数的意思是移动鼠标到指定的范围(x,y,x+w,y+h)内的任意随机一点。w 或 h 可以为负数，此时随机范围会向 x 或 y 的反方向展开。

### LeftClick

按下鼠标左键

```c
long LeftClick()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.LeftClick()
```

### LeftDoubleClick

双击鼠标左键

```c
long LeftDoubleClick()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.LeftDoubleClick()
```

### LeftDown

按住鼠标左键

```c
long LeftDown()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.LeftDown()
```

### LeftUp

弹起鼠标左键

```c
long LeftUp()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.LeftUp()
```

### MiddleClick

按下鼠标中键

```c
long MiddleClick()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.MiddleClick()
```

### MiddleDoubleClick

双击鼠标中键

```c
long MiddleDoubleClick()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.MiddleDoubleClick()
```

### MiddleDown

按住鼠标中键

```c
long MiddleDown()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.MiddleDown()
```

### MiddleUp

弹起鼠标中键

```c
long MiddleUp()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.MiddleUp()
```

### RightClick

按下鼠标右键

```c
long RightClick()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.RightClick()
```

### RightDoubleClick

双击鼠标右键

```c
long RightDoubleClick()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.RightDoubleClick()
```

### RightDown

按住鼠标右键

```c
long RightDown()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.RightDown()
```

### RightUp

弹起鼠标右键

```c
long RightUp()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.RightUp()
```

### XButton1Click

按下鼠标侧键 1

```c
long XButton1Click()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.XButton1Click()
```

### XButton1DoubleClick

双击鼠标侧键 1

```c
long XButton1DoubleClick()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.XButton1DoubleClick()
```

### XButton1Down

按住鼠标侧键 1

```c
long XButton1Down()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.XButton1Down()
```

### XButton1Up

弹起鼠标侧键 1

```c
long XButton1Up()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.XButton1Up()
```

### XButton2Click

按下鼠标侧键 2

```c
long XButton2Click()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.XButton2Click()
```

### XButton2DoubleClick

双击鼠标侧键 2

```c
long XButton2DoubleClick()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.XButton2DoubleClick()
```

### XButton2Down

按住鼠标侧键 2

```c
long XButton2Down()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.XButton2Down()
```

### XButton2Up

弹起鼠标侧键 2

```c
long XButton2Up()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.XButton2Up()
```

### Wheel

垂直滚轮滚动指定距离

```c
long Wheel(delta)
```

| 参数  | 类型 | 描述                                         |
| ----- | ---- | -------------------------------------------- |
| delta | int  | 滚动距离。正数向上，负数向下，120 为一格滚轮 |

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.Wheel(120)
op.Wheel(-120)
```

### HWheel

水平滚轮滚动指定距离

```c
long HWheel(delta)
```

| 参数  | 类型 | 描述                                             |
| ----- | ---- | ------------------------------------------------ |
| delta | int  | 滚动距离。正数向右，负数向左，120 为一格滚轮距离 |

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.HWheel(120)
op.HWheel(-120)
```

### WheelDown

滚轮向下滚

```c
long WheelDown()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.WheelDown()
```

### WheelUp

滚轮向上滚

```c
long WheelUp()
```

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.WheelUp()
```

### GetCursorShape

获取当前鼠标形状特征

```c
string GetCursorShape()
```

**返回值**

类型：`string`

返回当前鼠标形状的特征字符串，获取失败返回空字符串

**示例**

```c
shape = op.GetCursorShape()
```

### SetMouseDelay

该函数旨在设置鼠标单击或双击时，鼠标按下和弹起之间的时间间隔。

```c
long SetMouseDelay(type,delay)
```

| 参数  | 类型   | 描述                                                             |
| ----- | ------ | ---------------------------------------------------------------- |
| type  | string | 鼠标类型，取值： "normal" \| "windows" \| "dx"                   |
| delay | int    | 指定鼠标按下和弹起之间的时间间隔，单位通常为毫秒（milliseconds） |

当取值为"normal",默认为: 30ms

当取值为"windows",默认为: 10ms

当取值为"dx",默认为: 40ms

**返回值**

类型：`int`

- 0：失败
- 1：成功

**示例**

```c
op.SetMouseDelay("dx",1000)
```
