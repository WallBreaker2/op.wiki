
### RunApp
#### 函数简介:

运行指定的应用程序.

#### 函数原型:
```vb
long RunApp(app_path,mode)
```
#### 参数定义:

app_path 字符串: 指定的可执行程序全路径.

mode 整形数: 取值如下

      0 : 普通模式

      1 : 加强模式

#### 返回值:

整形数:
0 : 失败

1 : 成功

#### 示例:
```vb
op.RunApp "c:\windows\notepad.exe",0
op.RunApp "notepad",1
```
 
---
### WinExec
#### 函数简介:

运行指定的应用程序.

#### 函数原型:
```vb
long WinExec(cmdline, cmdshow)
```
#### 参数定义:

cmdline 字符串: 指定的可执行程序全路径.

cmdshow 整形数: 取值如下

      0 : 隐藏

      1 : 用最近的大小和位置显示, 激活

 

#### 返回值:

整形数:
0 : 失败

1 : 成功

#### 示例:
```vb
op.WinExec "c:\windows\notepad.exe",1
```
---
### GetCmdStr
#### 函数简介:

运行指定的应用程序.

#### 函数原型:
```vb
string GetCmdStr(cmdline, millseconds)
```
#### 参数定义:

cmdline 字符串: 指定的可执行程序全路径.

millseconds 整形数: 等待的时间(毫秒)

#### 返回值:

字符串:  cmd输出的字符

#### 示例:
```vb
str = op.GetCmdStr("cmd.exe" 2000)
```

