# HashCake v0.1.34

本版本同时提供 Linux AMD64 与 Windows AMD64。

## 更新内容

- **修复新签发 CakeBox 令牌未能自动同步新增代理端口**：
  - 后台默认签发（不限定固定端口白名单）的 CakeBox 令牌不再固化签发瞬间的端口列表，改为动态跟随中心端当前启用的代理端口同步；后续在 HashCake 新增或调整代理端口后，已连接的 CakeBox 会即时收到端口更新并自动生效。
  - 若签发令牌时显式指定了特定端口列表，仍按白名单精准限制允许接入的端口。
- **修复「同步到 CakeBox 的端口」全选后无法恢复自动跟随新增端口**：
  - 当在后台将所有已启用端口重新全选并保存时，自动清除固定子集过滤，恢复「自动同步全部启用端口」模式，后续新增端口会自动推送到 CakeBox。
- **隧道同步与热重载稳定性加固**：
  - 服务端在接收矿机新建流与断线续传请求时同步校验最新动态端口授权，防止移除端口后仍被复用。
  - 修复热重载及隧道配置同步路径中伪装指纹与站点标识被误清空的问题，保障隧道状态平滑延续。

**配套升级建议**

- 推荐与 [CakeBox v0.1.19](https://github.com/hashultra/cakebox/releases/tag/v0.1.19) 配套使用以获得完整的无中断端口动态热增删体验；对于此前使用旧版本签发并已固化端口白名单的存量令牌，升级服务端后重新签发并在 CakeBox 后台单节点热替换即可恢复动态端口同步。

## 文件

- hashcake-0.1.34-linux-amd64：HashCake 服务端 linux-amd64 可执行文件，已内嵌 Web 管理后台。
- hashcake-0.1.34-windows.exe：HashCake 服务端 Windows x64 程序，已内嵌 Web 管理后台。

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
