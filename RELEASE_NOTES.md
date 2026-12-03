# HashCake v0.1.27

本版本同时提供 Linux AMD64 与 Windows AMD64。

## 更新内容

- **多币种拒绝率与有效算力优化（BTC / BCH / LTC / ZEC / KAS）**：
  - 强化多上游线路状态隔离，备用线路空闲重连或已切换线路的迟到尾部回执不再打断正在稳定工作的任务流，显著减少无谓切换与 KAS 等高频币种的任务抖动。
  - 优化 SHA256d（BTC / BCH）任务缓存按线路与会话精细过期策略，区分矿池真实换块与本地切换/难度调整，避免正常矿机在途份额被误判丢弃。
  - 增加 BTC / BCH / LTC 难度收紧重发场景的同模板重复提交去重保护，避免向矿池发送重复解，并防止单机重提误触发整端口熔断保护。
  - 针对 ZEC（Equihash）出块节奏延长非换块刷新的尾部保护窗口，并完善 LTC（Scrypt）已求解在途份额的提交承接，进一步挽回有效算力。
- **ETC 连接稳定性与日志降噪**：
  - 调优 ETC（Etchash）常规短块陈旧份额的重连阈值（保留异常卡死自愈保护），减少健康矿机不必要的断线重连。
  - 精简上游例行握手与空闲待命重连日志输出级别，大幅降低长期运行的日志磁盘占用，同时完整保留故障告警。

## 文件

- hashcake-0.1.27-linux-amd64：HashCake 服务端 linux-amd64 可执行文件，已内嵌 Web 管理后台。
- hashcake-0.1.27-windows.exe：HashCake 服务端 Windows x64 程序，已内嵌 Web 管理后台。

Release 资产只包含二进制文件。安装脚本位于仓库根目录 `install.sh`。

## 安装

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/hashultra/hashcake/main/install.sh)
```

首次安装会随机生成 Web 后台端口和安全访问路径，并默认开启自签 HTTPS。

首次登录令牌有效 10 分钟，只用于创建首个管理员账号；账号创建成功后立即失效，之后使用账号与密码登录。

国内服务器可使用下面的通用管理入口。该命令不绑定当前已安装版本；选择安装或更新时，安装器会自动查找官方最新稳定版，并根据 SHA256SUMS 校验下载文件：

```bash
HASHCAKE_RELEASE_MIRROR_BASE=https://cdn.jsdmirror.com/gh/hashultra/hashcake@main bash <(curl -fsSL https://cdn.jsdmirror.com/gh/hashultra/hashcake@b249a26199a0eb9a54d5729df4ebfe321d198afd/install.sh)
```

## 安装器可靠性

- 官方二进制下载会强制核对 `SHA256SUMS`，并在执行前检查实际版本与运行兼容性。
- 首次安装或更新失败会恢复旧二进制、服务文件、配置元数据和防火墙状态，避免留下半安装状态。
- 默认配置位于 `/opt/hashcake/config/hashcake.yaml`；旧路径会在更新时安全迁移。

## 配套项目

- CakeBox：https://github.com/hashultra/cakebox
