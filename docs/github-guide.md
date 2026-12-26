# 提交电路前的检查

Logisim 工程、运行说明和仿真结果放在一起。自动保存文件、崩溃日志和录屏留在本地。官方测试程序在运行说明里放下载链接。

以 F6 为例，在仓库根目录检查这次要提交的内容。

```bash
git status -sb
git diff --stat
git add -- code/logisim/F6/F6-minirv.circ code/logisim/F6/README.md code/logisim/F6/vga.png
git diff --cached --stat
git diff --cached --check
```

如果误选了一个文件，运行 `git restore --staged 文件名` 可以取消暂存，工作区的修改会保留。

```bash
git commit -m "更新 miniRV 电路和仿真结果"
git push origin main
git status -sb
```

## 核对仓库和提交身份

```bash
git remote -v
git config --get user.name
git config --get user.email
git log -5 --oneline
```

[远端仓库](https://github.com/Vincent-hwcui/ysyx) 使用 `main` 分支。公开提交使用 GitHub 的 noreply 邮箱。

## 提交记录

用 `git log --oneline -- code/logisim/` 能单独看电路的改动。新增电路用 `feat`，修接线用 `fix`，测试用 `test`，改笔记用 `docs`。例如 `fix(f6): 修正 sb 写使能`。
