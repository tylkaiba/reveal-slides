---
title: reveal-slides 演示
theme: lins
width: 1200
height: 700
transition: none
---

<!-- .slide: data-background="#f4f6f7" -->

# reveal-slides 演示

副标题 / 汇报人 / 日期

Note: 开场自我介绍，一句带过。

---

# 目录

1. 第一部分：背景
2. 第二部分：数据
3. 第三部分：结论

---

## 基础语法

- 一行一个要点，用 `-` 或 `*` 开头
- **加粗**用两个星号，*斜体*用一个
- [链接文字](https://example.com)
- 行内公式 $E = mc^2$，独立公式：

$$
P = \frac{1}{2} \rho A V^3
$$

Note: 这是演讲者备注，按 S 键打开演讲者视图可见。

---

## 逐步出现（fragment）

要点可以逐个出现：

- <span class="fragment">第一条：先讲背景</span>
- <span class="fragment highlight-blue">第二条：蓝色高亮</span>
- <span class="fragment highlight-red">第三条：红色强调</span>

---

## 两栏布局

<div class="columns">
<div class="column">

### 左边

- 要点 A
- 要点 B

</div>
<div class="column fragment">

### 右边

- 对比项 1
- 对比项 2

</div>
</div>

---

<!-- .slide: data-background="#eef3f8" -->

## 章节分隔页

用 `# 标题` 单独一页作为大标题章节页。

---

## 图片与代码

![示意图](image.png)

```python
def hello():
    print("Hello, reveal.js")
```

---

# 谢谢

- 按 `→` / `空格` 翻页
- 按 `Esc` / `O` 看总览
- 按 `S` 打开演讲者视图
- 按 `F` 全屏
