# dsh-soda-github-upload

[English](README.md) | **中文**

一个 **skill 包**：把「本地仓库推上 GitHub」的流程写成模型能照着做的操作手册，含实测踩到的坑。

它不提供工具、不监听事件 —— Host 侧的 `apply()` 是空的，作用全在 `skills/dsh-soda-github-upload/SKILL.md` 里。

## 它解决什么

「推到 GitHub」看起来是一行 `git push`，实际每次都会卡在同样的几个地方：

- 2021 年之后密码认证停了，`git push` 输密码必失败，得走 PAT + 凭据管理器
- 没有 `gh` CLI 时怎么用 API 建仓，token 从哪拿（**别写死**）
- **通过 API 写中文会变成一整串问号** —— 不是字体、不是缓存，回读 API 就是问号
- **中文文件名在 `git ls-files` 里是八进制转义**，拿它拼路径扫内容会静默漏扫（实测漏了 10 个文件还报了「干净」）
- 推之前该查什么：密钥 / 隐私数据 / 大文件 / 意料外的批量删除
- 推完为什么要打开网页看一眼：表格少个分隔行、相对链接断了，`git diff` 和本地检查都看不出来

## 内容

```
skills/dsh-soda-github-upload/SKILL.md   8 节：认证 / 推已有仓 / API 建仓 / 推前检查 / 命名约定 / 第三方项目标注 / 坑 / 完成后
```

## 安装

```bash
dsh plugin --profile <profile> add dsh-soda-github-upload
```

或者直接把 `skills/dsh-soda-github-upload/` 拷进 `~/.dsh/skills/`（skill 是热重载的，不用重启）。

> skill 目录必须是 `<root>/<name>/SKILL.md` 正好一层，且 frontmatter 的 `name` 等于目录名，否则整条 skill 被静默丢弃。

## 说明

文里的账号、路径都用 `<your-account>` 之类占位，换成自己的就能用。经验和坑来自实际发布几个 DSH 插件时踩的，不是从别处抄的结论。

## 作者其他项目

- [dsh-soda-authoring](https://github.com/Ambulr/dsh-soda-authoring) —— DSH 插件 / skill 制作手册（写什么）
- [dsh-soda-download-radar](https://github.com/Ambulr/dsh-soda-download-radar) —— DSH 下载雷达（下载进度胶囊 + 慢速报警）
- [dsh-soda-todo-nag](https://github.com/Ambulr/dsh-soda-todo-nag) —— DSH 的 todo 纪律守卫
- [soda-memory-seed](https://github.com/Ambulr/soda-memory-seed) —— 给 AI 代理的记忆框架
- [soda-persona-seed](https://github.com/Ambulr/soda-persona-seed) —— DSH 通用底层人格 + 基本记忆

## License

MIT
