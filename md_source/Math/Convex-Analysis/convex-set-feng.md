# 凸集（参考冯德兴）

[toc]
</br>

**子空间**（和矩阵理论的定义一样）：
集合$M \subset R^n$，对加法和数乘运算封闭，即
$$
x,y \in M,\ \lambda \in R \rightarrow x+y \in M,\ \lambda x \in M
$$

**集合加法与数乘运算**（后面的运算会大量用到，集合不一定是子空间）：

加法
$$M+N=\{x+y|x \in M,\ y \in N\}$$
注意加法和并集不一样，应该想象为两个维度而不是两个集合相加。

数乘
$$\lambda M=\{\lambda x|x \in M\}$$

分配律：
$$
\lambda (M+N) = \lambda M + \lambda N
$$

$$
(\lambda + \mu)M \subseteq \lambda M + \mu M
$$
如何证明/如何理解？
