# Git 3小时私教速成完整课程（零基础直达工程实战）
总课时拆分：3小时=6段×30分钟，全程实操，无废话，边敲边学
## 前置说明
不需要任何编程基础，只需要安装 Git + VS Code，Windows/Mac/Linux 通用；所有命令给最简白话解释，配套实操案例。

# 第一阶段：基础认知 + 本地仓库（0～30分钟）
## 1. 核心概念通俗讲（10min）
1. Git：代码版本管理工具，相当于「文档时光机」，记录每一次文件修改，随时回退、对比
2. 仓库(repo)：存放代码+所有历史记录的文件夹
3. 工作区：你电脑里看得见的代码文件
4. 暂存区(stage)：临时中转站，选中要提交的修改
5. 本地仓库：存在本机的完整历史快照

## 2. 环境初始化实操（20min）
### 全局配置（只执行一次）
```bash
# 配置用户名（提交记录会显示）
git config --global user.name "你的名字"
# 配置邮箱（和Gitee/GitHub账号一致）
git config --global user.email "xxx@shturl."
# 查看全部配置
git config --global --list
```
### 创建本地仓库
1. 新建空文件夹，终端进入文件夹
```bash
# 初始化git仓库，生成隐藏文件夹.git（所有历史都存在这里）
git init
```
2. 创建测试文件 `test.txt`，写入内容

### 核心3步本地保存流程
1. `git add 文件名`：把文件丢进暂存区
   - `git add .` 全部文件加入暂存区（点代表当前目录所有修改）
2. `git commit -m "提交备注"`：暂存区内容存入本地仓库，生成历史版本
   示例：`git commit -m "新增测试文档"`
3. `git status`：查看当前文件状态（红色未暂存，绿色已暂存）

### 随堂实操任务
新建文件、修改文件、删除文件，分别执行 add + commit，观察 status 变化

# 第二阶段：版本回退、历史查看（30～60分钟）
## 1. 查看提交历史（10min）
```bash
# 完整历史
git log
# 简洁单行历史（推荐日常使用）
git log --oneline
```
每一行前缀一串字母=commit id（版本唯一编号，用于跳转）

## 2. 时光机：版本回退（20min）
1. 回退到旧版本
```bash
# --hard 彻底覆盖当前文件，谨慎使用
git reset --hard 版本ID
```
2. 误回退想切回新版本：复制最新版本ID，再次 reset 即可
3. 对比文件修改差异
```bash
# 查看未暂存的改动
git diff
```
## 实操任务
连续3次提交不同内容，来回切换新旧版本，感受文件自动变化

# 第三阶段：分支开发核心（60～90分钟）【Git最重要功能】
## 1. 分支通俗理解（10min）
主分支main：线上稳定代码；新建分支=复制一份代码副本，单独开发新功能，互不干扰，做完再合并。
多人协作、并行开发全靠分支。

## 2. 分支全套命令（20min）
```bash
# 查看所有分支，*代表当前所在分支
git branch

# 创建新分支 dev
git branch dev

# 切换到dev分支
git checkout dev
# 简写创建+切换新分支（高频）
git checkout -b dev
```
## 3. 分支合并与冲突解决（30min）
1. 在dev分支修改文件并提交，切回main分支执行合并
```bash
git merge dev
```
2. **冲突讲解（重点难点）**
同一文件同一行，两个分支写了不同内容，Git分不清保留哪个，会标记冲突符号，手动编辑文件删除标记后，重新add+commit完成合并。
### 实操任务
创建dev分支修改内容，模拟分支冲突，手动解决冲突并完成合并

# 第四阶段：远程仓库 GitHub/Gitee（90～120分钟）
## 1. 远程仓库作用（10min）
本地代码备份、多人协同、跨电脑同步代码，国内推荐Gitee（速度快）

## 2. 本地关联远程仓库（20min）
1. 平台新建空白远程仓库，复制仓库地址
2. 本地关联远程
```bash
# origin 远程仓库别名
git remote add origin 仓库地址
# 查看远程仓库
git remote -v
```
## 3. 上传/拉取代码（20min）
```bash
# 本地代码推送到远程 main分支
git push origin main

# 拉取远程最新代码到本地
git pull origin main

# 下载别人仓库到本地（初次下载项目用）
git clone 仓库地址
```
## 实操任务
本地代码推送云端，换一台电脑clone仓库修改，pull同步改动

# 第五阶段：日常高频实用工具（120～150分钟）
1. 丢弃未保存修改
```bash
git checkout -- 文件名
```
2. 临时储藏开发一半的代码（stash）
写一半要切分支，不想提交半成品
```bash
# 储藏所有改动
git stash
# 恢复储藏代码
git stash pop
```
3. 忽略不需要提交的文件：.gitignore
新建文件写入不需要管理的文件（缓存、编译文件、密钥、日志）
示例写法：
```
*.log
node_modules/
*.env
```

# 第六阶段：企业规范协作流程 + 综合实战（150～180分钟）
## 1. 公司标准开发流程（15min）
1. main：线上稳定代码，禁止直接提交
2. 新建feature/xxx分支开发需求
3. 开发完成push远程，提交PR/MR合并到main
4. 代码评审无问题后合并，删除临时分支

## 2. 完整综合实战（15min）
完整流程：初始化仓库→新建分支开发→提交多次代码→推送远程→模拟冲突合并→回退版本→储藏代码切换分支
## 课后总结（0min收尾）
1. 本地流程：init → add → commit
2. 分支流程：checkout -b → merge → 解决冲突
3. 远程流程：remote add → push / pull / clone
4. 排错工具：log、reset、stash、diff

## 配套极简速查表（随时复制）
```bash
# ==================== 基础操作 ====================
git init                  # 将当前文件夹初始化为Git本地仓库，生成隐藏.git版本目录
git add .                 # .代表当前目录，把所有修改/新增文件加入暂存区
git commit -m "备注"      # 将暂存区内容打包生成一个本地版本，-m后跟本次修改说明
git status                # 查看当前文件状态：未追踪/已暂存/待提交等

# ==================== 版本回退与查看 ====================
git log --oneline         # 简洁单行查看所有提交历史，每一行前缀为唯一版本ID
git reset --hard 版本ID   # 彻底回退到指定版本，覆盖本地所有文件，谨慎使用

# ==================== 分支开发操作 ====================
git checkout -b 分支名    # 创建新分支并直接切换到该分支（创建+切换二合一）
git merge 分支名          # 将指定分支的代码合并到当前所在分支，可能产生冲突

# ==================== 远程仓库交互 ====================
git clone 地址            # 拉取远程完整仓库代码到本地，自动完成仓库初始化与远程绑定
git remote add origin 地址 # 给本地仓库绑定远程仓库，远程别名统一叫origin
git push origin main      # 将本地main分支所有提交上传同步到远程origin仓库
git pull origin main      # 拉取远程main分支最新代码合并到本地，保持代码同步

# ==================== 实用辅助工具 ====================
git stash                 # 临时储藏写了一半未提交的代码，干净切换分支
git diff                  # 查看工作区未暂存文件的具体修改内容，对比前后差异
```
## 补充说明
1. 3小时可以完全掌握**企业90%日常Git操作**，满足个人开发、实习、后端/前端开发全部需求
2. 学完可独立完成单人开发、多人协同、代码备份、版本回退全部场景



# 实操截图

```
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git init
Initialized empty Git repository in E:/2026年暑期项目-东方瑞通/武汉大学大一2025级/gitstudy02/.git/
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git add .
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git init 
Initialized empty Git repository in E:/2026年暑期项目-东方瑞通/武汉大学大一2025级/gitstudy02/.git/
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> ls


    目录: E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02


Mode                 LastWriteTime         Length Name                            
----                 -------------         ------ ----                            
-a----          2026/7/5     21:53           6098 README.md                       


PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> ls


    目录: E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02


Mode                 LastWriteTime         Length Name                            
----                 -------------         ------ ----                            
-a----          2026/7/5     21:53           6098 README.md                       
-a----          2026/7/5     21:55              9 test01.txt                      


PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git push test01.txt
fatal: invalid gitfile format: test01.txt
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git remote -v
origin  ssh://git@gitlab.local/root/gitstudy02.git (fetch)
origin  ssh://git@gitlab.local/root/gitstudy02.git (push)
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git log --oneline
991f9a6 (HEAD -> main) 初始化
f3bbdae (origin/main) Merge branch 'main' of ssh://gitlab.local/root/gitstudy02
ba29210 初始化项目：添加 ReadMe
ab6b648 Initial commit
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        test01.txt

nothing added to commit but untracked files present (use "git add" to track)
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git add test01.txt
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git commit -m "添加test01.txt测试文件"
[main 9ac36e9] 添加test01.txt测试文件
 1 file changed, 2 insertions(+)
 create mode 100644 test01.txt
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git branch
* main
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git push origin main
Enumerating objects: 6, done.
Counting objects: 100% (6/6), done.
Delta compression using up to 32 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (5/5), 489 bytes | 489.00 KiB/s, done.
Total 5 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
To ssh://gitlab.local/root/gitstudy02.git
   f3bbdae..9ac36e9  main -> main
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git status                            
On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        cpp01.cpp

nothing added to commit but untracked files present (use "git add" to track)
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git add cpp01.cpp   
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git commit -m "添加cpp01.cpp源代码文件"  
[main 6138d64] 添加cpp01.cpp源代码文件
 1 file changed, 24 insertions(+)
 create mode 100644 cpp01.cpp
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git branch
* main
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git push origin main
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 32 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 605 bytes | 605.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To ssh://gitlab.local/root/gitstudy02.git
   9ac36e9..6138d64  main -> main
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> gitt log --oneline
gitt : 无法将“gitt”项识别为 cmdlet、函数、脚本文件或可运行程序的名称。请检查名称的拼写，如果包括路径，请确保路径正确，然后再试一次。
所在位置 行:1 字符: 1
+ gitt log --oneline
+ ~~~~
    + CategoryInfo          : ObjectNotFound: (gitt:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException
 
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> git log --oneline 
6138d64 (HEAD -> main, origin/main) 添加cpp01.cpp源代码文件
9ac36e9 添加test01.txt测试文件
991f9a6 初始化
f3bbdae Merge branch 'main' of ssh://gitlab.local/root/gitstudy02
ba29210 初始化项目：添加 ReadMe
ab6b648 Initial commit
PS E:\2026年暑期项目-东方瑞通\武汉大学大一2025级\gitstudy02> 
```

![image-20260705220823974](.\img\git操作-01.png)

![image-20260705220954014](.\img\git操作-02.png)

![image-20260705221018321](.\img\git操作-03.png)