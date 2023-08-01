
### FindStr
#### 函数简介:

在屏幕范围(x1,y1,x2,y2)内,查找string(可以是任意个字符串的组合),并返回符合color_format的坐标位置,相似度sim同Ocr接口描述.

(多色,差色查找类似于Ocr接口,不再重述)

#### 函数原型:
```vb
long FindStr(x1,y1,x2,y2,string,color_format,sim,intX,intY)
```
#### 参数定义:

x1 整形数:区域的左上X坐标
y1 整形数:区域的左上Y坐标
x2 整形数:区域的右下X坐标
y2 整形数:区域的右下Y坐标
string 字符串:待查找的字符串,可以是字符串组合，比如"长安|洛阳|大雁塔",中间用"|"来分割字符串
color_format 字符串:颜色格式串, 可以包含换行分隔符,语法是","后加分割字符串. 具体可以查看下面的示例 .注意，RGB和HSV格式都支持.
sim 双精度浮点数:相似度,取值范围0.1-1.0
intX 变参指针:返回X坐标没找到返回-1
intY 变参指针:返回Y坐标没找到返回-1

#### 返回值:

整形数:
返回字符串的索引 没找到返回-1, 比如"长安|洛阳",若找到长安，则返回0

#### 示例:

```vb
op_ret = op.FindStr(0,0,2000,2000,"长安","9f2e3f-000000",1.0,intX,intY)
If intX >= 0 and intY >= 0 Then
     op.MoveTo intX,intY
End If

 

op_ret = op.FindStr(0,0,2000,2000,"长安|洛阳","9f2e3f-000000",1.0,intX,intY)
If intX >= 0 and intY >= 0 Then
     op.MoveTo intX,intY
End If

// 查找时,对多行文本进行换行,换行分隔符是"|". 语法是在","后增加换行字符串.任意字符串都可以.
op_ret = op.FindStr(0,0,2000,2000,"长安|洛阳","9f2e3f-000000,|",1.0,intX,intY)
If intX >= 0 and intY >= 0 Then
     op.MoveTo intX,intY
End If
```
 

 

注: 此函数的原理是先Ocr识别，然后再查找。

---
### FindStrEx
#### 函数简介:

在屏幕范围(x1,y1,x2,y2)内,查找string(可以是任意字符串的组合),并返回符合color_format的所有坐标位置,相似度sim同Ocr接口描述.

(多色,差色查找类似于Ocr接口,不再重述)

#### 函数原型:
```vb
string FindStrEx(x1,y1,x2,y2,string,color_format,sim)
```
#### 参数定义:

x1 整形数:区域的左上X坐标
y1 整形数:区域的左上Y坐标
x2 整形数:区域的右下X坐标
y2 整形数:区域的右下Y坐标
string 字符串:待查找的字符串, 可以是字符串组合，比如"长安|洛阳|大雁塔",中间用"|"来分割字符串
color_format 字符串:颜色格式串, 可以包含换行分隔符,语法是","后加分割字符串. 具体可以查看下面的示例.注意，RGB和HSV格式都支持.
sim 双精度浮点数:相似度,取值范围0.1-1.0

#### 返回值:

#### 字符串:
返回所有找到的坐标集合,格式如下:
"id,x0,y0|id,x1,y1|......|id,xn,yn"
比如"0,100,20|2,30,40" 表示找到了两个,第一个,对应的是序号为0的字符串,坐标是(100,20),第二个是序号为2的字符串,坐标(30,40)


#### 示例:

```vb
op_ret = op.FindStrEx(0,0,2000,2000,"长安|洛阳","9f2e3f-000000",1.0)
If len(op_ret) > 0 Then
   ss = split(op_ret,"|")
   index = 0
   count = UBound(ss) + 1
   Do While index < count
      TracePrint ss(index)
      sss = split(ss(index),",")
      id = int(sss(0))
      x = int(sss(1))
      y = int(sss(2))
      op.MoveTo x,y
      Delay 1000
      index = index+1
   Loop
End If
```


注: 此函数的原理是先Ocr识别，然后再查找。 

---
### Ocr
#### 函数简介:

识别屏幕范围(x1,y1,x2,y2)内符合color_format的字符串,并且相似度为sim,sim取值范围(0.1-1.0),

这个值越大越精确,越大速度越快,越小速度越慢,请斟酌使用!

#### 函数原型:
```vb
string Ocr(x1,y1,x2,y2,color_format,sim)
```
#### 参数定义:

x1 整形数:区域的左上X坐标
y1 整形数:区域的左上Y坐标
x2 整形数:区域的右下X坐标
y2 整形数:区域的右下Y坐标
color_format 字符串:颜色格式串. 

sim 双精度浮点数:相似度,取值范围0.1-1.0

#### 返回值:

字符串:
返回识别到的字符串

#### 示例:

```vb
//RGB单色识别
s = op.Ocr(0,0,2000,2000,"9f2e3f-000000",1.0)
MessageBox s

//RGB单色差色识别
s = op.Ocr(0,0,2000,2000,"9f2e3f-030303",1.0)
MessageBox s

//RGB多色识别(最多支持10种,每种颜色用"|"分割)
s = op.Ocr(0,0,2000,2000,"9f2e3f-030303|2d3f2f-000000|3f9e4d-100000",1.0)
MessageBox s
```
 
---
### OcrEx
#### 函数简介:

识别屏幕范围(x1,y1,x2,y2)内符合color_format的字符串,并且相似度为sim,sim取值范围(0.1-1.0),

这个值越大越精确,越大速度越快,越小速度越慢,请斟酌使用!

这个函数可以返回识别到的字符串，以及每个字符的坐标.

#### 函数原型:
```vb
string OcrEx(x1,y1,x2,y2,color_format,sim)
```
#### 参数定义:

x1 整形数:区域的左上X坐标
y1 整形数:区域的左上Y坐标
x2 整形数:区域的右下X坐标
y2 整形数:区域的右下Y坐标
color_format 字符串:颜色格式串.注意，RGB和HSV格式都支持.
sim 双精度浮点数:相似度,取值范围0.1-1.0

#### 返回值:

字符串:
返回识别到的字符串 格式如  "字符0$x0$y0|…|字符n$xn$yn"

#### 示例:

和Ocr函数相同，只是结果处理有所不同 如下
```vb
op_ret = op.OcrEx(0,0,2000,2000,"ffffff|000000",1.0)
ss = split(op_ret,"|")
index = 0
count = UBound(ss) + 1
Do While index < count
   TracePrint ss(index)
   sss = split(ss(index),"$")
   ocr_s = int(sss(0))
   x = int(sss(1))
   y = int(sss(2))
   TracePrint ocr_s & ","&x&","&y
   index = index+1
Loop
```
注: OcrEx不再像Ocr一样,支持换行分割了.

---
### SetDict
#### 函数简介:

设置字库文件

#### 函数原型:
```vb
long SetDict(index,file)
```
#### 参数定义:

index 整形数:字库的序号,取值为0-19,目前最多支持20个字库
file 字符串:字库文件名

#### 返回值:

整形数:
0:失败
1:成功

#### 示例:

```vb
op_ret = op.SetDict(0,"test.txt")
```
注: 此函数速度很慢，全局初始化时调用一次即可，切换字库用UseDict

---
### UseDict
#### 函数简介:

表示使用哪个字库文件进行识别(index范围:0-9)

设置之后，永久生效，除非再次设定



#### 函数原型:
```vb
long UseDict(index)
```
#### 参数定义:

index 整形数:字库编号(0-9)

#### 返回值:

整形数:
0:失败
1:成功

示例:


```vb
op_ret = op.UseDict(1)
ss = op.Ocr(0,0,2000,2000,"FFFFFF-000000",1.0)
op_ret = op.UseDict(0)
```
 
---
### OcrAuto
#### 函数简介:

识别屏幕范围(x1,y1,x2,y2)内的字符串,自动二值化，而无需指定颜色

适用于字体颜色和背景相差较大的场合

#### 函数原型:
```vb
string OcrAuto(x1,y1,x2,y2,sim)
```
#### 参数定义:

x1 整形数:区域的左上X坐标
y1 整形数:区域的左上Y坐标
x2 整形数:区域的右下X坐标
y2 整形数:区域的右下Y坐标
sim 双精度浮点数:相似度,取值范围0.1-1.0

#### 返回值:

字符串:
返回识别到的字符串

#### 示例:

```vb
s = op.OcrAuto(0,0,100,200,1.0)
MessageBox s
```
---
### OcrFromFile
#### 函数简介:

识别屏幕范围(x1,y1,x2,y2)内符合color_format的字符串,并且相似度为sim,sim取值范围(0.1-1.0),

这个值越大越精确,越大速度越快,越小速度越慢,请斟酌使用!

#### 函数原型:
```vb
string OcrFromFile(file_name,color_format,sim)
```
#### 参数定义:

file_name 字符串：文件名

color_format 字符串:颜色格式串. 

sim 双精度浮点数:相似度,取值范围0.1-1.0

#### 返回值:

字符串:
返回识别到的字符串

#### 示例:

```vb
//RGB单色识别
s = op.FromFile("test.png","9f2e3f-000000",1.0)
MessageBox s
```
 
---
### OcrAutoFromFile
#### 函数简介:

识别屏幕范围(x1,y1,x2,y2)内符合color_format的字符串,自动二值化，而无需指定颜色

适用于字体颜色和背景相差较大的场合

#### 函数原型:
```vb
string OcrAutoFromFile(file_name,sim)
```
#### 参数定义:

color_format 字符串:颜色格式串. 

sim 双精度浮点数:相似度,取值范围0.1-1.0

#### 返回值:

字符串:
返回识别到的字符串

#### 示例:

```vb
//RGB单色识别
s = op.OcrAutoFromFile("test.png",1.0)

MessageBox s
```