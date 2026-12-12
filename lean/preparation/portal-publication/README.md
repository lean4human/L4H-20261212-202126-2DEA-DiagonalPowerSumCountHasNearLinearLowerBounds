# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős and Graham’s near-linear lower bound question for sums with as many terms as the exponent

## Original statement

    For every positive integer $k$ and every real $\varepsilon>0$, is it true that $$f_{k,k}(x)>x^{1-\varepsilon}$$ for every sufficiently large $x$?

## Source or original work

    Erdős and Graham, Old and New Problems and Results in Combinatorial Number Theory (1980), Section 5, p. 45.

## Definitions and assumptions

    For positive integers $k,m$ and a nonnegative integer $x$, let $f_{k,m}(x)$ be the number of distinct nonnegative integers $n\le x$ such that $n=a_1^k+\cdots+a_m^k$ for some $a_1,\ldots,a_m\in\mathbb{Z}_{\ge 0}$. Zero summands and repeated summands are allowed.

## Source attribution

Authors: Paul Erdős, Ronald L. Graham

Location: Section 5, p. 45, first displayed lower bound in the paragraph defining the power-sum counting function

Edmund Landau’s two-square asymptotic settles exponent two. Trevor D. Wooley’s lower bound for three cubes gives a partial range of exponents in this question.

Previous manuscript commit: `a41f6f63a618aca878f1ec7100d2916bdfebbb73`

## 中文题名

埃尔德什与格雷厄姆关于加项数等于幂指数的幂和计数下界问题

## 中文题面

对每个正整数 $k$ 和每个实数 $\varepsilon>0$，是否对所有充分大的 $x$ 都有 $$f_{k,k}(x)>x^{1-\varepsilon}$$？

## 中文假设

对正整数 $k,m$ 和非负整数 $x$，令 $f_{k,m}(x)$ 为满足 $n\le x$ 且可写成 $n=a_1^k+\cdots+a_m^k$ 的不同非负整数 $n$ 的个数，其中 $a_1,\ldots,a_m\in\mathbb{Z}_{\ge 0}$。允许零加项和重复加项。

## 中文来源说明

埃尔德什、格雷厄姆，《组合数论中的新旧问题与结果》（1980 年），第 5 节，印刷页第 45 页。
