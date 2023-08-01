
### AStarFindPath
#### 函数原型:
```vb
long AStarFindPath(mapWidth, mapHeight, disable_points, beginX, beginY, endX, endY)
```

#### 参数定义:

* mapWidth  整形数:区域的左上X坐标
* mapHeight 整形数:区域的左上Y坐标
* disable_points 字符串:不可通行的坐标，以"|"分割，例如:"10,15|20,30"
* beginX  整形数:源坐标X
* beginY  整形数:源坐标Y

* endX  整形数:目的坐标X
* endY  整形数:目的坐标Y


#### 返回值:

整形数:
* 0:失败
* 1:成功

#### 示例:
```vb
path=op.AStarFindPath(10,10,"1,0|1,1|1,2|1,3",0,0,9,9)
```
