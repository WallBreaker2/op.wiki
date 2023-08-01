## 快速入门

### 使用前确保插件已安装到系统！！！

这里以 python 语言为例
首先安装 pywin32

```shell
python -m pip install pywin32
```

安装完成之后，新建一个 python 脚本，输入以下代码：

```python
# import moudles 导入pywin32的 Dispatch 函数
from win32com.client import Dispatch
# create op instance 创建op对象
op=Dispatch("op.opsoft")
# print version of op 打印op插件的版本
print(op.Ver())
```

如果一切正常，将会输出

```shell
0.3.9.0
```
