# 对 Git 四个区域的理解

## 工作区（Working Directory）
工作区是本地磁盘上能直接看到和编辑的目录，我在文件里做的修改先出现在这里，还没有被 Git 记录。

## 暂存区（Staging Area）
暂存区是准备提交的快照，git add 把工作区的改动放入暂存区，git commit 时提交的就是暂存区里的内容。

## 本地仓库（Local Repository）
本地仓库保存所有提交记录，位于 .git 目录中，git commit 把暂存区内容写入这里，形成一条版本历史。

## 远程仓库（Remote Repository）
远程仓库是托管在 GitHub 上的项目副本，通过 git push 上传本地提交、git pull 拉取远程提交，从而实现两台设备之间的同步。
