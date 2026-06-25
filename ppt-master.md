# PPT Master + VS Code + Codex 使用教程

## 1. 准备工具

使用 PPT Master 前，需要准备这些工具：

```text
Python
Git
VS Code
Codex 插件
PPT Master 项目文件夹
```

PPT Master 不是一个双击打开的软件，而是一个本地项目工具。它需要通过 VS Code 和 Codex 来调用，最后生成 `.pptx` 文件。

可以这样理解：

```text
PPT Master = 生成 PPT 的工具箱
VS Code = 打开项目的工作台
Codex = 帮你操作项目、生成 PPT 的 AI 助手
exports = 存放最终 PPT 的文件夹
```
辅助教程可以根据以下：
```text
https://github.com/hugohe3/ppt-master/blob/main/docs/zh/windows-installation.md
```

## 2. 下载 PPT Master 项目

打开 Git Bash 或 PowerShell，执行：

```bash
git clone https://atomgit.com/hugohe3/ppt-master.git
```

下载完成后，进入项目文件夹：

```bash
cd ppt-master
```

如果你使用的是 PowerShell，也可以直接进入完整路径：

```powershell
cd C:\Users\21696\ppt-master
```

这里的 `21696` 是 Windows 用户名，需要替换成自己电脑上的用户名。

## 3. 安装 Python 依赖

建议使用 PowerShell 操作。

先进入 PPT Master 项目目录：

```powershell
cd C:\Users\21696\ppt-master
```

然后安装依赖：

```powershell
python -m pip install -r requirements.txt
```

如果 `python` 不可用，可以试：

```powershell
py -m pip install -r requirements.txt
```

## 4. 验证依赖是否安装成功

继续在 PowerShell 中执行：

```powershell
python -c "import pptx; import fitz; print('All core dependencies OK')"
```

如果看到：

```text
All core dependencies OK
```

说明核心依赖安装成功，可以继续使用 PPT Master。

## 5. 在 VS Code 中打开 PPT Master

打开 VS Code，选择：

```text
File → Open Folder
```

然后选择：

```text
C:\Users\21696\ppt-master
```

打开后，左侧资源管理器中应该能看到类似这些文件和文件夹：

```text
docs
examples
projects
skills
README_CN.md
README.md
requirements.txt
```

看到这些内容，说明项目打开正确。

## 6. 安装并启用 Codex 插件

在 VS Code 扩展商店中搜索并安装：

```text
Codex — OpenAI's coding agent
```

安装后，如果插件页面显示：

```text
Disable
```

说明插件已经启用。

如果顶部提示工作区未受信任，需要点击：

```text
Trust
```

或者选择：

```text
Yes, I trust the authors
```

## 7. 登录 Codex

如果右上角显示：

```text
Sign In
```

点击它，然后使用 ChatGPT 账号登录。

登录完成后，就可以在 VS Code 中使用 Codex。

如果找不到 Codex 聊天入口，可以按：

```text
Ctrl + Shift + P
```

然后搜索：

```text
Codex
```

选择类似：

```text
Codex: Open Chat
Codex: New Task
```

## 8. 生成测试 PPT

打开 Codex 聊天框后，先不要直接做正式 PPT，可以先测试项目是否能正常生成。

在 Codex 聊天框输入：

```text
请先阅读当前项目的 README_CN.md 和 README.md，确认 ppt-master 的正确使用方式。然后帮我生成一个 3 页测试 PPT，主题是“测试 PPT”，包括封面、内容页、结束页，保存到 exports 文件夹。如果当前项目没有 exports 文件夹，请创建它。
```

如果 Codex 提示需要运行命令，点击允许，例如：

```text
Allow
Approve
Run
```

生成成功后，左侧项目目录中会出现类似：

```text
projects
└── hello_world_test_xxx
    └── exports
        └── hello_world_test_xxx.pptx
```

只要看到 `.pptx` 文件，就说明 PPT 生成成功。

## 9. 打开生成的 PPT

找到生成出来的 `.pptx` 文件后，可以右键选择：

```text
Reveal in File Explorer
```

中文界面可能显示为：

```text
在文件资源管理器中显示
```

然后在 Windows 文件夹中双击 `.pptx` 文件，就可以用 PowerPoint 打开。

生成的 PPT 通常在：

```text
ppt-master/projects/项目名/exports
```

例如：

```text
C:\Users\21696\ppt-master\projects\hello_world_test_xxx\exports
```

## 10. 生成正式 PPT

测试成功后，可以在 Codex 聊天框输入正式需求，例如：

```text
请使用当前 ppt-master 项目生成一个中文 PPT，主题是“轻量化财务工具调研”。内容包括：什么是轻量化财务工具、常见工具分类、适合初学者的财务工具推荐、工具优点、基础用法、亮点功能、适用场景、对比总结。要求 8-10 页，风格简洁商务，文字不要太密，输出到 projects 文件夹下的新项目中，并把最终 PPT 保存到 exports 文件夹，文件名为“轻量化财务工具调研.pptx”。
```

生成完成后，到对应项目的 `exports` 文件夹中找到最终 PPT。

## 11. 以后如何继续使用

以后不需要重新安装，也不需要重新下载项目。

每次使用时，只需要：

```text
打开 VS Code
→ Open Folder 打开 C:\Users\21696\ppt-master
→ 打开 Codex 聊天框
→ 输入 PPT 需求
→ 允许运行命令
→ 去 projects/项目名/exports 找 PPT
```

## 12. 最简记忆版流程

第一次安装：

```text
安装 Python
→ Git clone PPT Master
→ PowerShell 进入 ppt-master 文件夹
→ 安装 requirements.txt
→ 验证 All core dependencies OK
→ VS Code 打开 ppt-master
→ 安装并登录 Codex
→ 生成测试 PPT
```

以后使用：

```text
VS Code 打开 ppt-master
→ 打开 Codex 聊天框
→ 输入 PPT 需求
→ 生成 PPT
→ 去 projects/项目名/exports 打开 .pptx
```
