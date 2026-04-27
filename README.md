# ReactorNet

ReactorNet 是一个参考 muduo 网络库设计思想、使用 C++11 实现的 Linux 高并发服务器项目。项目以 Reactor 模型为核心，从底层 Socket、epoll 事件分发、Buffer 缓冲区、定时器、EventLoop、线程池和连接管理开始封装，最终基于这些基础组件实现了 Echo Server 和一个轻量级 HTTP Server。

## 项目特点

- 仿照 muduo 的核心设计思路，实现一个回调驱动的 TCP Server 框架。
- 基于 Linux `epoll` 的 Reactor 事件驱动模型。
- 封装 `Socket`、`Channel`、`Poller`、`EventLoop`、`Connection`、`Acceptor`、`TcpServer` 等核心网络组件。
- 支持主从 Reactor：主 EventLoop 负责监听连接，从属 EventLoop 线程池负责处理连接 IO。
- 遵循 one loop per thread 思路，每个 IO 线程拥有独立的 EventLoop。
- 内置 `Buffer` 输入/输出缓冲区，支持按需扩容和读写偏移管理。
- 使用 `eventfd` 唤醒事件循环，支持跨线程投递任务。
- 使用 `timerfd` 和时间轮实现定时任务与非活跃连接自动释放。
- 提供连接建立、消息到达、连接关闭、任意事件等回调接口。
- 在 TCP 框架之上实现 Echo 服务和 HTTP 服务示例。
- HTTP 服务支持静态文件、GET/POST/PUT/DELETE 路由、URL 编解码、MIME 识别、长短连接处理。

## 目录结构

```text
.
├── source/
│   ├── server.hpp          # 仿 muduo 的 Reactor TCP 服务器核心组件
│   ├── echo/
│   │   ├── echo.hpp        # EchoServer 封装
│   │   ├── main.cc         # Echo Server 入口，监听 8500 端口
│   │   └── Makefile
│   └── http/
│       ├── http.hpp        # HTTP 请求解析、响应组织、路由和静态资源服务
│       ├── main.cc         # HTTP Server 入口，监听 8085 端口
│       ├── Makefile
│       └── wwwroot/        # HTTP 静态资源目录
├── test/                   # TCP 服务器、客户端和阶段性测试代码
├── example/                # any、bind、eventfd、timerfd、timewheel 等基础实验代码
└── image/                  # 架构图、模块关系图和压测说明图片
```

## 核心模块

整体结构参考 muduo 的分层方式：底层封装 fd 和事件，中间层负责 EventLoop 调度与线程模型，上层通过 TcpServer 暴露连接回调、消息回调和关闭回调。

### 基础网络层

- `Buffer`：管理输入/输出缓冲区，维护读写偏移，支持自动扩容。
- `Socket`：封装 socket 创建、绑定、监听、连接、收发、非阻塞和地址复用。
- `Channel`：保存一个 fd 关注的事件以及对应回调。
- `Poller`：封装 `epoll_create`、`epoll_ctl`、`epoll_wait`。
- `EventLoop`：事件循环，负责事件分发、任务队列、线程内执行和定时器管理。

### 定时与线程

- `TimerWheel`：基于 `timerfd` 的时间轮定时器，用于延迟任务和连接超时释放。
- `LoopThread`：在独立线程中运行一个 EventLoop，对应 one loop per thread 模型。
- `LoopThreadPool`：管理从属 EventLoop 线程池，并为新连接分配处理线程，实现主从 Reactor 的并发处理能力。

### 连接与服务器

- `Connection`：管理单条 TCP 连接的状态、读写缓冲区、上下文和生命周期。
- `Acceptor`：负责监听 socket 的可读事件并接收新连接。
- `TcpServer`：统一组织 Acceptor、主 EventLoop、线程池和连接表，对外提供 muduo 风格的回调式 TCP 服务接口。

## 与 muduo 设计的对应关系

| ReactorNet 组件 | muduo 中的相似角色 | 作用 |
| --- | --- | --- |
| `EventLoop` | `muduo::net::EventLoop` | 事件循环、任务队列、定时器管理 |
| `Channel` | `muduo::net::Channel` | fd 与事件回调的绑定 |
| `Poller` | `muduo::net::Poller/EPollPoller` | IO 多路复用封装 |
| `Acceptor` | `muduo::net::Acceptor` | 监听并接收新连接 |
| `Connection` | `muduo::net::TcpConnection` | 管理单条连接及其收发缓冲区 |
| `TcpServer` | `muduo::net::TcpServer` | 服务器入口，管理连接和线程池 |
| `LoopThreadPool` | `muduo::net::EventLoopThreadPool` | 分配 IO 线程，支撑并发连接处理 |

### 应用示例

- `EchoServer`：收到客户端数据后原样返回，并关闭连接。
- `HttpServer`：解析 HTTP 请求，支持路由处理和静态资源访问。

## 环境要求

该项目依赖 Linux 网络编程接口，建议在 Linux 环境编译运行：

- Linux
- g++，支持 C++11
- pthread
- 系统头文件支持 `epoll`、`eventfd`、`timerfd`

## 编译与运行

### Echo Server

```bash
cd source/echo
make
./main
```

Echo Server 默认监听 `8500` 端口。

可以使用 `test/tcp_cli.cc` 中的客户端示例，或使用 `nc` 测试：

```bash
nc 127.0.0.1 8500
```

### HTTP Server

```bash
cd source/http
make
./main
```

HTTP Server 默认监听 `8085` 端口，静态资源根目录为 `source/http/wwwroot/`。

浏览器访问：

```text
http://127.0.0.1:8085/
```

也可以使用 curl 测试功能路由：

```bash
curl http://127.0.0.1:8085/hello?name=reactor
curl -X POST http://127.0.0.1:8085/login -d "user=demo&password=123456"
curl -X PUT http://127.0.0.1:8085/1234.txt -d "hello reactor"
curl -X DELETE http://127.0.0.1:8085/1234.txt
```

## HTTP 示例路由

`source/http/main.cc` 中注册了以下示例路由：

| 方法 | 路径 | 行为 |
| --- | --- | --- |
| `GET` | `/hello` | 返回解析后的请求信息 |
| `POST` | `/login` | 返回解析后的请求信息 |
| `PUT` | `/1234.txt` | 将请求 body 写入静态资源目录下的 `1234.txt` |
| `DELETE` | `/1234.txt` | 返回解析后的请求信息 |

如果请求路径匹配 `wwwroot` 下的普通文件，HTTP Server 会优先按静态资源处理，并根据文件后缀设置 `Content-Type`。

## 使用 TcpServer 编写服务

可以直接基于 `TcpServer` 注册回调来实现自己的 TCP 协议：

```cpp
#include "server.hpp"

int main() {
    TcpServer server(8500);
    server.SetThreadCount(2);
    server.EnableInactiveRelease(10);

    server.SetConnectedCallback([](const PtrConnection &conn) {
        DBG_LOG("new connection: %p", conn.get());
    });

    server.SetMessageCallback([](const PtrConnection &conn, Buffer *buf) {
        conn->Send(buf->ReadPosition(), buf->ReadAbleSize());
        buf->MoveReadOffset(buf->ReadAbleSize());
    });

    server.SetClosedCallback([](const PtrConnection &conn) {
        DBG_LOG("connection closed: %p", conn.get());
    });

    server.Start();
    return 0;
}
```

## 学习建议

建议按下面的顺序阅读源码：

1. `example/`：先理解 `eventfd`、`timerfd`、`bind`、`any`、时间轮等基础实验。
2. `source/server.hpp`：阅读 Buffer、Socket、Channel、Poller、EventLoop。
3. `source/server.hpp`：继续阅读 TimerWheel、LoopThreadPool、Connection、Acceptor、TcpServer。
4. `source/echo/`：理解如何基于 TcpServer 写一个简单业务服务。
5. `source/http/`：理解如何在 TCP 框架上实现 HTTP 协议解析、路由和静态资源服务。

如果已经读过 muduo，可以重点对照 `EventLoop`、`Channel`、`TcpServer`、`Connection` 和 `LoopThreadPool` 这几类，观察它们如何共同组成“主线程 accept，新连接分发到 IO 线程，业务通过回调处理”的高并发网络服务框架。

## 注意事项

- 当前项目主要用于学习和实验，不建议直接作为生产服务器使用。
- 项目参考 muduo 的核心思想，但不是 muduo 的完整复刻，部分接口、异常处理和工程化能力做了简化。
- 代码依赖 Linux 专有 API，无法在原生 Windows 环境直接编译。
- 仓库中包含了一些已经编译出的可执行文件，实际开发时可以按需清理或加入 `.gitignore`。
- HTTP 解析器实现只覆盖了常见请求场景，复杂 HTTP 特性仍需补充。
