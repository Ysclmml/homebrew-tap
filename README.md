# Ysclmml Homebrew Tap

这是 [NoteSpace（笔记空间）](https://github.com/Ysclmml/notespace) 的个人 Homebrew 安装源，适用于 Apple Silicon Mac。

[0.3.0 发布说明与下载](https://github.com/Ysclmml/notespace/releases/tag/v0.3.0) · [使用说明和截图](https://github.com/Ysclmml/notespace#readme)

NoteSpace 直接读写本地 Markdown 文件。可在多个工作区之间切换，分屏对照笔记和代码，在正文中查看表格、公式与 Mermaid 流程图。

## 安装

首次使用先添加安装源。

```sh
brew tap ysclmml/tap
```

然后安装 NoteSpace。

```sh
brew install --cask ysclmml/tap/notespace
```

应用采用 ad-hoc 签名，尚未通过 Apple 公证。此安装源会移除 NoteSpace 应用包的下载隔离标记。请确认信任仓库和发布者后再安装。

## 升级

先保存文档并退出 NoteSpace。直接升级会保留书签、设置和本机历史版本，无需先卸载。

```sh
brew update
brew upgrade --cask ysclmml/tap/notespace
```

## 卸载

先保存文档并退出 NoteSpace。

```sh
brew uninstall --cask ysclmml/tap/notespace
```

普通卸载会移除应用，并将设置、最近记录、书签、本机历史版本和缓存移入废纸篓。工作区内的笔记和图片会保留。

确认不再使用这个安装源后，可移除它。

```sh
brew untap ysclmml/tap
```
