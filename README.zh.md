# 五次非标量乘法下的端点接触阶

[English](README.md)

[阅读预印本（PDF）](paper/main.pdf) · [复现计算](REPRODUCE.md) · [继续完成 Lean 证明](CONTRIBUTING.md) · [复核论证](PROOF_GUIDE.md)

只允许做五次乘法时，一个多项式在区间两端能同时有多平坦？对于矩阵多项式，每次乘法都可能是代价高昂的矩阵乘法。

从 $1,x$ 出发，实系数线性组合不计成本，先前得到的任何结果都可以重复使用。设多项式以 $-1$ 和 $1$ 为不动点，令 $a$ 和 $b$ 分别为 $p+1$ 在 $-1$ 处和 $p-1$ 在 $1$ 处的零点阶数。接触容量 $\mathcal C_5$ 是乘积 $ab$ 的最大值。

[N. Sahraneshinsamani 的早期工作](https://github.com/snima/mf01-optimal-sign-budget/tree/aab84c537aafc713edabb1b67ca3ab1687d30202)给出了四次乘法下接触容量的精确值 60，以及五次乘法下的上界 238。本文构造了一个用五次乘法实现的单调多项式，在 Lean 中证明了上界 224，并提出一个更紧的上界论证供复核。

| 结果 | 本版本提供的证据 |
| --- | --- |
| $\mathcal C_5\ge156$ | 一个严格递增的 32 次多项式，两个端点的阶数为 $(12,13)$。精确有理数证书证明了存在性和单调性，另一次区间计算核验了该构造。 |
| $\mathcal C_5\le224$ | 对所有合规程序无条件成立的 Lean 定理 [`MF01.bound224`](lean/NLA/MF01/Bound224.lean)。 |
| $\mathcal C_5\le165<168$ | **有待复核的计算机辅助结论。** 论证使用下文链接的数学补充材料和精确证书。在 Lean 中仍有四种情形尚未排除。 |

确切最优值仍然未知。本工作处理[《数值线性代数中的公开问题》MF-01](https://github.com/ajt60gaibb/OpenProblemsInNLA/blob/main/matrix-functions-and-stability/MF-01/README.md) 的端点子问题。完整问题要求给出依赖于间隙和乘法预算的一致逼近界。由此不能得出有关优化器或训练速度的结论。

## 这些数字是怎么来的？

例如，$p(x)=(3x-x^3)/2$ 在两个端点处的一阶导数都为零，二阶导数都非零，因此阶数为 $(2,2)$，得分为 4。将一个多项式与其镜像 $-p(-x)$ 复合，得到的多项式在两端的阶数都为 $ab$。这就是定义中使用乘积的原因。

构造时令 23 个泰勒系数为零，再用压缩映射论证确认附近存在精确解。反过来，得分超过 165 就要求次数达到 32，于是每次乘法都必须使次数翻倍。从最后两次乘法倒推，可以得到一组代数约束，只需在有限多个阈值处检验。具体论证及其依赖关系见[证明指南](PROOF_GUIDE.md)。

## v1.3 预印本

[这篇 13 页的预印本](paper/main.pdf)保留了原有证明和两份附录。第 12 节介绍 v1.2 中已用 Lean 证明的部分结果。PDF 现已直接链接到本版本中修正后的补充材料和 Lean 文件。可以[从 LaTeX 重新构建](paper/BUILD.md)或[比较早期版本](CHANGELOG.md)。

## v1.2 的 Lean 进展

在 $(11,16)$ 情形下，Lean 已排除[七个例外参数值](lean/branch176/README.md)。这一分支以其得分 $11\cdot16=176$ 命名。只要约化后两个端点仍互异，且各自的函数值也互异，证明就适用于任意特征为 13 的域。

一个例子可以说明最后一步为何重要。当 $T=7$ 时，有一个点满足最初的六个方程，但[最后三个方程](lean/branch176/Last7.lean)排除了这个点。对于普通参数，仍需形式化证明大规模矩阵计算与多项式方程之间的联系。剩余值相等的情形也仍待解决。

## 沿用 v1.1 的内容

此前有两项针对端点阶数之和为 27 的检查，所依赖的文件未包含在 v1.0 中。[修正后的补充材料](supplement/cert_hankel27/README.md)补齐了缺失的数据，并给出了从方程重新生成这些数据的方法。现在无需编译 C++ 即可核验素域上的全部 39 个方程组。这次打包修正没有改动论文、上下界或 Lean 源文件。

## 初步核验

下载[带版本号的源码压缩包](https://github.com/Myles-Math-Research/mf01-five-products/releases/download/v1.3/mf01-five-products-v1.3.zip)并解压，在仓库根目录使用 Python 3.11 或更高版本运行以下命令。

```sh
python -B verify.py
```

Python 核验程序使用标准库。它核对记录的文件哈希值，依据原始系数检查各分支的输入，枚举极小序对，证明构造中有限多个不等式，并检查保存的例外纤维数据。它**没有**核验完整的上界论证。Lean 核验请参照[构建与重放说明](lean/branch176/README.md#reproduction)。[复现指南](REPRODUCE.md)介绍了如何重建大型多项式矩阵，以及哪些部分仍需数学复核。

要核验修复后的附录，请在全新的 Python 环境中运行以下命令。关于比对表格、检验恒等式和重新生成数据的区别，请参阅[核验层级与原生重建](REPRODUCE.md#hankel-and-rhs-appendices)。

```sh
python -m pip install -r requirements-appendix.txt
python -B verify.py --appendix
```

## 协助完成形式化证明

> *做 Lean 证明，我也需要一个可以依靠的人。*

已有证明 [`MF01.strict_four`](lean/NLA/MF01/StrictFour.lean) 表明，任何得分超过 165 的情形都必须满足四组必要条件中的一组。[`MF01.strict_probe`](lean/NLA/MF01/StrictProbe.lean) 给出了进一步的约束。这里的阈值是两个端点阶数的下界。

| 待解决的序对 | 可从何处入手 |
| --- | --- |
| $(10,17)$ | 核验如何归约到特征为 13 的普通情形，或探索特征为 17 的另一条路线。 |
| $(11,16)$ | 推导[求值列和六个行组合](lean/branch176/Matrix176.lean)，或处理剩余值相等的情形。 |
| $(12,14)$ | 从两项公共根检验推出矛盾，或核验取值互异时的消元过程。 |
| $(13,13)$ | 将端点间隙作为独立参数，处理平衡的六次多项式族。 |

欢迎贡献**小型 Lean 证明、独立数学复核和反例**。可以[选择一项任务](CONTRIBUTING.md)或[提交议题](https://github.com/Myles-Math-Research/mf01-five-products/issues/new/choose)。证明一条能复用的引理也很有帮助。

## 阅读与引用

- [英文预印本](paper/main.pdf)和 [LaTeX 源文件](paper/main.tex)。[初版预印本](https://github.com/Myles-Math-Research/mf01-five-products/releases/tag/v1.0)仍可获取。如需完整的 Hankel 数据，请使用 v1.1 或更高版本。
- [英文证明指南](PROOF_GUIDE.md)和[中文数学补充材料](supplement/STRICT168.md)。各情形的详细证明是上界论证的一部分。笔记中早期的数值界对应的是中间阶段。
- [Lean 包与存档的核验记录](lean/README.md)。本项目未声称已完成全部形式化或经过外部同行评审。
- [不列个人署名的引文](CITATION.bib)和[版本历史](CHANGELOG.md)。

OpenAI Codex 协助开展了数学研究、证明起草、核验程序编写、Lean 开发和编辑工作。这里的多种实现用于内部交叉核验。

## 许可

- 原创程序、Lean 源文件、示例代码和计算数据（包括 [Hankel 证书](supplement/cert_hankel27/)）采用 [MIT 许可证](LICENSE)。再分发副本或实质性部分时，请保留版权声明和许可声明。
- 原创稿件、LaTeX 文本、图和说明文字（包括 Markdown 文档）采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。请注明作品标题及版本，附上[来源](https://github.com/Myles-Math-Research/mf01-five-products/tree/v1.3)和许可证链接，保留已有署名并标明改动。
- [模板辅助工具](paper/STYLE-LICENSE)保留其 MIT 声明。[JMLR 官方样式文件](paper/BUILD.md#style-and-permissions)需另行获取，适用其自身条款。
- 第三方材料、引文和外部依赖仍适用各自原有的条款。项目许可证只覆盖我们的原创贡献。
