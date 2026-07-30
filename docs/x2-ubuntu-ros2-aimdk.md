# Ubuntu 22.04 配置 ROS 2 Humble 与智元 X2 AimDK

这份文档用于在原生 Ubuntu 22.04 LTS 笔记本上配置智元灵犀 X2（X2 Ultra）二次开发环境，覆盖 ROS 2 Humble、AimDK、机器人有线网络、SSH、跨机 ROS 2 通信和官方示例验证。

> 本文以 AimDK_X2 1.0.0 官方文档为基准。比赛提供的机器人固件、SDK 压缩包、账号、密钥和网络参数优先级高于本文。

## 1. 推荐架构

建议采用混合开发方式：

```text
Ubuntu 22.04 笔记本
├── VS Code、Git、RViz2
├── 编写和编译代码
└── 调试轻量 ROS 2 节点
             │
             │ RJ45 有线网络
             ▼
X2 PC2 / Orin NX（10.0.1.41）
├── AimDK
├── 摄像头、RGB-D、雷达数据处理
├── 视觉和语音算法
└── 比赛任务状态机
```

X2 的开发计算单元 PC2 已具备官方基础环境。刚开始可以只通过 SSH 在 PC2 上编译运行；需要让笔记本直接运行 ROS 2 节点时，再完成本文全部配置。

## 2. 环境要求

AimDK 官方要求：

- Ubuntu 22.04 LTS
- ROS 2 Humble
- Python 3.8 及以上
- C++17
- OpenCV
- Ruckig
- ncurses
- libcurl
- cv_bridge

官方参考：

- [AimDK 基础系统配置与网络连接](https://x2-aimdk.agibot.com/zh-cn/latest/quick_start/prerequisites.html)
- [ROS 2 Humble：Ubuntu deb 安装](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
- [AimDK SDK 下载](https://x2-aimdk.agibot.com/zh-cn/latest/get_sdk/index.html)

## 3. 更新 Ubuntu 并安装基础工具

刚安装完 Ubuntu 后先完整更新系统。ROS 2 官方特别提醒：在全新 Ubuntu 22.04 上安装 ROS 2 之前，应先升级 `systemd`、`udev` 等系统组件，否则可能出现依赖冲突。

```bash
sudo apt update
sudo apt upgrade -y
sudo reboot
```

重启后安装常用开发工具：

```bash
sudo apt update
sudo apt install -y \
  build-essential \
  cmake \
  curl \
  git \
  locales \
  openssh-client \
  python3-pip \
  python3-venv \
  software-properties-common \
  wget
```

检查系统版本：

```bash
lsb_release -a
uname -m
python3 --version
g++ --version
```

预期系统为 Ubuntu 22.04，普通 Intel/AMD 笔记本架构为 `x86_64`。

## 4. 配置 UTF-8 Locale

ROS 2 要求使用支持 UTF-8 的 locale：

```bash
locale
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
locale
```

最后一次 `locale` 输出中应能看到 `UTF-8`。

## 5. 安装 ROS 2 Humble

### 5.1 启用 Ubuntu Universe 软件源

```bash
sudo add-apt-repository universe
```

### 5.2 安装 ROS 2 官方软件源配置包

下面的命令会从 ROS 官方 GitHub 仓库获取最新的 `ros2-apt-source` 版本，并为当前 Ubuntu 版本配置签名密钥和软件源：

```bash
sudo apt update
sudo apt install -y curl

export ROS_APT_SOURCE_VERSION=$(
  curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest \
  | grep -F "tag_name" \
  | awk -F'"' '{print $4}'
)

curl -L -o /tmp/ros2-apt-source.deb \
  "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"

sudo dpkg -i /tmp/ros2-apt-source.deb
```

确认变量不为空：

```bash
echo "$ROS_APT_SOURCE_VERSION"
```

如果输出为空，不要继续执行 `dpkg`，先检查互联网或 GitHub API 是否可以访问。

### 5.3 安装桌面版和开发工具

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y ros-humble-desktop ros-dev-tools
```

安装常用构建工具：

```bash
sudo apt install -y \
  python3-colcon-common-extensions \
  python3-rosdep \
  python3-vcstool
```

### 5.4 加载 ROS 2 环境

当前终端加载：

```bash
source /opt/ros/humble/setup.bash
```

自动在新终端加载：

```bash
echo 'source /opt/ros/humble/setup.bash' >> ~/.bashrc
source ~/.bashrc
```

检查安装：

```bash
printenv ROS_DISTRO
ros2 --help
```

`ROS_DISTRO` 应输出：

```text
humble
```

### 5.5 初始化 rosdep

首次使用：

```bash
sudo rosdep init
rosdep update
```

如果提示 rosdep 已经初始化，不需要再次执行 `sudo rosdep init`，只运行：

```bash
rosdep update
```

### 5.6 运行 ROS 2 自检示例

终端 A：

```bash
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_cpp talker
```

终端 B：

```bash
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_py listener
```

终端 B 持续显示收到的消息，即表示本机 ROS 2 C++、Python 和 DDS 通信正常。

## 6. 安装 AimDK 常用依赖

先安装 Ubuntu/ROS 软件源中可直接获得的依赖：

```bash
sudo apt update
sudo apt install -y \
  libcurl4-openssl-dev \
  libncurses-dev \
  libopencv-dev \
  python3-opencv \
  ros-humble-cv-bridge
```

Ruckig 和其他依赖优先使用比赛 SDK 附带版本或 `rosdep` 解析结果，不建议在没有核对 SDK 版本的情况下通过 `pip` 强制升级系统库。

## 7. 下载并构建 AimDK

从 [AimDK 官方下载页面](https://x2-aimdk.agibot.com/zh-cn/latest/get_sdk/index.html) 获取赛事对应版本的 SDK。不要混用旧版 AimDK、机器人固件和消息接口。

建议工作目录：

```bash
mkdir -p ~/x2_ws
```

将 SDK 解压到以下位置：

```text
~/x2_ws/aimdk
```

进入 SDK 顶层目录：

```bash
cd ~/x2_ws/aimdk
source /opt/ros/humble/setup.bash
```

尝试解析工作空间依赖：

```bash
rosdep install --from-paths . --ignore-src -r -y
```

构建：

```bash
colcon build
```

加载 AimDK 工作空间：

```bash
source install/local_setup.bash
```

建议不要立即把 AimDK 写入全局 `~/.bashrc`。可以创建一个专用加载脚本：

```bash
cat > ~/x2_ws/setup_x2.sh <<'EOF'
#!/usr/bin/env bash
source /opt/ros/humble/setup.bash
source "$HOME/x2_ws/aimdk/install/local_setup.bash"
EOF

chmod +x ~/x2_ws/setup_x2.sh
```

以后运行：

```bash
source ~/x2_ws/setup_x2.sh
```

## 8. 配置机器人有线网络

### 8.1 官方默认地址

| 设备 | 默认地址 | 用途 |
|---|---|---|
| Ubuntu 上位机 | `10.0.1.2/24` | 开发电脑 |
| PC1 | `10.0.1.40` | 运动控制，禁止作为二次开发环境 |
| PC2 | `10.0.1.41` | AimDK 开发计算单元 |
| PC3 | `10.0.1.42` | 交互计算单元，部分媒体示例使用 |

### 8.2 图形界面设置

打开：

```text
设置 → 网络 → 有线 → IPv4
```

选择“手动”：

```text
地址：10.0.1.2
子网掩码：255.255.255.0
网关：留空
DNS：留空
```

为了让 Wi-Fi 继续承担互联网访问，不要给机器人有线连接设置默认网关。

### 8.3 使用 nmcli 设置

先查看有线连接名称：

```bash
nmcli connection show
```

将 `<有线连接名称>` 替换为实际名称：

```bash
sudo nmcli connection modify "<有线连接名称>" \
  ipv4.method manual \
  ipv4.addresses 10.0.1.2/24 \
  ipv4.gateway "" \
  ipv4.dns "" \
  ipv4.never-default yes

sudo nmcli connection up "<有线连接名称>"
```

检查地址和路由：

```bash
ip -br address
ip route
```

## 9. 测试与机器人的连接

连接机器人背部二次开发网口后：

```bash
ping -c 4 10.0.1.41
```

SSH 登录：

```bash
ssh <赛事提供的用户名>@10.0.1.41
```

账号、密码或 SSH 密钥需要由赛事方或智元技术支持提供。不要把密码和私钥提交到 GitHub。

无线热点的 `192.168.88.88` 跳板连接只适合 SSH 终端调试；上位机跨机运行 ROS 2 时使用有线直连。

## 10. 验证跨机器 ROS 2 和 AimDK

先在笔记本加载环境：

```bash
source ~/x2_ws/setup_x2.sh
```

确保没有把 ROS 2 限制为仅本机：

```bash
unset ROS_LOCALHOST_ONLY
```

查看机器人节点、话题和服务：

```bash
ros2 node list
ros2 topic list
ros2 service list
```

运行官方机器人模式查询示例：

```bash
cd ~/x2_ws/aimdk
source /opt/ros/humble/setup.bash
source install/local_setup.bash
ros2 run py_examples get_mc_action
```

也可以运行 C++ 示例：

```bash
ros2 run examples get_mc_action
```

能够返回 `PASSIVE_DEFAULT`、`STAND_DEFAULT` 等机器人模式，说明以下链路已经打通：

```text
Ubuntu → ROS 2 Humble → AimDK → X2 PC2
```

官方验证示例：[运行一个代码示例](https://x2-aimdk.agibot.com/zh-cn/latest/quick_start/run_example.html)

## 11. 第一次动作测试

执行任何动作前：

1. 清理机器人周围空间。
2. 保证机器人电量充足。
3. 确保机器人已经立起且双脚着地。
4. 准备随时使用遥控器或急停。
5. 不要在不了解模式切换的情况下直接发送关节或力矩命令。

查询状态成功后，可按照官方流程切换模式：

```bash
ros2 run py_examples set_mc_action JD
ros2 run py_examples set_mc_action SD
```

只有进入稳定站立 `STAND_DEFAULT` 后，才运行挥手示例：

```bash
ros2 run py_examples preset_motion_client
```

按照提示输入：

```text
Arm Area：2
Preset Action ID：1002
```

这表示右手挥手。动作测试必须有人在机器人旁监护。

## 12. Python 视觉和语音环境

ROS 2 Humble 的 `rclpy` 和 `cv_bridge` 通常由系统 Python 提供。创建虚拟环境时保留系统包访问：

```bash
python3 -m venv --system-site-packages ~/venvs/x2
source ~/venvs/x2/bin/activate
python -m pip install --upgrade pip
```

先验证：

```bash
python -c "import rclpy; print('rclpy OK')"
python -c "import cv2; print(cv2.__version__)"
```

然后再按项目需要安装 YOLO、FunASR、SenseVoice 或其他算法包。不要一开始使用 Conda 替换系统 Python，也不要通过 `sudo pip` 覆盖 Ubuntu/ROS 提供的 NumPy、OpenCV、`rclpy` 和 `cv_bridge`。

## 13. 常见问题排查

### `ros2` 命令不存在

```bash
source /opt/ros/humble/setup.bash
```

### 找不到 `aimdk_msgs`

```bash
cd ~/x2_ws/aimdk
source /opt/ros/humble/setup.bash
source install/local_setup.bash
```

如果仍然找不到，重新构建并观察第一条编译错误：

```bash
colcon build
```

### 能 ping 通但看不到 ROS 2 节点

依次检查：

```bash
echo "$ROS_DISTRO"
echo "$ROS_DOMAIN_ID"
echo "$ROS_LOCALHOST_ONLY"
ros2 daemon stop
ros2 daemon start
ros2 node list
```

还需确认：

- 笔记本和机器人使用相同的 `ROS_DOMAIN_ID`；具体值以赛事 SDK 环境为准。
- 防火墙没有阻断 DDS 发现和数据端口。
- 没有使用校园网、公司网等复杂公共网络。
- 使用的是有线直连，不是 Wi-Fi 跳板。
- SDK 和机器人固件版本匹配。

不要为了排障长期关闭系统防火墙，应定位并放行实际需要的接口和通信。

### 编译时出现依赖错误

```bash
sudo apt update
rosdep update
cd ~/x2_ws/aimdk
rosdep install --from-paths . --ignore-src -r -y
colcon build
```

不要通过降级系统 Python、`systemd`、`udev` 或桌面组件解决 ROS 依赖问题。

## 14. 安全与数据管理

- 不要在 PC1（`10.0.1.40`）上运行二次开发程序。
- 不要随意修改机器人系统 DDS、内核、驱动和原生运动控制配置。
- 图像、深度图和点云优先在 PC2 本地处理。
- 跨板 ROS 2 服务调用增加异常捕获、超时、重试和结果校验。
- 不要将密码、Token、SSH 私钥、比赛密钥或机器人账号上传到仓库。
- 机器人升级固件前备份项目。官方说明固件升级可能清理大部分目录。
- 机器人 `$HOME/aimdk*` 由系统管理，不要用它保存需要长期保留的自定义数据。

## 15. 建议的项目目录

```text
~/x2_project/
├── src/
│   ├── task_manager/
│   ├── perception/
│   ├── speech/
│   ├── navigation/
│   └── manipulation/
├── config/
├── launch/
├── models/
├── maps/
├── scripts/
├── test/
└── README.md
```

优先完成以下里程碑：

1. `get_mc_action` 返回机器人状态。
2. 安全完成一次预设挥手。
3. 订阅一帧 RGB-D 图像。
4. 接收一段麦克风 PCM 音频。
5. 调用一次 TTS 和表情。
6. 建立比赛六项任务的确定性状态机。
