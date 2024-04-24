# 常见问题

## 交流

QQ 群：743710486

## 报错

1. 报错信息：`x64info: Could not initialize tesseract`

   - 解决方案： 需要把**tess_model**文件夹放到程序根目录
   - 目录结构：

     ```file
     project/
     |-- tess_model/
     | |-- ...
     |
     |-- paddle/
     | |-- ...
     |
     |-- tools.dll
     |-- tools_86.dll
     |-- op_x64.dll
     |-- op_x86.dll.dll
     |-- main.py
     ```
