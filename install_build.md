## 安装
### 下载
插件和配套工具可在[这里](https://github.com/WallBreaker2/op/releases)获得
### 注册插件到系统
右击插件目录中的install.bat，选择以管理员的身份运行，或者手动注册
```shell
cd /d op路径
regsvr32 op_x86.dll
```
## 编译
### 编译环境
* OS: windows 10 64位d
* 编译器: vs2019 MSVC2017 32/64
* Windows SDK: 10.0.18362.0 (如果不同，可以在vs项目属性-->常规-->Windows SDk版本手动改一下)
* DirectX SDK: 最新的即可
### 第三方库
* [blackbone](https://github.com/DarthTon/Blackbone.git)(虽然项目已经链接了此库，但由于静态库不一定适合其他vs版本，最好自己手动编译)
* [kiero](https://github.com/Rebzzel/kiero.git)(已在源码内，无需安装)
* [minhook](https://github.com/TsudaKageyu/minhook.git)(推荐使用[Vcpkg](https://github.com/Microsoft/vcpkg.git)安装)
* [boost-stacktrace]()(可选，安装使用vcpkg.如果不想安装，注释掉helpfunc.cpp中的宏定义USE_BOOST_STACK_TRACE即可)