---
layout: post
title:  弦论学习中的两个基础问题
categories: [physics]
tags: [hep-th]
comments: true
---

至少我最开始在学习弦论的时候一直疑惑两个问题，第一是Polchinski的书上面的Riemann-Roch定理为什么和数学书上的版本看起来那么不一样？第二是明明弦论课本都是从Nambu-Goto作用量出发，然后突然引入一个量子化方便的Polyakov作用量，人们很容易接受经典层面上两者一致，但是凭什么说我们也相信量子化之后的理论也是一样的？特别是凭什么Polyakov路径积分就是弦论的on-shell振幅？本文针对上面的问题简要谈谈我的想法。

<!--more-->

我首先对第二个问题进行简单的阐述，然后详细说明一下第一个问题

# Polyakov作用量为什么是on-shell振幅？Polyakov作用量和Nambu-Goto作用量量子层面上是否等价？

当然对于这个问题你可以说就是弦论的定义哲学问题，不必深究，但是我觉得或许要回到弦论的最初建立的历史进程来看，最早弦论就是在光锥里面进行量子化的，至少Nambu-Goto作用量在光锥量子化的时候其实没太大问题，并不是说有根号我们一定就不知道怎么处理。特别是早在GSW都还没写完的年代，微扰弦理论就发展的很充分了，而我觉得要理解弦振幅本身最好的还是得看弦场论，从Nambu-Goto作用量出发，在光锥坐标下进行二次量子化得到light cone string field theory实际上在当时是非常成熟的。对于这方面的介绍我自己肯定抄书也抄不明白，建议读者直接看一手资料，比如Giddings的讲义[Fundamental Strings](https://inspirehep.net/literature/265804)。

特别精彩的是在light cone string field theory里面，弦的二次量子化之后得到的SFT可以写成一个cubic的形式（即便是闭弦）：
$$
I_{LC}=\int d\tau\left[\frac12\Phi^\dagger\left(2i\alpha\frac{\partial}{\partial\tau}-H_0\right)\Phi-\frac1{3!}\left(\Phi^\dagger V\Phi\Phi+\Phi^\dagger\Phi^\dagger V\Phi\right)\right]
$$
其中的三顶点其实就是描述一根线分裂成两根弦的delta函数罢了：
$$
V[X_1^i(\sigma),\alpha_1;X_2^i(\sigma),\alpha_2;X_3^i(\sigma),\alpha_3]=\left(\prod_{\beta=1}^{3}\int_0^{\pi|\alpha_\beta|}ds_\beta\right)\delta(\alpha_1+\alpha_2-\alpha_3)\cdot\Delta[X_1^i(\sigma+s_1)-X_3^i(\sigma+s_3)]\Delta[X_2^i(\sigma+s_2)-X_3^i(\sigma+s_3+\pi|\alpha_1|)].
$$
既然是场论，我们就能用路径积分写出他的传播子，一样画费曼图写出顶点，只不过这个时候费曼图的拓扑更复杂，这个时候叫Mandelstam图，原先场论里面位置空间Feynman rule的那些积分也变成了对黎曼曲面moduli space的积分。振幅也能直接用正则量子化微扰展开的方式去定义。最后其实我们照样能用路径积分的语言写下这个light cone formalism的振幅的路径积分表达式。特别是Nambu-Goto弦其实在我们选定了光锥规范的情况下，对应的SFT的作用量已经是很类似于Polyakov作用量的形式了，可以看前面我们写的式子是不带根号的。

所以本身在light cone SFT里面表达的弦振幅就是和Polyakov路径积分非常相似的形式，而需要证明的只是模空间的参数化是一致的，模空间的measurement是一致的，特别是两个理论最后路径积分都是在无穷远处的in和out state固定作为路径积分的边界控制进行积分，在CFT的语言下这等价于世界面上顶角算符的插入，而我们需要证明这两个理论顶角算符的关联函数是一致的，这可以用light cone和协变量子化之间的顶角算符的explicit关系，也就是DDF formalism解决。

light cone SFT目前已经沉寂了，上次去京都开会开听说那里有个老教授做这个，不过快退休了。当然这一套本身也就是京都派建立起来的。希望后面我能找到一篇文献详细说明里面的历史来龙去脉。

# 物理上说的Riemann-Roch定理是本尊还是简单推论？

（未完待续）

至于物理学上到底是什么时候大家把数学上Riemann-Roch定理的一个简单推论都叫做是Riemann-Roch定理的就不得而知了，我还并未查阅相关老文献。
