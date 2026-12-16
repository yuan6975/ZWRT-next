# ZWRT-my

基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的 `next` 分支，使用 GitHub Actions 自动编译并发布 STAR SG350H（ZTE ZX279133）ImmortalWrt/ZWRT 固件的个人构建仓库。

> 本仓库只保存编译配置与工作流，不存放源码和固件源码之外的文件；源码每次编译时从 `fxfall/ZWRT` 的 `next` 分支实时拉取。

## 目录结构

```text
.
├── .github/workflows/build-zwrt.yml   # 自动编译、校验并发布 Release 的工作流
└── configs/my.config                  # 机型、编译缓存与软件包配置
```

## 工作流功能

- 每次编译自动克隆最新 `fxfall/ZWRT` `next` 分支
- 启用 `ccache` + `dl` 缓存加速，提高二次编译速度
- 自动添加第三方软件包 `luci-app-socat`（来自 `Hotinosin/luci-app-socat`）
- 检查附加包是否真正进入 `.config`，缺失时输出 warning
- 编译后执行固件 DTB 自检，并发布到 GitHub Releases
- 手动触发时可选解锁 `boot + others` 分区以及加入 `uboot-envtools`

## 当前固件配置

- 平台：`CONFIG_TARGET_zte=y`
- 子平台：`CONFIG_TARGET_zte_zx279133=y`
- 机型：`CONFIG_TARGET_zte_zx279133_DEVICE_star_sg350h=y`
- 编译加速：`CONFIG_DEVEL=y`、`CONFIG_CCACHE=y`

默认软件包：

- `luci-app-ddns`、`ddns-scripts`、`bind-host`
- `luci-app-zte-iptv`
- `luci-app-socat`（第三方克隆）
- `luci-app-upnp`
- `luci-app-zte-sqm`
- `openssh-sftp-server`
- `curl`、`wget-ssl`、`htop`
- `luci-app-prism`

如需增减软件包，直接编辑 `configs/my.config` 后提交即可。`push` 到 `main` 分支且修改 `configs/**` 或工作流文件时会自动触发编译，也可以在 Actions 页面手动触发。

## 触发编译

1. 打开仓库的 **Actions** 页面
2. 选择 **Build ZWRT Firmware**
3. 点击 **Run workflow**，按需设置参数后开始编译
4. 编译完成后在仓库 **Releases** 页面下载固件与校验文件

### 手动触发选项

| 选项 | 默认值 | 说明 |
| --- | --- | --- |
| `config_file` | `configs/my.config` | 使用的配置文件路径 |
| `enable_ccache` | 开启 | 启用 ccache + dl 缓存加速 |
| `add_extra_packages` | 开启 | 添加 socat 等第三方/附加软件包 |
| `all_kmods` | 关闭 | 同时编译全部 kmod 模块并打包；部分情况下可能编译报错，默认关闭 |
| `unlock_others` | 关闭 | 解锁 `boot + others` 分区，首次安装 bootweb 时使用 |
| `add_envtools` | 关闭 | 加入 `uboot-envtools`，使 `fw_setenv` 可用 |

### 自动编译与手动编译的区别

- **push 自动编译**：始终按日常版编译，添加第三方软件包，但**不会**解锁分区，也**不会**加入 `uboot-envtools`、预置 `fw_env.config`
- **手动编译**：只有手动勾选 `unlock_others` 或 `add_envtools` 时，才会执行对应的分区解锁、预置 `fw_env.config` 或加入 `uboot-envtools`

## 分区解锁说明

`unlock_others` 会修改：

```text
target/linux/zte/files/arch/arm64/boot/dts/zte/zx279133-star-sg350h.dts
```

只移除 `boot` 与 `others` 分区的只读标记，保留 `parameter tags`、`GN25L95_datas` 等校准分区只读。解锁后 Release tag 会带 `-unlocked` 后缀，避免覆盖普通版本。

> **警告**：解锁分区、刷写 bootweb、执行 `fw_setenv` 均有变砖风险。请务必提前备份原厂固件与校准数据，确认操作步骤后再刷机。校准区一旦损坏通常无法恢复。

## 首次安装 bootweb 的建议流程

1. 在 Actions 中手动触发编译，勾选 `unlock_others` 和 `add_envtools`
2. 下载带 `-unlocked` 后缀的固件并刷入
3. 完成 bootweb 安装后，再刷回普通版固件（不勾选解锁相关选项）

## 说明

- 固件发布后可在 Release 页面查看源码 commit、配置、附加包和分区解锁状态
- `kmod` 模块与本次编译内核强绑定，如需在线安装内核模块，请使用同一次构建生成的软件包
- 刷机有风险，请自行确认机型与固件匹配后再操作
