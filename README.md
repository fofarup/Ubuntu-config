# Ubuntu 安装 VS Code、Codex 并上传项目到 GitHub

## 机器人开发环境文档

- [Ubuntu 22.04 配置 ROS 2 Humble 与智元 X2 AimDK](docs/x2-ubuntu-ros2-aimdk.md)

这份教程介绍如何在 Ubuntu 上安装 Git、Visual Studio Code 和 OpenAI 官方 Codex 扩展，使用自己的 ChatGPT 账号登录 Codex，再使用自己的 GitHub 账号发布项目。

> Codex 登录与 GitHub 登录是两个独立的账号流程：Codex 使用 ChatGPT 账号，代码托管使用 GitHub 账号。

## 1. 安装 Git 和 Visual Studio Code

打开 Ubuntu 终端：

```bash
sudo apt update
sudo apt install -y git curl
sudo snap install code --classic
```

检查安装结果：

```bash
git --version
code --version
```

VS Code 官方 Linux 安装说明：<https://code.visualstudio.com/docs/setup/linux>

## 2. 安装 OpenAI 官方 Codex 扩展

在终端执行：

```bash
code --install-extension openai.chatgpt
```

也可以使用图形界面：

1. 打开 VS Code。
2. 点击左侧“扩展”，或按 `Ctrl+Shift+X`。
3. 搜索 `Codex`。
4. 选择 **Codex – OpenAI’s coding agent**。
5. 确认扩展 ID 是 `openai.chatgpt`，发布者是 OpenAI。
6. 点击 **Install**。

官方扩展页面：<https://marketplace.visualstudio.com/items?itemName=openai.chatgpt>

## 3. 登录自己的 ChatGPT 账号

1. 安装扩展后重启 VS Code。
2. 点击左侧活动栏中的 Codex 图标。
3. 点击 **Sign in with ChatGPT**。
4. 浏览器打开后，登录自己的 ChatGPT 账号。
5. 检查浏览器中显示的账号，确认不是其他人的账号。
6. 同意授权并返回 VS Code。

Codex IDE 官方文档：<https://developers.openai.com/codex/ide>

Codex 支持使用 ChatGPT 账号登录，不需要为这个登录流程单独配置 API Key。

## 4. 登录自己的 GitHub 账号

在 VS Code 中：

1. 点击左下角或右上角的账户图标。
2. 选择 **Sign in with GitHub**。
3. 浏览器打开后登录自己的 GitHub 账号。
4. 授权 Visual Studio Code。
5. 返回 VS Code。

也可以按 `Ctrl+Shift+P` 打开命令面板，然后运行：

```text
GitHub: Sign in
```

## 5. 配置 Git 提交身份

将下面内容替换成自己的 GitHub 用户名和邮箱：

```bash
git config --global user.name "你的GitHub用户名"
git config --global user.email "你的GitHub邮箱"
```

检查配置：

```bash
git config --global --list
```

如果不想公开真实邮箱，可以前往 GitHub 的 **Settings → Emails**，复制 GitHub 提供的 `noreply` 邮箱，并将其用于 Git 配置。

## 6. 在 VS Code 中打开项目

1. 点击 **File → Open Folder**。
2. 选择项目文件夹。
3. 点击左侧“源代码管理”图标。
4. 如果项目还不是 Git 仓库，点击 **Initialize Repository**。

提交前先创建或检查 `.gitignore`：

```gitignore
.env
.env.*
node_modules/
.venv/
__pycache__/
*.key
```

不要上传 API Key、密码、SSH 私钥、恢复密钥或个人隐私文件。

## 7. 第一次上传项目到 GitHub

在 VS Code 的“源代码管理”页面：

1. 检查 `Changes` 中的文件。
2. 点击文件旁边的 `+`，或点击 `Changes` 旁边的 `+` 暂存全部文件。
3. 输入提交说明，例如 `Initial commit`。
4. 点击 **Commit**。
5. 点击 **Publish Branch** 或 **Publish to GitHub**。
6. 输入仓库名称。
7. 选择私有仓库或公开仓库；刚开始建议选择私有仓库。
8. 发布完成后点击 **Open on GitHub** 检查文件。

如果没有看到发布按钮，按 `Ctrl+Shift+P`，然后运行：

```text
Publish to GitHub
```

GitHub 源代码管理说明：<https://docs.github.com/en/codespaces/developing-in-a-codespace/using-source-control-in-your-codespace>

## 8. 后续提交与同步

每次完成一组修改后：

1. 检查改动。
2. 暂存需要提交的文件。
3. 填写清晰的提交说明。
4. 点击 **Commit**。
5. 点击 **Sync Changes** 或 **Push**。

也可以在终端中执行：

```bash
git status
git add .
git commit -m "描述本次修改"
git push
```

执行 `git add .` 前务必先运行 `git status`，确认没有把密钥、数据文件或无关的大文件加入提交。
