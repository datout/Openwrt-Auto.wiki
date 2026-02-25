# Openwrt-Auto（使用 Wiki）

这是一个基于 GitHub Actions 的 OpenWrt 云编译工程：  
支持多源码（Lede / Immortalwrt / Official / Xwrt / Lienol / Mt798x 等）、可选 SSH 远程 `make menuconfig`、可通过 `seed` 与 `diy-part.sh` 实现固件定制，并可自动上传/发布固件。

---

## 快速入口

- **第一次使用：看《快速开始》**
- 想改 IP / 主题 / 分区 / 插件：看《自定义固件》
- 想搞懂为什么要先跑“源码工作流”再编译：看《工作流与触发机制》
- 编译异常 / 缓存问题：看《常见问题》

---

## 目录结构（你最常改的地方）

- `.github/workflows/`
  - `Lede.yml / Immortalwrt.yml / ...`：**选择源码+可选 SSH 配置**（启动入口）
  - `compile.yml`：**真正的编译主流程**
  - `packaging.yml`：**打包 armsr_rootfs_tar_gz 等**
  - `institution.yml`：**创建 build 模板目录**
- `build/<源码名>/`
  - `seed/`：seed 配置（OpenWrt 的 `.config`）
  - `diy-part.sh`：常用开关/变量（IP、主题、分区、旁路由等）
  - `diy/`：按“源码路径”覆盖文件（用于替换源码文件）
  - `files/`：按“固件内路径”覆盖文件（用于替换固件里的配置）
  - `patches/`：补丁
  - `relevance/`：工作流运行时写入的临时变量与触发文件

---

## 编译的基本思路（两段式）

1) 你先运行某个源码工作流（比如 `Lede.yml`）  
   - 选择分支、seed、是否 SSH
   - 如需要：SSH 进去 `make menuconfig`
   - 然后由工作流“触发编译”（会写入 `build/<源码>/relevance/start`）

2) `compile.yml` 被触发后开始真正编译、打包、上传/发布

> 这套设计是为了：SSH 连接 `menuconfig` 不直接跑完整编译，避免 GitHub 中断长时间交互任务。