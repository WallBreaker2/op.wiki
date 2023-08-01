
### GetCursorPos
#### 函数简介:

获取鼠标位置.

#### 函数原型:
```vb
long GetCursorPos(x,y)
```
#### 参数定义:

x 变参指针: 返回X坐标

y 变参指针: 返回Y坐标

#### 返回值:

整形数:
0 : 失败

1 : 成功

#### 示例:

 
```vb
op.GetCursorPos x,y
MessageBox x&","&y
```
注: 同大多数接口一样,返回的x,y坐标是根据绑定的鼠标参数来决定.  如果绑定了窗口，那么获取的坐标是相对于绑定窗口，否则是屏幕坐标.  
另外，此函数获取的坐标是真实的鼠标坐标，对于某些自绘鼠标位置不一定准确。请自行测试.

---
### GetKeyState
#### 函数简介:

获取指定的按键状态.(前台信息,不是后台)

#### 函数原型:
```vb
long GetKeyState(vk_code)
```
#### 参数定义:

vk_code 整形数:虚拟按键码

#### 返回值:

整形数:
0:弹起
1:按下

#### 示例:

```vb
TracePrint op.GetKeyState(13)
```
----
### KeyDown
#### 函数简介:

按住指定的虚拟键码

#### 函数原型:
```vb
long KeyDown(vk_code)
```
#### 参数定义:

vk_code 整形数:虚拟按键码

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:
```vb
op.KeyDown 13
```


 
---
### KeyDownChar
#### 函数简介:

按住指定的虚拟键码

#### 函数原型:
```vb
long KeyDownChar(key_str)
```
#### 参数定义:

key_str 字符串: 字符串描述的键码. 大小写无所谓. 点这里查看具体对应关系.

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:
```vb
op.KeyDownChar "enter"
op.KeyDownChar "1"
op.KeyDownChar "F1"
op.KeyDownChar "a"
op.KeyDownChar "B"
```


 
---
### KeyPress
#### 函数简介:

按下指定的虚拟键码

#### 函数原型:
```vb
long KeyPress(vk_code)
```
#### 参数定义:

vk_code 整形数:虚拟按键码

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op.KeyPress 13
```
---
### KeyPressChar
#### 函数简介:

按下指定的虚拟键码

#### 函数原型:
```vb
long KeyPressChar(key_str)
```
#### 参数定义:

key_str 字符串: 字符串描述的键码. 大小写无所谓. 点这里查看具体对应关系.

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op.KeyPressChar "enter"
op.KeyPressChar "1"
op.KeyPressChar "F1"
op.KeyPressChar "a"
op.KeyPressChar "B"
```
----
### KeyUp
#### 函数简介:

弹起来虚拟键vk_code

#### 函数原型:
```vb
long KeyUp(vk_code)
```
#### 参数定义:

vk_code 整形数:虚拟按键码

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op.KeyUp 13
```
---
### KeyUpChar
#### 函数简介:

弹起来虚拟键key_str

#### 函数原型:
```vb
long KeyUpChar(key_str)
```
#### 参数定义:

key_str 字符串: 字符串描述的键码. 大小写无所谓. 点这里查看具体对应关系.

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op.KeyUpChar "enter"
op.KeyUpChar "1"
op.KeyUpChar "F1"
op.KeyUpChar "a"
op.KeyUpChar "B"
```
---
### LeftClick
#### 函数简介:

按下鼠标左键

#### 函数原型:
```vb
long LeftClick()
```
#### 参数定义:

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op.LeftClick
```
---
### LeftDoubleClick
#### 函数简介:

双击鼠标左键

#### 函数原型:
```vb
long LeftDoubleClick()
```
#### 参数定义:

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op.LeftDoubleClick
```
---
### LeftDown
#### 函数简介:

按住鼠标左键

#### 函数原型:
```vb
long LeftDown()
```
#### 参数定义:

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op.LeftDown
```
---
### LeftUp
#### 函数简介:

弹起鼠标左键

#### 函数原型:
```vb
long LeftUp()
```
#### 参数定义:

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op.LeftUp
```
---
### MiddleClick
#### 函数简介:

按下鼠标中键

#### 函数原型:
```vb
long MiddleClick()
```
#### 参数定义:

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:
```vb
op.MiddleClick
```
---
### MiddleDown
#### 函数简介:

按住鼠标中键

#### 函数原型:
```vb
long MiddleDown()
```
#### 参数定义:

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op.MiddleDown
```
---
### MiddleUp
#### 函数简介:

弹起鼠标中键

#### 函数原型:
```vb
long MiddleUp()
```
#### 参数定义:

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op.MiddleUp
```
---
### MoveR
#### 函数简介:

鼠标相对于上次的位置移动rx,ry.    

#### 函数原型:
```vb
long MoveR(rx,ry)
```
#### 参数定义:

rx 整形数:相对于上次的X偏移
ry 整形数:相对于上次的Y偏移

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op.MoveR rx,ry
```
 


 
---
### MoveTo
#### 函数简介:

把鼠标移动到目的点(x,y)

#### 函数原型:
```vb
long MoveTo(x,y)
```
#### 参数定义:

x 整形数:X坐标
y 整形数:Y坐标

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op.MoveTo x,y
```
---
### MoveToEx
#### 函数简介:

把鼠标移动到目的范围内的任意一点

#### 函数原型:
```vb
string MoveToEx(x,y,w,h)
```
#### 参数定义:

x 整形数:X坐标
y 整形数:Y坐标
w 整形数:宽度(从x计算起)
h 整形数:高度(从y计算起)

#### 返回值:

字符串:
返回要移动到的目标点. 格式为x,y.  比如MoveToEx 100,100,10,10,返回值可能是101,102

#### 示例:
```vb
// 移动鼠标到(100,100)到(110,110)这个矩形范围内的任意一点.
op.MoveToEx 100,100,10,10
```
注: 此函数的意思是移动鼠标到指定的范围(x,y,x+w,y+h)内的任意随机一点.

---
### RightClick
#### 函数简介:

按下鼠标右键

#### 函数原型:
```vb
long RightClick()
```
#### 参数定义:

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op.RightClick
```
---
### RightDown
#### 函数简介:

按住鼠标右键

#### 函数原型:
```vb
long RightDown()
```
#### 参数定义:

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op.RightDown
```
---
### RightUp
#### 函数简介:

弹起鼠标右键

#### 函数原型:
```vb
long RightUp()
```
#### 参数定义:

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op.RightUp
```
---
### WaitKey
#### 函数简介:

等待指定的按键按下 (前台,不是后台)

#### 函数原型:
```vb
long WaitKey(vk_code,time_out)
```
#### 参数定义:

vk_code 整形数:虚拟按键码,当此值为0，表示等待任意按键。 鼠标左键是1,鼠标右键时2,鼠标中键是4.
time_out 整形数:等待多久,单位毫秒. 如果是0，表示一直等待

#### 返回值:

#### 整形数:
0:超时
1:指定的按键按下 (当vk_code不为0时)
按下的按键码:(当vk_code为0时)

#### 示例:

```vb
op.WaitKey 66,0
```
---
### WheelDown
#### 函数简介:

滚轮向下滚

#### 函数原型:
```vb
long WheelDown()
```
#### 参数定义:

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op.WheelDown
```
---
### WheelUp
#### 函数简介:

滚轮向上滚

#### 函数原型:
```vb
long WheelUp()
```
#### 参数定义:

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op.WheelUp
```
---
|key_str |    虚拟键码|
| - | - |
|"1" |        49|
|"2"|         50|
"3"|          51
"4"|          52
"5"|          53
"6"|          54
"7"|          55
"8"|          56
"9"|          57
"0"|          48
"-"|          189
"="|          187
"back"|       8
"a"|          65
"b"|          66
"c"|          67
"d"|          68
"e"|          69
"f"|          70
"g"|          71
"h"|          72
"i"|          73
"j"|          74
"k"|          75
"l"|          76
"m"|          77
"n"|          78
"o"|          79
"p"|          80
"q"|          81
"r"|          82
"s"|          83
"t"|          84
"u"|          85
"v"|          86
"w"|          87
"x"|          88
"y"|          89
"z"|          90
"ctrl"|       17
"alt"|        18
"shift"|      16
"win"|        91
"space"|      32
"cap"|        20
"tab"|        9
"~"|          192
"esc"|        27
"enter"|      13
"up"|         38
"down"|       40
"left"|       37
"right"|      39
"option"|     93
"print"|      44
"delete"|     46
"home"|       36
"end"|        35
"pgup"|       33
"pgdn"|       34
"f1"|         112
"f2"|         113
"f3"|         114
"f4"|         115
"f5"|         116
"f6"|         117
"f7"|         118
"f8"|         119
"f9"|         120
"f10"|        121
"f11"|        122
"f12"|        123
"["|          219
"]"|          221
"\\"|         220
";"|          186
"'"|          222
"\|"|          188
"."|          190
"/"|          191
