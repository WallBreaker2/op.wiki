# OP(operator & open)

本文档主要内容有 op 插件的安装，编译，使用以及注意事项等。

## 状态

op 插件在 2019 年时开始开发，一直在更新中

## 功能特色

1. Windows 消息模拟，常见的键盘消息和鼠标消息模拟。
2. 支持常见的截图方式，gdi,dx（包括 d3d9,d3d10,d3d11),opengl 截图，支持常见模拟器（雷电，夜神）的最小化截图
3. 找色找图,支持偏色，支持模糊识别
4. 字符识别(OCR)，支持字库识别与 OCR HTTP 服务识别，内置 Tesseract / PaddleOCR 服务接入方式，兼容大漠字库
5. 插件有 32 位和 64 位版本，支持 32/64 位绑定
6. 项目完全开源,无后门无病毒，可放心使用

## 文档目录

- [Quickstart](./docs/quickstart): 快速入门
- [Install](./docs/install): 插件注册、免注册
- [Base](./docs/base): 基本设置，比如全局路径
- [Background](./docs/background): 窗口绑定相关
- [Window](./docs/window): 窗口查询、遍历、发送字符等窗口操作
- [Mouse](./docs/mouse): 鼠标操作
- [Keypad](./docs/keypad): 键盘操作
- [OCR](./docs/ocr): 设置字库、OCR 服务切换、文字识别
- [Image Proc](./docs/ImageProc): 找色、找图等函数
- [OpenCV](./docs/opencv): OpenCV 图像处理和模板匹配
- [Algorithm](./docs/algorithm): 常用算法，例如 A 星算法
- [Memory](./docs/memory): 内存相关操作
- [System](./docs/system): 系统命令

## Demo

- [C++](./c--)
- [C#](./demo/cs)
- [Lua](./demo/lua)
- [Golang](./demo/golang)
- [Rust](./demo/rust)
- [Node.js](./demo/node)
- [Java](./demo/java)
- [Python](./demo/python)

## 下载

[插件下载](https://github.com/WallBreaker2/op/releases)

[测试工具](https://github.com/flaot/OPTestTool)

## 常见问题

- [QA](./QA)
