# Git 常用命令速记

## 初始化与提交

```bash
git init                  # 在当前目录初始化 Git 仓库
git add <file>            # 把文件加入暂存区
git add .                 # 暂存全部改动
git commit -m "说明"      # 提交到本地仓库
git status                # 查看当前状态
git log --oneline         # 查看提交历史
```

## 关联远端与推送

```bash
git remote add origin <仓库地址>
git branch -M main
git push -u origin main
```
