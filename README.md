# Klipper 断电续打（PLR）

**适用于标准 Klipper 的断电续打（PLR）插件：断电或关机后保存可恢复状态，重启后从 G 代码断点继续打印。**

[![GitHub stars](https://img.shields.io/github/stars/zhangbo010/klipper-power-loss-resume?style=social)](https://github.com/zhangbo010/klipper-power-loss-resume/stargazers)
[![License: GPLv3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![GitHub last commit](https://img.shields.io/github/last-commit/zhangbo010/klipper-power-loss-resume)](https://github.com/zhangbo010/klipper-power-loss-resume/commits)

<p align="center">
  <a href="docs/SKILL.md">技术说明（SKILL）</a> ·
  <a href="docs/nginx-generic/README.md">通用 nginx 双 UI</a> ·
  <a href="docs/nginx-flyos/TROUBLESHOOTING.md">网页端排障</a>
</p>

---

## 功能概览

- **断电续打**：在断电、关机键、Klipper shutdown 与部分异常路径下保存可恢复状态，重启后从 G 代码断点位置继续打印。
- **标准 Klipper 适配**：适用于通过 KIAUH、官方脚本或各发行版安装的标准 Klipper，**不需要 FlyOS**。
- **一键交互安装**：`bash install.sh` 自动执行 `ensure-psutil`、确认路径、安装 Klipper 插件，并可选择 KlipperScreen 与 Mainsail / Fluidd。
- **自带弹窗前端**：仓库包含 `web/mainsail`、`web/fluidd` 定制静态资源与 KlipperScreen 相关补丁。
- **双 UI 同机切换**：`/m/` 与 `/f/` 用「两个独立 UI 后端端口 + 80 路径分流」实现，`install/install-nginx-dual-ui.sh` 可为常见 Klipper 主机生成配置。
- **离线 psutil wheel**：`vendor/psutil` 提供 Linux x86_64 / aarch64 的离线 wheel，`install/ensure-psutil.sh` 优先离线安装。
- **Moonraker 无需补丁**：通过 `list_endpoints` 动态注册 `power_loss_resume` 的 webhooks。
- **排障资料齐备**：`install/diagnose-web-ui.sh`、`docs/nginx-flyos/TROUBLESHOOTING.md` 与 `docs/SKILL.md`。

---

## 支持状态

当前版本：**1.1.0**（见 [VERSION](VERSION)；仓库暂无 GitHub Release）。

| 形态 | 状态 | 说明 |
|---|---|---|
| 标准 Klipper（KIAUH / 官方脚本 / 发行版） | 支持 | 不需要 FlyOS；打印机主机需已安装 Klipper（含 `klippy/extras`） |
| Moonraker | 无需补丁 | 通过 `list_endpoints` 动态注册 webhooks |
| Mainsail / Fluidd | 需定制前端 | 仓库含 `web/mainsail`、`web/fluidd`；部署后用 Ctrl+F5 强刷缓存 |
| KlipperScreen | 可选 | 仓库含 `klipperscreen/` 相关补丁；交互安装可选 |
| psutil 离线 wheel | 支持 Linux x86_64 / aarch64 | `vendor/psutil/*.whl`；`ensure-psutil.sh` 优先离线安装 |
| nginx 双 UI | 支持 | `install/install-nginx-dual-ui.sh`，`/m/` 与 `/f/` 同机切换 |

> 依据原 README 与 `docs/SKILL.md` 所述，未独立复核。

---

## 快速开始

前提：打印机主机上已安装 Klipper（常见目录 `~/klipper`，含 `klippy/extras`）；建议使用 Moonraker 时的默认 `printer_data/config`（脚本会尝试自动探测）。

```bash
git clone https://github.com/zhangbo010/klipper-power-loss-resume.git
cd klipper-power-loss-resume
bash install.sh
# 或: chmod +x install.sh && ./install.sh
```

交互安装会**自动 `ensure-psutil`** → **确认 Klipper / `printer_data` 路径** → **安装 Klipper 插件** → **可选 KlipperScreen** → **可选部署 Mainsail/Fluidd** → 自动收尾。装完**仍需你核对** `plr.cfg`（`power_pin` 可选；无专用引脚时可不写），浏览器缓存请本地 **Ctrl+F5**。

详细步骤、命令行安装与排错见下文「使用指南」；实现与接口说明见 [docs/SKILL.md](docs/SKILL.md)。

---

## 技术栈

| 类别 | 技术 |
|---|---|
| 打印固件 | Klipper（`klippy/extras` 扩展：`power_loss_resume.py`、修改版 `virtual_sdcard.py`） |
| API 服务 | Moonraker（`list_endpoints` 自动注册 webhooks） |
| 网页前端 | Mainsail、Fluidd（仓库内定制静态资源） |
| 触屏界面 | KlipperScreen（补丁） |
| 反向代理 | nginx（双 UI 路径分流 `/m/`、`/f/`） |
| 脚本 | Bash（`install.sh`、`install/*.sh`） |
| 运行依赖 | Python `psutil`（`vendor/psutil` 离线 wheel，Linux x86_64 / aarch64） |

---

## 使用指南

### 当前版本与适用范围

**当前版本：1.1.0**（以仓库根目录 [`VERSION`](VERSION) 为准；发版时请同步修改。）

适用于已通过 **KIAUH**、官方脚本或各发行版安装的 **标准 Klipper**（**不需要** FlyOS）。可与 **Moonraker** 及定制 **Mainsail / Fluidd** 前端配合；详见 `docs/SKILL.md`。

安装方法如下。

### 前提

- 打印机主机上已安装 Klipper（常见目录：`~/klipper`，含 `klippy/extras`）。
- 建议使用 Moonraker 时的默认 `printer_data/config`（脚本会尝试自动探测）。

### 1. 获取本仓库

**方式 A：Git 克隆（推荐）**

```bash
git clone https://github.com/zhangbo010/klipper-power-loss-resume.git
cd klipper-power-loss-resume
```

**方式 B：ZIP 下载**

在 [GitHub 仓库页](https://github.com/zhangbo010/klipper-power-loss-resume) 选择 **Code → Download ZIP**，解压后 `cd` 到解压出的目录（须能看到 `install/`、`klipper/`）。

### 2. 依赖

**psutil**：一键脚本会**自动**执行 **`install/ensure-psutil.sh`**（优先 **`vendor/psutil`** 离线 wheel 装入 **`~/klipper/venv`** 等）。一般**无需**事先 `apt install python3-psutil`（且系统包往往**不能**给 venv 用）。若手动排错，仍可对 Klipper 所用 Python 执行 **`python -m pip install psutil`**。

### 3. 交互安装（推荐）

在**仓库根目录**执行（非 root 时会自动 `sudo` 提权）：

```bash
bash install.sh
# 或: chmod +x install.sh && ./install.sh
```

若出现 **`Permission denied`**：多为未带执行权限，执行 **`chmod +x install.sh`** 后再 **`./install.sh`**，或始终使用上面的 **`bash install.sh`**（勿漏写路径；`install` 是目录，不能当作脚本运行）。

流程：**自动 `ensure-psutil`**（缺则装）→ **确认 Klipper / `printer_data` 路径** → **安装 Klipper 插件** → **可选 KlipperScreen** → **可选部署 Mainsail/Fluidd** → **自动**：`plr.cfg.example` 复制为 `plr.cfg`（若尚无）、在 `printer.cfg` 追加 `[include plr.cfg]`、`systemctl restart klipper`（若本步装了 KlipperScreen 则尝试重启其服务）。**仍需你核对** `plr.cfg`（**`power_pin`** 可选；无专用引脚时可不写）；浏览器缓存请本地 **Ctrl+F5**（脚本无法代劳）。跳过收尾：**`SKIP_AUTO_POST=1`**。

### 4. 仅命令行安装（高级）

不需要交互时，可直接调用子脚本（会按 **`SUDO_USER`** 探测路径；失败时用环境变量）：

```bash
sudo bash install/install-klipper.sh
```

```bash
sudo KLIPPER_HOME=/你的/klipper路径 PRINTER_DATA=/你的/printer_data bash install/install-klipper.sh
```

KlipperScreen（可选）：

```bash
sudo bash install/install-klipperscreen.sh
# 或: sudo KLIPPERSCREEN_HOME=/path/to/KlipperScreen bash install/install-klipperscreen.sh
```

网页端（**来源为本仓库 git 内 `web/mainsail`、`web/fluidd`**，不下载官方包。若本机尚无对应前端，会装到默认 **`~/mainsail`、`~/fluidd`**；若已存在则覆盖前 **先备份** 为 `目录名.bak.时间戳`）：

```bash
sudo INSTALL_WEB=both bash install/install-web.sh
# 仅其一: INSTALL_WEB=mainsail 或 fluidd
# 自定义路径: sudo MAINSAIL_DIR=/path FLUIDD_DIR=/path INSTALL_WEB=both bash install/install-web.sh
```

一键 **`install.sh`**：在装 Klipper 插件前会**自动**运行 **`install/ensure-psutil.sh`**（缺 psutil 时，优先 **`vendor/psutil`** 离线 wheel）。若你选择 **同时部署 Mainsail+Fluidd**（`y`）且成功，会**自动生成并启用** nginx 双 UI（**`PLR_NGINX_ENABLE=1`**）；若不想跑 nginx 可设 **`SKIP_NGINX_DUAL_UI=1`**。

### 5. 打印机配置（`install.sh` 已尽量自动完成）

交互安装结束后会运行 **`install/post-setup.sh`**：在 **`printer_data/config/`** 下复制 **`plr.cfg`**、向 **`printer.cfg`** 追加 **`[include plr.cfg]`**、尝试 **`systemctl restart klipper`**（若装了 KlipperScreen 补丁则尝试重启对应服务）。**你必须**打开 **`plr.cfg`** 核对硬件相关项（**`power_pin`** 为可选）。

仅执行了子脚本而未跑完整 **`install.sh`** 时，可手动：

```bash
sudo PRINTER_DATA=/home/你的用户/printer_data bash install/post-setup.sh
# 若本机也装了 KlipperScreen 并希望尝试重启其服务，第二参数传 yes:
sudo bash install/post-setup.sh /home/你的用户/printer_data yes
```

### 6. 网页端说明

本仓库含 **`web/mainsail`**、**`web/fluidd`**。交互安装会询问是否部署；部署后请在浏览器 **Ctrl+F5** 强刷缓存。

**`/m/` 与 `/f/` 同机切换**：原理是「两个独立 UI 后端端口 + 80 仅做路径分流」，**不是** FlyOS 专属。常见 Klipper 主机请优先用 **`sudo bash install/install-nginx-dual-ui.sh`**（按本机 `~/mainsail`、`~/fluidd` 与 Moonraker 端口生成配置），说明见 **`docs/nginx-generic/README.md`**。FlyOS 原始片段对照见 **`docs/nginx-flyos/`**。若使用上游官方前端且未替换，可参考 `docs/SKILL.md`。

**`/m/#/` 仍不是 Mainsail**：多半是未启用「双后端 + 80 分流」，或 **`root` 与 `install-web.sh` 部署路径不一致**。优先 **`install-nginx-dual-ui.sh`** + **`docs/nginx-generic/README.md`**；排障见 **`docs/nginx-flyos/TROUBLESHOOTING.md`**；可执行 **`bash install/diagnose-web-ui.sh`**。**临时绕过**：访问 **`http://打印机IP:端口/`**（默认 Mainsail 后端 **`PLR_MAINSAIL_PORT=9081`**，若已修改则用该端口）。

### 故障排除：`No module named 'psutil'`

定制版 **`virtual_sdcard.py`** 依赖 **`psutil`**，且必须与 **Klipper 实际使用的 Python** 一致。若脚本把包装进了 **venv** 而 **`klipper.service` 用的是系统解释器**（例如 FlyOS：`ExecStart=/usr/bin/python /data/klipper/klippy/klippy.py …`），会出现此错误。本仓库脚本会**优先从 `klipper.service` 的 `ExecStart` 解析**解释器再安装 psutil；仍不对时可显式指定：

```bash
export KLIPPER_PYTHON=/usr/bin/python   # 与 systemctl cat klipper.service 里第一条命令一致
cd ~/klipper-power-loss-resume
bash install/ensure-psutil.sh
sudo systemctl restart klipper
```

仓库自带 **`vendor/psutil/*.whl`**（Linux x86_64 / aarch64），**`install/ensure-psutil.sh`** 会**优先离线安装**，无需访问 PyPI。

**处理：**

```bash
cd ~/klipper-power-loss-resume
bash install/ensure-psutil.sh
sudo systemctl restart klipper
```

仍失败时再手动把 psutil 装进 Klipper 的 Python，例如：

```bash
~/klipper/venv/bin/python -m pip install psutil
sudo systemctl restart klipper
```

在网页或控制台执行 **`FIRMWARE_RESTART`** / **`RESTART`** 重新加载。

### 仓库目录说明（终端用户）

| 路径 | 说明 |
|------|------|
| `klipper/klippy/extras/` | `power_loss_resume.py`、修改版 `virtual_sdcard.py` |
| `klipperscreen/` | KlipperScreen 相关补丁 |
| `config/` | `plr.cfg.example` |
| `VERSION` | **发行版本号**（单行，与下文「当前版本」同步） |
| `install.sh` | **交互安装入口**（Klipper + 可选 KS + 可选 Web） |
| `install/` | `install-*.sh`、`post-setup.sh`、`ensure-psutil.sh`、`download-vendor-psutil.sh`、`diagnose-web-ui.sh`、`install-nginx-dual-ui.sh`、`nginx-disable-conflicting-sites.sh`、`nginx-templates/` |
| `vendor/psutil/` | 随仓库提供的 **psutil** 离线 **wheel**（见内 README） |
| `docs/nginx-generic/` | 双 UI 通用 nginx 原理与 **`install-nginx-dual-ui.sh`** |
| `docs/nginx-flyos/` | FlyOS 原始片段对照 |
| `web/mainsail`、`web/fluidd` | 定制前端静态资源（PLR 弹窗） |

**Moonraker** 无需补丁。

### 维护者：Git 打包工具（仅 Bash）

**→ 推到 GitHub 新项目**：见 **[`GITHUB_NEW_PROJECT.md`](GITHUB_NEW_PROJECT.md)**。

本仓库根目录已包含 **`klipper/`**、**`klipperscreen/`**、**`config/`**，可在**标准 Klipper** 机器上 **`git clone` 后**直接执行 `install/install-klipper.sh`（详见 **`README.template.md`** 生成的说明，或与 GitHub 上 **README** 主文档同步）。

**维护者**：若需从完整 FlyOS `data/` 重新生成发行目录，仍可使用 **`build.sh`** 得到 **`out/klipper-plr-kit/`**。

#### 运行环境（仅维护者）

- **Linux / macOS / Git Bash / WSL**
- 当前工作副本须为含 `data/klipper`、`data/KlipperScreen` 的 FlyOS **rootfs** 根目录下的 `packaging/plr-git-kit/`，或通过 **`FLYOS_ROOT`** 指向该 rootfs 根。

#### 用法

```bash
cd packaging/plr-git-kit
chmod +x build.sh

# 默认：生成 out/klipper-plr-kit（不含网页），git init + git add
./build.sh

./build.sh mainsail   # 或 fluidd / both（体积大）

export FLYOS_ROOT=/path/to/rootfs   # 可选，默认为本脚本上两级目录
export OUT_DIR=/tmp/my-kit          # 可选，默认 ./out/klipper-plr-kit
export GIT_INIT=0
export GIT_COMMIT=1
```

推送：

```bash
cd out/klipper-plr-kit
git remote add origin <仓库URL>
git push -u origin main
```

详见 **`PUBLISH_GITHUB.md`**。

#### 输出物

`README.md`（自 `README.template.md`）、`LICENSE`、`PUBLISH_GITHUB.md`、安装脚本与源码树；**与终端用户在 GitHub 上克隆的仓库内容一致**。

---

## 贡献

欢迎通过 [Issues](https://github.com/zhangbo010/klipper-power-loss-resume/issues) 反馈问题，或提交 Pull Request。仓库自带无需 Klipper 的静态测试，可在仓库根目录运行：

```bash
python3 tests/test_plr_static.py -v
python3 tests/run_plr_autotest.py
```

提交改动时，请说明机型、Klipper 版本、改动范围与验证结果。

---

## 许可证

本仓库以 **GPLv3** 发布，见 [LICENSE](LICENSE)。`klipper/klippy/extras/power_loss_resume.py` 版权归 Copyright (C) 2024 Xiaok（见文件头）；`virtual_sdcard.py` 派生自 Klipper（Copyright (C) Kevin O'Connor et al.）并含 FlyOS 修改，详见 Klipper COPYING。

完整许可证正文见 <https://www.gnu.org/licenses/gpl-3.0.txt>；其他文件（KlipperScreen 片段、安装脚本、文档）除文件头另有说明外，按 GPLv3 随上述分发。

---

## 作者

[zhangbo010](https://github.com/zhangbo010)

---

## 贡献者

<a href="https://github.com/zhangbo010/klipper-power-loss-resume/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=zhangbo010/klipper-power-loss-resume" alt="贡献者" />
</a>

---

## 安全致谢

如发现安全问题，请通过 [GitHub Security Advisories](https://github.com/zhangbo010/klipper-power-loss-resume/security/advisories/new) 向维护者负责披露，勿在公开 Issue 中直接贴出可利用细节。

---

<p align="center">
  <a href="https://github.com/zhangbo010/klipper-power-loss-resume">GitHub 仓库</a> ·
  <a href="https://github.com/zhangbo010/klipper-power-loss-resume/issues">Issues</a> ·
  <a href="docs/SKILL.md">技术说明</a>
</p>

---

## 星标历史

<a href="https://star-history.com/#zhangbo010/klipper-power-loss-resume&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=zhangbo010/klipper-power-loss-resume&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=zhangbo010/klipper-power-loss-resume&type=Date" />
    <img alt="星标历史" src="https://api.star-history.com/svg?repos=zhangbo010/klipper-power-loss-resume&type=Date" />
  </picture>
</a>
