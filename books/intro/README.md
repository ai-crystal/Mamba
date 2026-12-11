# 入门版

> 故事与直觉

这本书讲的是同一条线上七个模型的来龙去脉：HiPPO、LSSL、S4、S5、Mamba、Mamba-2、Mamba-3。它们都在回答同一个问题，怎样把很长的历史压进一个固定大小的状态，同时把该记的东西记住。

全书不推公式。每一步都按同一顺序讲：上一代卡在哪里，这一代换了个什么问法，代价落在哪。读完能判断这些模型各自适合什么场景，也知道每个结论该回哪篇论文去查。

共 16 章 · 129 页

[从第 1 章开始](chapters/ch01.md)　·　<a href="https://ai-crystal.github.io/Mamba/output/v1-intro.pdf" target="_blank" rel="noopener" data-router-ignore>下载本册 PDF</a>

## 怎么读

第一篇摆问题，三种记忆方式各自的代价。第二篇把记忆写成数学，落到一个统一的层，再把它算动、并行化。第三篇讲选择性怎么让模型学会挑内容记，以及 Mamba-2、Mamba-3 各自补了什么。第四篇讲混合架构和选型。

想直接看结论，读第 1、4、10、11、13、16 章。想顺着来龙去脉走，按顺序读。

## 目录

- [前言](front/preface.md)
- [第 1 章　三种模型，三种记忆方式](chapters/ch01.md)
- [第 2 章　一个状态能记住多少](chapters/ch02.md)
- [第 3 章　注意力的代价](chapters/ch03.md)
- [第 4 章　把记忆变成一个数学问题](chapters/ch04.md)
- [第 5 章　从连续到离散](chapters/ch05.md)
- [第 6 章　一种层，三种身份](chapters/ch06.md)
- [第 7 章　让不可能的计算变得可能](chapters/ch07.md)
- [第 8 章　简化到几行代码](chapters/ch08.md)
- [第 9 章　把递推并行化](chapters/ch09.md)
- [第 10 章　固定压缩的极限](chapters/ch10.md)
- [第 11 章　让参数学会看输入（Mamba）](chapters/ch11.md)
- [第 12 章　让显卡愿意跑](chapters/ch12.md)
- [第 13 章　矩阵视角：SSM 就是注意力](chapters/ch13.md)
- [第 14 章　补上两块短板（Mamba-3）](chapters/ch14.md)
- [第 15 章　混合架构：为什么还留着注意力](chapters/ch15.md)
- [第 16 章　怎么选，往哪走](chapters/ch16.md)

---

[返回系列首页](../../README.md)
