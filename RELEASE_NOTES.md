# HashCake v0.1.29

本版本同时提供 Linux AMD64 与 Windows AMD64。

## 更新内容

- **后台拒绝率统计优化与「本地拦截」独立展示**：
  - 矿机在难度切换或短时重连期间提交的过期或目标不匹配份额，在被 HashCake 本地直接拦截（未转发至上游矿池）后，不再计入后台端口与矿机的拒绝率统计，使后台拒绝率准确反映矿池真实拒绝表现，避免误报。
  - Web 后台的端口概览、矿机列表与矿机详情新增「本地拦截」独立计数与说明，方便运维分别排查矿机本地状态与上游矿池拒绝原因。
- **难度切换、主池重连与多币种运行稳定性提升**：
  - 优化难度更新、上游断开与重订阅时的下发顺序，避免切换瞬间连续下发冲突难度导致 `high-hash` / `Difficulty too low` 集中拒绝。
  - 修复主矿池重连时可能误覆盖独立抽水通道会话状态的问题，改善 `Antminer S19k Pro` 等机型在多目标/独立抽水端口下的稳定性。
  - 为 SHA256d（BTC / BCH / BSV）主任务增加带冷却保护的难度重申与干净任务刷新机制，在不断开矿机连接的前提下快速恢复因难度不同步导致的连续拒绝。
  - 优化 KAS 跨池难度收紧时的任务刷新与熔断去重逻辑，避免并发提交误触发熔断保护。
- **常规空闲重连日志降噪**：
  - 将长期空闲备用通道因上游常规回收产生的重连日志调整为常规信息级别，减少运行日志与告警干扰。

## 文件

- hashcake-0.1.29-linux-amd64：HashCake 服务端 linux-amd64 可执行文件，已内嵌 Web 管理后台。
- hashcake-0.1.29-windows.exe：HashCake 服务端 Windows x64 程序，已内嵌 Web 管理后台。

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
