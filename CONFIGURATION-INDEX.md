# 配置与备份索引

更新于 2026-12-04。

[GitHub](https://github.com/ZHT0711) 用于软件项目开发；日常配置与资料备份集中在 [Codeberg](https://codeberg.org/skowosy)。Emacs、Neovim 和 Rime 的个人配置在两个平台都保留。

## 编辑器与输入法

| 配置 | GitHub | Codeberg |
| --- | --- | --- |
| Emacs | [.emacs.d](https://github.com/ZHT0711/.emacs.d) | [.emacs.d](https://codeberg.org/skowosy/.emacs.d) |
| Neovim | [nvim.config](https://github.com/ZHT0711/nvim.config) | [nvim.config](https://codeberg.org/skowosy/nvim.config) |
| Rime / zamo | [zamo](https://github.com/ZHT0711/zamo) | [zamo](https://codeberg.org/skowosy/zamo) |

两个平台的保留副本已核对分支和提交 ID；目前未配置持续自动同步。

2026-12-04 已发布 Neovim 的双向系统剪贴板修复，更新终端 / Shell 配置与 OpenCode 的 Windows 快照。Emacs 与 Rime / zamo 的两平台提交已核对为最新；Rime 保留远端更新的词库。私有编辑器配置与代理资料备份也已更新，恢复说明位于各自仓库 README。书源未找到新的独立本机来源，保留已有内容。

## 已迁移至 Codeberg

| 内容 | 当前地址 | GitHub 历史存档 |
| --- | --- | --- |
| 终端、Shell、主题与 Windows/WSL 配置 | [alacritty.config](https://codeberg.org/skowosy/alacritty.config) | [已归档](https://github.com/ZHT0711/alacritty.config) |
| OpenCode 配置及配套插件 | [opencode-config](https://codeberg.org/skowosy/opencode-config) | [已归档](https://github.com/ZHT0711/opencode-config) |
| 阅读书源备份 | [booksource](https://codeberg.org/skowosy/booksource) | [已归档](https://github.com/ZHT0711/booksource) |

私有配置仍保持私有。登录 Codeberg 后，可在自己的仓库列表中查看。

## 日后更新

已经归档的 GitHub 配置库保留历史，后续更新推送到对应的 Codeberg 仓库。

例如，在已有的终端配置本地仓库中切换默认远程地址：

```sh
git remote set-url origin https://codeberg.org/skowosy/alacritty.config.git
git remote -v
```

为保留双平台的配置添加另一个远程地址，例如 Emacs：

```sh
git remote add codeberg https://codeberg.org/skowosy/.emacs.d.git
git push codeberg main
```

Codeberg 的本地 Git 写入需要自行配置其 HTTPS 凭据或 SSH 公钥。网页上的登录状态不会自动替代命令行认证。

本索引只列出公开仓库。完整的个人迁移记录和私有仓库地址保存在本机 `Documents/forge-migration-20261204/配置迁移索引.md`。
