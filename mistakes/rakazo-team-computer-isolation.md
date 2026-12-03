# Rakazo Team Computer 隔离判断错误

## 错误

在初步源码调研中，将 Rakazo 的本地 Docker 模式概括成“每个 Bot 一个独立 Computer 容器和网络”，并据此判断不同 Bot 的登录与文件环境天然隔离。

## 原因

只读取了自托管和 Docker supervisor 文档，没有继续读取 `docs/computer-runtime.md` 中 Team Computer 与 Private Computer 的语义。把“per-computer network”误读成“per-bot computer”。

## 正确结论

- 每个 Space 默认一台 Team Computer。
- Team Bot 有独立 X display、Chrome 进程和持久浏览器 Profile，因此 Cookie/历史按 Bot 分开。
- Team Bot 仍共享容器、OS 用户、Shell/X11、Workspace 和已安装工具；Bot 目录与 Profile 不是安全边界。
- 需要互不信任工作负载或真实凭据隔离时，必须使用 Private Computer。
- `restricted egress` 只阻止宿主机、私网和云 metadata，不阻止公网外发。

## 防复发

分析“每 Agent/Bot 隔离”时，分别核验：调度单元、容器/VM边界、OS用户、文件系统、浏览器Profile、网络和凭据授权；不能从独立目录、Profile、屏幕或网络名称推导安全隔离。

固定证据：
- https://github.com/elie222/rakazo/blob/70459759bdf4d4584d3084d72b68929131bb2760/docs/computer-runtime.md#L38-L59
