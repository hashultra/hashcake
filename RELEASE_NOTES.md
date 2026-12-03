# HashCake v0.1.28

本版本同时提供 Linux AMD64 与 Windows AMD64。

## 更新内容

- **CakeBox 伪装站点自动实测筛选与自检门禁**：
  - 首次启用或更换伪装站点时，HashCake 会在本机自动执行真实 REALITY 握手自检，直接筛选并推荐 3 个当前网络实测可用且延迟最低的伪装站点（自动剔除证书链超过 8KB 限制等无法完成握手的节点，避免矿场 CakeBox 一直卡在「等待握手完成」）。
  - 自定义伪装域名与首次启用均强制通过 REALITY 握手自检后方可确认，防止无效伪装配置落盘。
- **在线更换伪装站点与平滑协调推送**：
  - Web 后台「CakeBox 隧道」页新增「更换伪装站点」入口，更换前明确提示断链重连风险并要求二次确认（建议非故障请勿随意更换）。
  - 切换时采用先推送后切换策略：先通过原有隧道向在线矿场 CakeBox 推送新伪装站配置，再热重启隧道入口并自动刷新已签发令牌缓存，减少运维切换成本（搭配 CakeBox v0.1.13 可将推送的新伪装站持久化落盘，重启后不回退）。
- **CakeBox 配置页面全面简化与错误提示完善**：
  - 重构桌面端与移动端 CakeBox 隧道页面：新增清晰三步引导条与 4 项核心健康指标，折叠低频运维选项，并为所有查询、自检、启用、更换与多机配置补齐持久化内联错误提示及前缀校验。

## 文件

- hashcake-0.1.28-linux-amd64：HashCake 服务端 linux-amd64 可执行文件，已内嵌 Web 管理后台。
- hashcake-0.1.28-windows.exe：HashCake 服务端 Windows x64 程序，已内嵌 Web 管理后台。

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
