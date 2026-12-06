# mix2s ios

小米 MIX 2S / polaris 的 HakiOS iOS 16.5 日用源码归档，2026-12-06。

## 最新验收基线

本包以 **g71d** 为最新已验收日用基线：710 MHz GPU，保留 c7 七核调度、charge-mini3、中文输入及此前无线、存储、按键、亮度、RTC、截图录屏等修复来源。对应内核 SHA256 为 `43b490149e6b1b1e745b3e54404a47796d04734a70c7926299f5e9fb8e692d6a`，cache SHA256 为 `ac55b3eb6544621184d3634a92b11717f6df56a30e1d2495da6ca7b1b7a2cb8c`。这些是版本指纹，镜像不随源码包上传。

后续桌面 60 帧联合实验尚未通过体感验收，本归档不将 cg1d 或当前诊断 gp1a 当作日用版。没有对手机进行任何操作。

## 目录

- `receiver-hakios/`：无线整合使用的 HakiOS 接收工程、驱动、用户空间及构建源码。
- `donor-prepared-xnu/`：本地 donor prepared XNU 源码快照，保留代码与原版权；排除 BUILD、私有固件和测试目录。
- `donor-userland/src/`：donor 用户空间源码。
- `patch-recipes/`：日用功能的补丁 C/汇编、构建脚本与离线测试。历史候选保留为开发来源，不代表每个候选都可部署；最新 GPU 补丁入口为 `gpu710-20261206/build.py`，调度来源为 `cpu-scheduling-20261205/`，中文输入为 `keyboard-fix-20261205/`。
- `provenance/`：基线提交和本地已跟踪修改补丁。
- `installer-source/`：安装器源码；本次没有执行安装器或刷机操作。
- `DAILY-BASELINE.json`、`SOURCE-MANIFEST.json`：版本指纹、逐文件校验和隐私处理记录。

## 重建的实际限制

当前日用固件是“源码编译 + 后续指定地址的二进制补丁”的混合产物；原日用固件部分早期本地改动的完整源码未找到。本包收集现有源码和后续补丁构建方法，**不保证只靠一个 make 命令从零逐字节重建 g71d**。部分补丁脚本依赖指定 SHA256 的父内核或本地 SDK 路径，不能更换输入后直接套用；需按脚本断言和版本链逐项准备。不要把接收工程直接重新编译的结果称为已验收的最新日用内核。

构建工具链为 Linux/WSL、Clang/LLVM、XNU 8796.121.2 与 iPhoneOS 16.5 SDK。先阅读各工程构建脚本；`receiver-hakios/tools/mk-ath10k.sh` 按固定版本及哈希取得 ath10k/FreeBSD 依赖。SDK、苹果系统镜像及本机固件须自行准备。无线接入还要求原设备 UFS、内存、中断和引导适配。绝不要把地址固定的补丁用于其他机型。

## 隐私、许可证

不包含热点密码、发送者设备序列号/地址、NV/校准、分区备份、诊断日志、IPSW、系统根镜像、SDK 或芯片固件。脚本中的本机序列号与网络字面值已替换为示例；需由使用者配置自己的设备。排除项和替换文件见清单。

保留各文件与 `receiver-hakios/LICENSE*`、`licenses/` 的原许可。XNU 派生部分按 APSL，其他组件按各自许可；不将整个工程重标为单一许可证。上游：`https://github.com/oosexgang/hakios-xnu-kernel`、`https://github.com/youzjuzi/dipper-xnu`。
