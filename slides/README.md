# 幻灯片同步目录

这个目录可以直接整体拷进任意网盘（金山文档 / OneDrive / 坚果云）做跨电脑同步。

## 这里放什么

每个子文件夹 = 一套演示文稿：

- `demo-reveal/` —— 完整语法示例，可直接构建预览
- `template/` —— 空白模板，做新演示时复制一份改名

每套演示**只需要维护 `slides.md`**（纯文本，几 KB）。如果有图片，在该演示文件夹里建 `images/` 放图，并在 slides.md 里用相对路径引用。

**不要**把 `index.html` 或 `_assets/` 放进同步盘 —— 它们是生成物，体积大且换电脑会失效。

## 新电脑怎么用

1. 把 `reveal-slides.zip` 解压到 `C:\Users\<用户名>\.workbuddy\skills\`（只需一次）
2. 把本目录从同步盘拉到新电脑
3. 对 WorkBuddy 说：「用 reveal-slides 把 slides/demo-reveal/slides.md 构建成幻灯片」
4. 自动生成 `index.html` + `_assets/`，双击即可演示

## 日常改稿

- 改内容：直接编辑对应目录的 `slides.md`，同步盘会自动推送到其他电脑
- 换电脑演示：说一句「用 reveal-slides 构建 XX」，几秒生成即可
- 详细多电脑方案见 skill 内 `references/multi-pc-sync.md`
