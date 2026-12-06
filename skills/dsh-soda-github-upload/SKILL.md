---
name: dsh-soda-github-upload
description: >-
  Push a local repo to GitHub or create a new repo via the API. Use when the user
  says 传到 GitHub / 推到 GitHub / 发布到 GitHub / 建个仓库 / 传上去 /
  git push 报认证失败. Covers PAT auth via credential manager, repo creation,
  pre-push safety checks (secrets, privacy, large files), and conventions.
---

# GitHub 上传

> 一份把「本地仓库推上 GitHub」走通的固定流程，含实测踩到的坑。账号相关的部分用 `<your-account>` 占位，换成自己的。

## 认证

- `git config --global credential.helper` → Windows 上是 `wincred`，token 存在凭据管理器里，`git push` 不用每次输密码。
- 验证凭据在不在：

  ```powershell
  $fill = "protocol=https`nhost=github.com`n`n" | git credential fill
  ```

  能回出 `username=<your-account>` 就是通的。

- **密码认证 2021 年就停了**，`git push` 输密码必失败。token 没了就重新生成（classic，勾 `repo`），再存进去：

  ```powershell
  "protocol=https`nhost=github.com`nusername=<your-account>`npassword=<token>`n`n" | git credential approve
  ```

- token 永久有效，别贴到代码、issue、日志里；泄露就去 Settings → Developer settings 撤销。

## 推已有仓库

```powershell
cd <仓库>
git add -A
git commit -m "..."
git remote add origin https://github.com/<your-account>/<repo>.git   # 已有则 set-url
git push -u origin main
```

## 建新仓（没有 gh CLI 也能建）

用 API，token 从凭据管理器取、别写死：

```powershell
$fill = "protocol=https`nhost=github.com`n`n" | git credential fill
$tok = ($fill | Where-Object { $_ -like 'password=*' }) -replace '^password=',''
$body = @{ name='<repo>'; private=$false; description='' } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri 'https://api.github.com/user/repos' `
  -Headers @{ Authorization = "Bearer $tok" } -ContentType 'application/json' -Body $body
```

或者直接在网页建。**推公开仓之前问一句**（那是往外发数据）。

### ⚠️ 通过 API 写中文会变成问号

`-Body $中文串` 会按单字节发出去，仓库 description 落盘就成了 `AI ????????:????`，页面上是一整串问号。**不是字体问题、不是缓存** —— 回读 `GET /repos/...` 拿到的就是问号。文件本身没事（git 走二进制），坏的只有通过 API 写的字段。

修法：body 先转 UTF-8 字节再发。

```powershell
$desc = '中文描述'
$json = @{ description = $desc } | ConvertTo-Json -Compress
$bytes = [System.Text.Encoding]::UTF8.GetBytes($json)
Invoke-RestMethod -Method Patch -Uri 'https://api.github.com/repos/<your-account>/<repo>' `
  -Headers $h -ContentType 'application/json; charset=utf-8' -Body $bytes
```

建仓时同理。**写完回读一次** `$r.description`，确认中文还在、问号是 0 个，再报完成。

## 推之前必须查（漏一个就出事）

1. **密钥 / 凭据**：`git status --short` 里不能有 `.secrets/`、`.credentials.yaml`、cookies、token。
2. **隐私数据**：聊天记录、个人文档、带登录态的浏览器 profile —— 一律不推。
3. **大文件**：>100 MB GitHub 直接拒，>50 MB 会警告。先看 `.gitignore`，必要时 `git lfs`。
4. **意料外的改动**：`git status` 里有没有批量删除 / 重命名（搬过目录的项目最容易漏）。

## 仓库命名

一套好用的前缀约定（是否照抄随意，关键是**六处一起改**）：

```
dsh-<作者>-<功能>    跟 DSH 绑的插件
<作者>-<项目>        跟 DSH 无关的框架 / 方法论
```

- **改名要六处一起改**，少一处就出现「仓库叫 a、包里叫 b」：仓库名 / `package.json` 的 `name` / `cordis.patch.yml` 的 `name` / `index.js` 的 `export const name` / skill 目录名与 frontmatter `name` / README 标题与 `LICENSE` 署名。
- 仓库 README 底部放一个「作者其他项目」互链区（**别把自己列进去**），互相带流量。
- 改名后 GitHub 会自动重定向旧链接，所以改名比新建便宜。

### 起名先查重

DSH 生态的常见名字基本都被占了：

```powershell
# GitHub：搜仓库名里的关键词
https://api.github.com/search/repositories?q=<名字>+in:name&per_page=5
# npm：404 = 可用，200 = 有人了
https://registry.npmjs.org/<包名>
```

实测撞过的：`dsh-plugins`（3 个仓库）、`dsh-plugin-authoring`（2 个 + 1 个 guide）、`dsh-skill-authoring`（2 个仓库 + npm 0.1.1）、`dsh-plugin-handbook`（5 个仓库 + npm）。「插件编写手册」这个赛道尤其挤，同类至少 7 个。

## 第三方项目 / 改造版（发布前必看）

**基于现成开源项目改的，一律标注，不许当自研发。**

- 三处都要写：作品台账的「发布状态」标 **非自研**、作品卡加「归属」行、README 顶部写清**上游仓库 + 我们改了哪几处**。
- 查证方法（别靠印象）：`git remote -v` 看来源 → `git rev-parse --is-shallow-repository` 看是不是浅克隆 → `git diff` 看本地真改了几个文件几行。
- 实测翻出来过的两件：一个浅克隆只补了 31 行懒加载逻辑；另一个 `prune.mjs` / `SKILL.md` 跟上游一模一样、`guard.ps1` 只差 1 行。
- **该做的是给上游提 issue / PR**，不是另开仓库挂自己名字。
- 顺带一条：**别人 README 里的成绩不许抄成自己的验证结果**（「整书 1496 章」这种就是抄来的）。

## 发布包的 README 中英双语

**每个发布仓：`README.md` 英文、`README.zh.md` 中文，两个文件顶部互相加一行语言链接。**

市场条目描述本来就是 en/zh 双语，仓库也得对得上 —— 点进去满屏中文会把国际用户挡在门口。中文版留给作者和中文读者。

- 顶部语言行：
  ```
  **English** | [中文](README.zh.md)
  ```
- **`package.json` 的 `files` 里要加 `README.zh.md`**，否则 npm 包里没有中文版。
- 英文版不用逐字对照翻译，把「是什么 / 装法 / 用法 / 边界与坑」写清楚；中文版保持原来的完整内容。
- 推完打开网页点一下两个语言链接，确认能跳（相对链接写错不会有任何报错）。

## 提市场 PR 之前先过四条

以 `awesome-dsh-plugin` 为例，PR 模板的 checklist 就是硬条件，缺一条 CI 红或被维护者打回：

1. 仓库**创建满 1 天**（看仓库 `created_at`，不是发布包的时间）
2. 仓库有 **`dsh-plugin` topic**
3. `package.json` 声明 **`dsh.bundle`**（只有 `dsh.client` 装不上）
4. `category` 在清单里：`agi ui usage theme model identity session memory tools wsl browser vision voice docs skill workflow git notify dev security remote market fun`（主题 / 皮肤用 `theme`）

**不符合就先别提** —— 提上去也要撤。撤 PR：`PATCH /repos/{owner}/{repo}/pulls/{n}` + `{"state":"closed"}`；重提：从 fork 的 `main` 拉分支 → `PUT /contents/data/plugins/owner__repo.yml` → `POST /pulls`（`head: "<user>:<branch>"`）。

### 一项目一 PR

有几个项目就提几次，**一个 PR 只放一个 entry**。两个坑一起踩过：

- **分支必须从刚同步的上游 `main` 拉**，不要从自己别的项目分支上切。实测：两个分支都是从「Add 另一个插件」的提交上切的，那个插件的 entry 跟着进了两个 PR，`Submission gate` 因为它的仓库没满 1 天把两个 PR 一起判红。
- 同名 entry 在两个 PR 里各一份，先合并的带进去，后合并的会撞车。多出来的条目用 `DELETE /repos/{owner}/{repo}/contents/<path>`（带 `sha` + `branch`）删掉，PR 会自动更新，不用关掉重开。
- **fork 的 `main` 自己也可能是脏的**：撤掉 PR 时，那个提交还留在 fork 的 main 上。先比 `fork main` 和上游 main 的 sha；不一致就 `PATCH /repos/{fork}/git/refs/heads/main {"sha":<上游main>,"force":true}` 重置，或者直接用上游 main 的 tree 走 Git Data API 重建分支（blobs → trees(`base_tree`) → commits(`parents`=上游 sha) → PATCH ref 带 `force`）。

两个文件名坑：贡献指南是 **`contributing.md`（小写）**，不是 `CONTRIBUTING.md`；列表数据在 **`data/plugins/owner__repo.yml`**，README 由脚本生成、**不要改 README**。

## 坑

- **历史很大的仓库别整个推**；只推要发布的子目录（拷到干净目录 `git init`）。
- 提交身份：全局没配时，仓库级配置会写本机用户名和邮箱；新仓要么配 `user.name/email`，要么用 `--author`。
- 公开仓的 commit email 会公开，不想暴露就用 GitHub 的 noreply 邮箱（`<id>+<name>@users.noreply.github.com`）。
- **中文文件名在 `git ls-files` 里是八进制转义**：`"\346\250\241\346\235\277/..."`。拿 `ls-files` 的输出去拼路径扫内容，中文目录会被**静默漏扫**（实测漏了 10 个文件还报了「干净」）。要用 `git -c core.quotePath=false ls-files`。
- **推完打开仓库页看一眼渲染**：表格缺分隔行、相对链接断、图片不显示 —— `git diff` 和体检都看不出来，只有网页能看出来。实测栽过一次：四行表格少写分隔行，GitHub 直接把四行挤成一段。

## 完成后

- 记一条工作日志（推了哪个仓、是否公开）。
- 更新自己的作品台账里对应项目的发布状态（未发布 → 已发布）。
