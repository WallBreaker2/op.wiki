# OP(operator & open)
本文档主要内容有op插件的安装，编译，使用以及注意事项等。
## 状态
op插件在2019年时开始开发，一直在更新中
## 功能特色
1. Windows消息模拟，常见的键盘消息和鼠标消息模拟。
2. 支持常见的截图方式，gdi,dx（包括d3d9,d3d10,d3d11),opengl截图，支持常见模拟器（雷电，夜神）的最小化截图
3. 找色找图,支持偏色，支持模糊识别
4. 字符识别(OCR),最大支持255 X 255 超大点阵，支持偏色，支持模糊识别，支持系统字库，兼容大漠字库
5. 插件有32位和64位版本，支持32/64位绑定
6. 项目完全开源,无后门无病毒，可放心使用
## 文档目录
1. [简介](./index.md)： 简要介绍op插件的主要功能
2. [[快速开始|./quick_start.md]]： 通过一个简单的例子快速入门
3. [安装和编译](./install_build.md)： 介绍插件的安装方式和编译步骤
4. [接口说明](./interface.md)： 详细介绍op插件的所有接口
   1. [窗口](./interface/window.md)： 窗口查询，遍历，发送字符等窗口操作
   2. [基本设置](./interface/base_option.md)： 设置插件的一些属性，例如路径，开启调试信息等
   3. [后台设置](./interface/background.md)： 窗口绑定相关
   4. [WinApi](./interface/winapi.md)： 一些常用winapi的封装
   5. [键鼠](./interface/keypad_mouse.md)： 常见的鼠标和键盘操作
   6.  [图色](./interface/image_proc.md)： 找色找图等函数
   7.  [算法](./interface/algorthm.md)： 常用的算法，例如A星
   8.  [文字识别](./interface/ocr.md)：设置字库，Ocr等
5.  Demo：介绍常见几种语言的调用例子
    1.  [C++](./demo/c++.md)
    2.  [Python](./demo/lua.md)
    3.  [lua](demo/lua.md)
6.  [常见问题](./QA.md)： 一些常见问题的处理

 

[插件下载](https://github.com/WallBreaker2/op/releases)



 
