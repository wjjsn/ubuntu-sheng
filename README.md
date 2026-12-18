# ubuntu-sheng → Arch Linux ARM 分支

[![Validate](https://github.com/wjjsn/ubuntu-sheng/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/wjjsn/ubuntu-sheng/actions/workflows/validate.yml)
[![Build RootFS](https://github.com/wjjsn/ubuntu-sheng/actions/workflows/rootfs.yml/badge.svg?branch=main)](https://github.com/wjjsn/ubuntu-sheng/actions/workflows/rootfs.yml)

用 **GitHub Actions** 为**小米平板 6S Pro（sheng / 高通 SM8550）**构建 **Arch Linux ARM（aarch64）** 的
`rootfs.img` 与 `boot.img`，产物可直接用 `fastboot` 刷入设备。

本仓库是 [code002-2/ubuntu-sheng](https://github.com/code002-2/ubuntu-sheng) 的 fork，
已从「debootstrap 装 Ubuntu」整体改为「解包 Arch Linux ARM tarball + pacman」：
设备功能包不再是 `.deb`，而是全部由本仓库用 `makepkg` 构建的原生 pacman 包。

## 与 Ubuntu 版的对应关系

| 环节 | ubuntu-sheng（上游） | 本仓库 |
|---|---|---|
| 底包 | `ubuntu-base` tarball / `mmdebstrap` | `ArchLinuxARM-aarch64-latest.tar.gz`（滚动） |
| 包管理 | `apt` + 本地 `.deb` 载荷 | `pacman` + 本地 `*.pkg.tar.zst` |
| 设备功能包 | `firmware-xiaomi-sheng/DEBIAN` 等包骨架 | `packages/*/PKGBUILD`（makepkg） |
| 内核（prebuilt） | 下载上游 `linux-xiaomi-sheng*.deb` 直接解包 | 下载同一份 deb，用 `packages/_shared/deb2pkg.sh` 重打包成 pacman 包 |
| snap | 强制禁用（`15-nosnap.sh`） | Arch 无 snap，该步骤已删除 |
| 镜像根分区 | ext4 + 收缩 | 同（ext4 + `e2fsck` / `resize2fs -M`） |

## 参数说明

| 参数 | 默认值 | 说明 |
|---|---|---|
| **桌面环境** | `KDE Plasma` | `GNOME` / `server`（无图形界面） |
| **plasma_mobile** | `false` | 勾选后用 `plasma-mobile` 替代 `plasma-desktop` |
| **browser** | `firefox` | `none` 则不安装（Arch 官方仓库的 firefox 是普通包，不是 snap 过渡包） |
| **autologin** | `true` | 自动登录（GNOME → `/etc/gdm/custom.conf`；KDE → `/etc/sddm.conf.d/autologin.conf`） |
| **username / hostname** | `username` / `xiaomi-sheng` | 用户加入 `wheel` 组，并写 `/etc/sudoers.d/10-wheel` |
| **password** | *(空)* | 镜像密码（普通用户与 `root` 同密码）。优先用本输入项；留空则用仓库 Secret `ROOTFS_PASSWORD`；都为空时为 `password`。输入项会 `::add-mask::` 打码，但**值仍显示在该次运行的输入摘要里**，介意请改用 Secret |
| **language** | `None (C.UTF-8)` | 10 种可选；写 `/etc/locale.conf`（Arch 无 `/etc/default/locale`） |
| **boot_mode** | `dual (linux)` | `single (userdata)` / `dual (linux)` / `custom` |
| **custom_partition** | *(空)* | 仅 `boot_mode=custom` 需要，且必须搭配 `kernel_source=custom_build` |
| **quiet_boot** | `true` | 安装 Plymouth 并选用 `*_plymouth.img`；`server` 模式下自动忽略 |
| **kernel_source** | `prebuilt` | `prebuilt` = 取 ianchb 内核 deb 并**重打包成 pacman 包**；`custom_build` = 自行编译后打包 |
| **kernel_release** | `7.2.6` | `prebuilt` 取哪个 release（留空则取最新；固定版本便于复现），boot 镜像与内核 deb 同源 |
| **kernel_repo / kernel_branch / kernel_config** | `ianchb/sm8550-mainline` / `sheng-7.2.6` / `sm8550.config` | 仅 `custom_build` 使用；仓库内 `sm8550.config` 与上游同名 release 同步（当前 = 7.2.6） |
| **firmware_repo / firmware_branch** | `ianchb/sheng-firmware` / `master` | 设备固件来源（构建时打成 tar.zst 供 makepkg 离线使用） |
| **rootfs_size** | `10G` | 镜像初始大小；构建后收缩，首启由 `x-systemd.growfs` 扩到分区实际大小 |
| **shrink_image** | `true` | 构建后 `e2fsck -fy` + `resize2fs -M` 收缩镜像 |
| **upload_artifacts** | `true` | 设为 `false` 只验证流程、不产出 Artifact |

## 构建流程（简述）

1. `_packages.yml`：用 `scripts/host/20-alarm-chroot.sh` 在 runner 上准备一个原生
   aarch64 ALARM 构建 chroot（runner 是 `ubuntu-24.04-arm`，因此**不需要 qemu-user-static**），
   再用 `scripts/host/21-build-pkg.sh` 以非 root 用户 `builder` 执行 `makepkg`，
   产出内核 / fastrpc / libssc / iio-sensor-proxy / sheng-sensors / sheng-devauth /
   alsa / firmware / `xiaomi-*` / libfprint / fprintd 全部 pacman 包。
2. `rootfs.yml`：建 `rootfs.img` → 解包 ALARM tarball → 写镜像源 + `pacman-key` →
   chroot 内装 base / 桌面 / 浏览器 / 设备包 → 配置系统 → 校验 → 收缩 → 上传产物。
3. `boot.img` 由上游 release 下载（prebuilt）或本地编译（custom_build），
   两条路径都会补 `rootwait`（缺它时 `root=PARTLABEL=…` 会因设备枚举时序竞态而黑屏）。

## 本地复现（可选）

```bash
# 构建单个包（需要 root：要在 chroot 里 makepkg）
sudo scripts/host/20-alarm-chroot.sh
sudo scripts/host/21-build-pkg.sh alsa-xiaomi-sheng
```

## 许可与第三方组件

本仓库是构建脚本与 PKGBUILD 集合，自身不声明开源许可证（上游 `debian-sheng` / `ubuntu-sheng` 亦未声明）。
仓库内包含的第三方内容如下，版权归各自权利人：

| 内容 | 来源 | 许可 |
|---|---|---|
| `mkbootimg` | AOSP `system/tools/mkbootimg` | Apache-2.0 |
| `sm8550.config` | [ianchb/sm8550-mainline](https://github.com/ianchb/sm8550-mainline) | GPL-2.0（Linux 内核配置） |
| `patches/`（`adsprpcd-sensorspd.service`、`wait_for_qmi_service.patch`） | 上游 `debian-sheng` 及其各自上游 | 随各上游仓库 |
| `packages/*/payload/`（UCM2 配置、`sheng-devauth` unit、SSC 传感器注册表） | 上游 `alsa-xiaomi-sheng` / `sheng-devauth` / `sheng-sensors` 包 | 随上游 |
| 构建期下载的内核源码/deb、`xiaomi-*` deb、设备固件 | 各自的 GitHub release / 仓库 | 见各 `PKGBUILD` 的 `license=` |

`firmware-xiaomi-sheng` 在本仓库内只有 PKGBUILD，**固件二进制在构建时从上游 `sheng-firmware`
下载**，本仓库不重新分发；这些固件版权归高通 / 小米等各自权利人，仅用于在自有设备上运行 Linux。

## 致谢

- **[code002-2](https://github.com/code002-2)** — `ubuntu-sheng` 与本仓库 Arch 化改造所参照的 `archlinux-sheng`
- **map220v** — TWRP、主线内核移植与大量设备适配
- **alghiffaryfa19** — 上游原始构建脚本
- **ianchb** — [debian-sheng](https://github.com/ianchb/debian-sheng) 与 `xiaomi-*` 设备功能包
- **Dylan Van Assche** — `libssc` 与 `iio-sensor-proxy` 的 SSC 后端