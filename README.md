# 水利水文项目Git协作手册
## 1. 运行环境信息
系统：Ubuntu 22.04
Git版本：2.34.1
工作目录：/data/hydro
用户组：hydro，权限775
协作成员：user1、user2

## 2. Git仓库基础操作步骤
### 2.1 本地仓库初始化
git init
git remote add origin 远程仓库地址

### 2.2 文件提交流程
git add .
git commit -m "提交说明"
git push origin main

### 2.3 分支协作流程
# 创建并切换分支
git branch dev
git checkout dev
# 合并分支到主分支
git checkout main
git merge dev

### 2.4 同步远程代码
git pull origin main

## 3. 团队协作规范
1. 主分支main仅存放稳定版本
2. 新功能/文档修改在dev分支开发
3. 提交备注清晰，标明修改人、修改内容
4. 推送前先pull拉取最新代码，避免大量冲突
