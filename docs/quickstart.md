# 快速入门

## 注册插件到系统

```bash
cd <path of op>
# 注册32位
regsvr32 op_x86.dll
# 注册64位
# regsvr32 op_x64.dll
```

## 安装 pywin32

```shell
python -m pip install pywin32
```

新建一个 python 脚本，输入以下代码：

```python
# 导入 pywin32 的 Dispatch 函数
from win32com.client import Dispatch
# 创建 op 对象
op=Dispatch("op.opsoft")
# 打印 op 插件的版本
print(op.Ver())
```

如果一切正常，将会输出

```shell
0.4.8.1
```
