# Python OpenCV 版本示例

查看 op 插件版本和 OpenCV 版本。

## Code

```python
from win32com.client import Dispatch

# 创建 op COM 对象
op = Dispatch("op.opsoft")

# 查看插件版本
print("op 版本:", op.Ver())

# 查看 OpenCV 版本
print("OpenCV 版本:", op.CvGetOpenCvVersion())
```
