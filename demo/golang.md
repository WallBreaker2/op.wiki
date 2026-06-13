# Golang 调用示例

Go 可以通过 `go-ole` 创建 `op.opsoft` COM 对象。下面先给出已注册 COM 的基础示例，再给出 x64 免注册示例。

## 已注册 COM 示例

适用于已经通过 `regsvr32` 或安装脚本注册过 op 插件的环境。

## Code

```go
package main

import (
	"fmt"
	"log"

	"github.com/go-ole/go-ole"
	"github.com/go-ole/go-ole/oleutil"
)

func main() {
	// 初始化当前线程的 COM 环境
	if err := ole.CoInitialize(0); err != nil {
		log.Fatal(err)
	}
	defer ole.CoUninitialize()

	// 创建 op COM 对象
	unknown, err := oleutil.CreateObject("op.opsoft")
	if err != nil {
		log.Fatal(err)
	}
	defer unknown.Release()

	op, err := unknown.QueryInterface(ole.IID_IDispatch)
	if err != nil {
		log.Fatal(err)
	}
	defer op.Release()

	// 调用 op.Ver()
	version, err := oleutil.CallMethod(op, "Ver")
	if err != nil {
		log.Fatal(err)
	}

	fmt.Println("op version:", version.ToString())
}
```

## x64 免注册示例

通过 `tools.dll` 的 `setupW` 加载 `op_x64.dll`，不需要使用 `regsvr32` 注册插件。

示例假设程序运行目录下有如下结构：

```text
app.exe
op/
  x64/
    tools.dll
    op_x64.dll
```

## Code

```go
package main

import (
	"fmt"
	"log"
	"path/filepath"
	"runtime"
	"syscall"
	"unsafe"

	"github.com/go-ole/go-ole"
	"github.com/go-ole/go-ole/oleutil"
)

func setupOpRegFree(pluginRoot string) error {
	// 当前示例只用于 64 位 Go 进程
	// x86 下 tools.dll 的 setupW 是 cdecl，Go syscall 直接调用不适合作为通用示例
	if runtime.GOARCH != "amd64" {
		return fmt.Errorf("免注册示例仅适用于 64 位 Go 进程")
	}

	toolsDll := filepath.Join(pluginRoot, "x64", "tools.dll")
	opDll := filepath.Join(pluginRoot, "x64", "op_x64.dll")

	tool := syscall.NewLazyDLL(toolsDll)
	setupW := tool.NewProc("setupW")

	// setupW 使用宽字符路径，中文路径推荐使用 setupW
	opPath, err := syscall.UTF16PtrFromString(opDll)
	if err != nil {
		return err
	}

	// setupW 必须在 CreateObject 之前调用
	ret, _, _ := setupW.Call(uintptr(unsafe.Pointer(opPath)))
	if ret != 1 {
		return fmt.Errorf("免注册加载失败: %s", opDll)
	}

	return nil
}

func main() {
	// 程序运行目录下的 op 目录，也可以改成自己的插件释放目录
	pluginRoot := filepath.Join(".", "op")

	if err := setupOpRegFree(pluginRoot); err != nil {
		log.Fatal(err)
	}

	// setupW 成功后，按普通 COM 方式创建对象
	if err := ole.CoInitialize(0); err != nil {
		log.Fatal(err)
	}
	defer ole.CoUninitialize()

	unknown, err := oleutil.CreateObject("op.opsoft")
	if err != nil {
		log.Fatal(err)
	}
	defer unknown.Release()

	op, err := unknown.QueryInterface(ole.IID_IDispatch)
	if err != nil {
		log.Fatal(err)
	}
	defer op.Release()

	version, err := oleutil.CallMethod(op, "Ver")
	if err != nil {
		log.Fatal(err)
	}

	fmt.Println("op version:", version.ToString())
}
```

## 说明

- `go-ole` 需要先调用 `ole.CoInitialize(0)`，使用结束后调用 `ole.CoUninitialize()`。
- `tools.dll` 由项目的 `tools/` 工程生成，导出 `setupA` 和 `setupW`。
- `setupW` 只在当前进程内生效，不会写入系统注册表。
- 当前 Go 进程、`tools.dll`、`op_x86.dll/op_x64.dll` 的位数必须一致。
- 当前 `setupA/setupW` 是 `cdecl` 调用约定；Go x64 在 Windows 下只有一种 ABI，上面的 x64 免注册示例可以使用。x86 Go 进程不建议直接用 `syscall` 调用该入口。
