# Git 及相关知识

> 参考视频：B 站 up 主「马克的技术工作坊」的一个视频《学会 Git + Github：AI 编程必不可少的两个工具》。

---

## 一、Git 是什么

- **SVN**：集中式版本控制系统。
- **Git**：一个**分布式**版本控制系统（大概 350MB，可自己选择安装位置），是一个软件，可以让多人或多台机器安全地修改同一批文件，并且随时能回到历史上任何一版。

> GitHub / GitLab / Gitee 是**托管 Git 仓库的网站**。Git 能单独存在，但 GitHub 不能，别搞混。

### 作用

| 作用 | 说明 |
| --- | --- |
| 版本追踪 | 记录每次改动：谁、什么时候、改了什么、为什么改 |
| 随时回退 | 改错了、删错了，能精确恢复到任意历史版本 |
| 分支开发 | 毫秒级创建分支，新功能 / 修 Bug 互不干扰，完成后再合并 |
| 多人协作 | 通过远程仓库同步代码，Git 自动合并不同人的修改并提示冲突 |
| 代码备份 | 推送到远程仓库，本地硬盘坏了代码也不丢 |
| 追责与定位 | `git blame` 查某行代码是谁写的，`git bisect` 二分定位是哪个提交引入的 Bug |
| 发布管理 | 用 tag 给版本打标签（如 `v1.0.0`） |

---

## 二、三个区域

1. **工作区**：你正在编辑的文件，即你 `git init` 的那个文件夹（不包含 `.git` 文件夹）。
2. **暂存区**：`.git` 里面的一部分，使用 `git add ...` 将文件放到暂存区里面。
3. **提交历史**：再使用 `git commit` 把暂存区里面的内容打个包生成一个版本，放到提交历史里面。

> `.git` 可以分为两个部分：暂存区和提交历史。
> 在 Git 里面，版本一般叫做 **commit**。

---

## 三、安装与初次配置

下载完 Git 之后，用 cmd / PowerShell 输入以下之一，检查是否安装成功：

```bash
git --version
# 或
git -v
```

正确输出示例：

```text
git version 2.56.1.windows.1
```

### 配置身份

在 cmd、PowerShell、Git Bash 三者之一里输入（只需填一次，以后全局不用再填）：

```bash
git config --global user.name "你的名字（填什么都行，比如 GitHub 上的用户名）"
git config --global user.email "you@example.com（你 GitHub 上用户名对应的邮箱）"
```

检验是否全局生效：

```bash
git config --global user.name
git config --global user.email
```

> 每次提交都要记录提交人的名字和邮箱，所以第一次 `git commit` 前必须先设置。
> 两者 Git 都不会验证；但如果你希望提交能显示「这是你做的」（头像、贡献图、PR 归属），`user.email` 就必须和你 GitHub / Gitee 账号里**已验证的邮箱**一致。

### 邮箱有三种填法

1. **填一个假邮箱（如 `a@a.com`）**
   Git 能正常工作，可以 push、pull、提交。但 GitHub 上这些提交不会带你的头像，不会进入你的贡献图，PR 里也会显示成「未关联用户」。Gitee 同理。
2. **填真实邮箱（已在该平台验证）**
   提交会正确归属到你，显示头像，贡献图亮绿块，PR / Issue 里能点进你的主页。代价是：邮箱会公开写在提交记录里，爬虫会抓，容易收到垃圾邮件。
3. **用平台的 noreply 匿名地址（推荐）**
   GitHub 在 Settings → Emails 里给你一个形如：
   ```text
   12345678+yourname@users.noreply.github.com
   ```

---

## 四、基本流程

### 关联远程仓库

```bash
git remote add origin https://github.com/你的用户名/仓库名.git
```

### 常用命令

```bash
git init      # 创建一个 .git（默认隐藏）的文件夹，初始化一个 Git 仓库
git status    # 查看当前 Git 仓库的状态
```

`git status` 可能返回：

- `untracked files`：未跟踪的文件，代表 Git 发现了我们的文件但还没开始跟踪内容，也没存成对应的版本。
- `git add` 之后再输入 `git status`，可能返回 `changes to be committed`：准备提交成 commit 的部分，接下来要提交的话是用 `git commit ...`。
- `changes to be committed` 下面可能会出现 `untracked files`（没有 add 的文件）。

### 查看提交历史

`commit` 之后可以用 `git log` 查看 commit 历史，例如：

```bash
git log
```

输出：

```text
commit 02ebbff01dca031c6b15849b67c1dd321f4d7496 (HEAD -> main, origin/main)
Author: 5really20 <1902663141@qq.com>
Date:   Tue Nov 17 20:30:27 2026 +0800

    26年11月17号的版本
```

解释：

- `commit` 之后的一长串是 commit 的编号（不会和其他 commit 重复）。
- `Author` 后面是提交人的信息。
- `Date` 后是提交的时间。
- 最后就是这次提交的说明（`git commit -m` 后面引号里的话）。

> 按 `Q` 退出 `git log` 的界面。

### 暂存区与提交的先后关系（示例）

假设工作区有两个文件 `test01` 和 `test02`：

1. `git add test01` 将 `test01` 存入暂存区，`git commit` 到提交历史成为一个版本。
2. 之后再 `git add test02` 将 `test02` 存入暂存区（这时候暂存区里有两个文件：`test01` 和 `test02`），`git commit` 将这两个文件存入提交历史成为另一个版本。

---

## 五、回滚操作

回滚有三种情况：文件仍在工作区、文件进入暂存区、文件已经到了提交历史。

### 第一种：文件在工作区有改动

```bash
git restore 要回撤的文件
# 或一次性回退全部
git restore .
```

### 第二种：文件已经到了暂存区

```bash
git restore --staged 暂存区修改的文件
# 或一次性回退
git restore --staged .
```

之后改动文件只在工作区了，再用 `git restore .` 来改变工作区文件即可回滚。

### 第三种：文件已经提交成为提交历史

```bash
git reset --hard HEAD~1
```

示例，三次提交历史的信息：

```text
commit 684d47726040ee24c8640275722ba0f5b95c5688 (HEAD -> master)
Author: Mark <mark.tech.station@gmail.com>
Date:   Fri Sep 25 22:30:48 2026 +0800

    使用深色主题            # 这一次提交是 HEAD

commit a67554d011d3ba03361e441d1c130c97e3527b1f
Author: Mark <mark.tech.station@gmail.com>
Date:   Thu Sep 24 07:36:37 2026 +0800

    添加项目说明            # 这一次提交是 HEAD~1

commit 27cd33b43a08cc929c73c313ed6d4529e65b1945
Author: Mark <mark.tech.station@gmail.com>
Date:   Thu Sep 24 07:35:51 2026 +0800

    添加待办页面            # 这一次提交是 HEAD~2
(END)
```

> 注：如果以后再次提交新的 commit，HEAD 会相应改变。

**解释 `git reset --hard HEAD~1`：**

- `reset` 是重置的意思。
- `--hard` 的意思是将三个区域全部回滚成 `HEAD~1` 的样子。
- `HEAD~1`：HEAD 指向 `HEAD~1` 的位置，其他的提交依次减一，最新的 HEAD 提交可看作删除了。

**`git reset` 其实有三种模式，影响的区域不一样：**

| 命令 | 含义 |
| --- | --- |
| `git reset --hard` | 三个区域的改动都会回滚 |
| `git reset --mixed` | 将改动留在工作区里面，暂存区和提交历史里面的改动回滚。注：默认模式就是他，即 `git reset HEAD~1` = `git reset --mixed HEAD~1` |
| `git reset --soft HEAD~1` | 将工作区和暂存区里的改动留下来，只回滚提交历史 |

### git revert

`git revert HEAD` 的意思是**创建一个新的 commit，并且和之前的 commit 改变的恰好相反**。回车之后显示：

```text
Revert "使用深色主题"        （说明这一个 commit 是用来回滚之前 -m 是「使用深色主题」的提交）

This reverts commit cc9795ea1e7f594c848e6e6ae0d7e3ec52db0beb.   （回滚的 commit ID）

# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
#
# On branch master
# Changes to be committed:
#       modified:   index.html          （注释，几乎不用再管了）
#
~
~
```

输入 `wq` 回车就退出了（vi / vim 编辑器）。

---

## 六、.gitignore 忽略文件

对于一些记录或者包含隐秘信息的文件我们并不想上传，希望 Git 能够忽略它，靠的就是 `.gitignore` 忽略文件。

假如我在 `.git` 文件夹目录里创建了一个 `notes.txt` 文件并在里面写了一些内容——此时这个文件未被 Git 跟踪。

### 创建 .gitignore 文件

1. 新建一个新的文本文档。
2. 把文件名改成 `.gitignore`（后面的 `.txt` 也要去掉），回车确认。
3. 系统提示「如果改变文件扩展名，可能导致文件不可用」，点击「是」即可。
4. 或者在 VS Code 里直接打开这个文件夹，新建文件 `.gitignore`。

我们要先在项目下创建一个叫 `.gitignore` 的文件（没有后缀），然后把不想让 Git 跟踪的文件名填入里面（如 `notes.txt`），这时候再输入 `git status` 可以看到内容为：

```text
❯ git status
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore

nothing added to commit but untracked files present (use "git add" to track)
```

### 已被跟踪的文件怎么办

想忽略的文件之前被 Git 跟踪了，只写 `.gitignore` 不起作用，必须先把它从索引里移除，但保留磁盘上的文件。（以后补）

---

## 七、分支与合并

**分支**：`master` / `main` 都是分支的一个名称，始终在最新的 commit 上面，本质上是一个标签。`master` 和 `main` 是特殊的分支，通常情况下他们是作为整个项目的主分支，所以他们应该是可用的才行。

提交链条示例：

```text
添加待办页面 → 添加项目说明 → 使用深色主题 → Revert "使用深色主题" → 添加 .gitignore（master）
```

### 为什么用分支

要加的新功能：设置截止时间，对应的 commit 有三个：

1. 添加截止时间界面
2. 实现截止时间保存逻辑
3. 增加过期提醒

**解决方法**：基于当前稳定的 master 分支创建出一个新的分支，专门用来开发新功能，与之对应的三个 commit 都提交到这个新的分支上，这样 master 都在可用的状态下。在经过了测试之后再合并（将 master 标签往前移到最新处）。

### 创建与切换分支

```bash
# 创建分支
git branch 你想给分支起的名字
# 如：
git branch feature/due-date
```

> `feature` 意思是功能，`due-date` 意思是截止时间，分支名可以有 `/` 符号。

```bash
# 列出当前仓库里所有分支，检验分支是否创建
git branch
```

输出：

```text
  feature/due-date
* master
(END)
```

一个是 master 分支，一个是刚创建的分支；`*` 的意思是我们当前还在 master 上面（**创建分支和切换到另一个分支是两回事**）。

切换分支：

```bash
git switch 你要切换的分支
# 如：
git switch feature/due-date
```

回车后的输出：

```text
Switched to branch 'feature/due-date'
```

这样子太麻烦了，因此我们一般直接输入：

```bash
git switch -c feature/due-date
```

> `-c` 意思是 create，即创建分支，这句话就是说创建一个名叫 `feature/due-date` 的分支并且切到这个分支里面去。

### 合并与删除分支

现在文件夹并没有什么变化，我们来加点内容（三个 commit）：

1. 添加截止时间界面
2. 实现截止时间保存逻辑
3. 增加过期提醒

三个 commit 都提交完了之后我们就要合并分支了：

```bash
git merge 要合并的分支名
```

`git merge` 将别的分支合并到**当前所在**的分支上，因此我们要先回到 master 分支。例如：

```bash
git merge feature/due-date
```

合并之后原来新建的分支就没有什么用了，我们就可以将他删除掉：

```bash
git branch -d feature/due-date
```

> `-d` 是 delete（删除），这句话的意思是删除掉 `feature/due-date` 这个分支。

### 处理合并冲突

实际开发中可能会出问题，即冲突。比如现在我们手上有两个新功能要做，一个排序，一个一键完成，那么按照一个功能一个分支的理念……

假如我们现在有三个分支：`master`、`feature/complete`、`feature/two`。假如我们在 master 运行 `git merge feature/complete`（成功完成）之后再运行 `git merge feature/two`，这时候会报错：

```text
Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   index.html      （这个文件两边都改过）
```

**解释**：这是 `git status` 在合并冲突时的输出，表示 `index.html` 被双方都修改过、需要手动解决冲突；解决后执行 `git add index.html` 标记为已解决。

中间进行过两次合并，第一次是快进，第二次要 commit —— 为什么？因为解决合并冲突实际上是弄了一个新的 commit 来合并两边的代码。

### 补充说明

- 第二种情况（分支开发）中，master 分支始终保持在可用的状态，新功能在独立分支上开发、测试后再合并。

---

## 八、Rebase

**Rebase**：重新换一个地基。因为现实中产品的功能开发一般要很久的时间，并且有很多的 commit 提交，因此当 master 进行到一个新的地步时，我们的分支可以更新到 master 最新的 commit 版本，并当场解决冲突问题。

---

## 九、几个容易踩的坑

1. **`.gitignore` 要早写**：已经提交过的文件再加进 `.gitignore` 是无效的，需先 `git rm --cached 文件`。
2. **不要提交敏感信息**：密钥、`.env`、密码一旦推到远程，即使删除也留在历史里，必须用 `git filter-repo` 清理或直接作废密钥。
3. **`git reset --hard` 会真的删掉未提交的改动**，执行前先 `git status` 确认。
4. **团队公共分支不要 rebase / 强推**，会打乱别人的历史。
5. **提交信息写清楚**：推荐 `feat:` / `fix:` / `docs:` / `refactor:` 这类前缀（Conventional Commits 规范），方便生成变更日志。

---

## 十、未完成（以后补）

- rebase
- stash
- worktree
- GitHub（目前阶段不需要，以后在学）
