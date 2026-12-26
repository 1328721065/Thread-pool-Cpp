<h1 align="center">C++ 线程池</h1>

<p align="center"><strong>Thread Pool</strong>　·　C++ 实践 03 / 04</p>

<p align="center">
  <img alt="C++17" src="https://img.shields.io/badge/C%2B%2B17-2467A8?style=flat">
  <img alt="std::thread" src="https://img.shields.io/badge/std%3A%3Athread-44648C?style=flat">
  <img alt="Task Queue" src="https://img.shields.io/badge/Task%20Queue-067E7C?style=flat">
  <img alt="Result" src="https://img.shields.io/badge/Result-6855AA?style=flat">
</p>

同一批任务，什么时候需要新开线程，什么时候应该让多出来的线程退出？这个线程池提供固定和动态扩容两种模式。任务提交后，调用方拿到一个 `Result`，可以先继续提交任务，再读取结果。

## 任务和结果走不同的路径

```mermaid
flowchart TB
    A(["sumbit_task<br/>提交任务"]) --> B["有界任务队列"]
    A -.-> D["缓存模式<br/>按需扩容"]
    A --> F["Result<br/>返回结果句柄"]
    B --> C["工作线程<br/>取出并执行任务"]
    D -.-> C
    F --> R["调用 get<br/>等待结果"]
    C -->|"写入并通知"| E["SharedState<br/>共享状态"]
    R -->|"就绪后读取"| E
    class A,F,R ingress
    class B,E core
    class C aux
    class D store
    classDef ingress fill:#E7F1FF,stroke:#669DE1,color:#103F76,stroke-width:1.4px
    classDef core fill:#E5F7F6,stroke:#42A6A4,color:#075554,stroke-width:1.4px
    classDef aux fill:#F0EDFF,stroke:#9685D9,color:#49398D,stroke-width:1.4px
    classDef store fill:#FFF1DD,stroke:#DE9B54,color:#803F0B,stroke-width:1.4px
```

[提交接口](threadpool.h) 把函数和参数绑定成可执行任务，放进有界队列。工作线程在锁内取出任务，释放队列锁后再调用用户函数。任务和调用方各持有一份 `Result`，两者指向同一个 `SharedState`。

| 行为 | 固定模式 `mode_fixed` | 缓存模式 `mode_cached` |
| --- | --- | --- |
| 何时使用 | 线程池的默认模式 | [示例程序](main.cpp) 显式选择 |
| 启动时 | 默认 4 个线程 | 默认 4 个线程 |
| 任务积压 | 排队等待空闲线程 | 排队任务多于空闲线程且未达上限时，尝试增开线程，默认上限 20 |
| 持续空闲 | 保持初始规模 | 空闲等待超时 60 秒后，超过初始规模的线程可退出 |

## 编译与运行

需要支持 C++17 和多线程的编译器。在仓库根目录运行以下命令。

```bash
g++ -std=c++17 -pthread main.cpp threadpool.cpp -o pool-demo
./pool-demo
```

使用 Windows 的 MSYS2 UCRT64 工具链时，也可以在 PowerShell 中执行相同的编译命令，然后运行 `.\pool-demo.exe`。

### 如何读输出

`heavy_task(i)` 等待约 10 毫秒后返回 `i × i`。示例一次提交 2,000 个任务，按提交顺序读取结果。下面是一次 Windows 本地运行中摘出的两行。

```text
处理总任务数: 2000
前5个任务结果校验: 0 1 4 9 16
```

**打印结果后，主线程还会停留 65 秒。** 这段时间留给工作线程触发空闲超时，方便观察退出日志。多个线程会同时写终端，日志行可能交错。

## 最小调用示例

把以下内容保存为单独的示例源文件，与 `threadpool.cpp` 一起编译即可。仓库中的提交函数拼写为 `sumbit_task`。

```cpp
#include "threadpool.h"
#include <iostream>

int main() {
    Threadpool pool;
    pool.set_mode(poolmode::mode_cached);
    pool.start();
    auto result = pool.sumbit_task([](int x) { return x * x; }, 7);
    std::cout << result.get<int>() << '\n';
}
```

- **配置顺序**　在 `start()` 前设置模式、线程数和队列上限。要设置动态扩容上限，请先切到缓存模式。
- **结果类型**　`get<T>()` 的类型需要与任务实际返回值一致。可从 [Any、Result 与任务封装](threadpool.h) 追踪一次返回值的传递过程。

## 需要继续处理的边界

[队列容量](threadpool.cpp) 默认为 1,024。队列满时，提交方最多等待一秒。等待超时或线程池未运行时，当前接口仍会返回一个没有就绪值的 `Result`，继续调用 `get()` 可能一直等待。后续可为提交失败增加明确的错误状态，并分别测试队列满和停止后提交两种情况。

---

[温成昊](https://github.com/1328721065)　/　[集群聊天](https://github.com/1328721065/Clustered-Chat-Server) · [网络库](https://github.com/1328721065/Muduo-Network-Library) · **线程池** · [连接池](https://github.com/1328721065/Data-connection-pool)
