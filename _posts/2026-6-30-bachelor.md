---
layout: post
title:  本科毕业论文修正帖
categories: [physics]
tags: [hep-th]
comments: true
---

本科毕业一年了，在这一年里对场论和弦论的理解也发生了很多变化。所以以前写的本科论文里面就存在不少幼稚甚至是错误的地方。由于学业繁忙所以不太想再对毕业论文进行更新，但是本着对自己写的内容负责的态度，感觉如果不写一个勘误还是说不过去。本文的目的就是集中一些我目前已经发现的错误，并尝试修改表述。

但是学习的过程就是反复迭代的过程，所以我也并不保证这个修正之后的表述一定是对的，或许以后出一个勘误的勘误也不是不可能。

<!--more-->

# 勘误

## $\S$ 4.5.1 (page 47)

在第一段我说了下面的一句话：

> 但是，观察自旋场 OPE， 我们发现 R 部分并不是一个自由 CFT，也就是说 OPE 得到的结果仍然包含场算符。

上面的话当然完全是错误的，不管你怎么argue，至少RNS弦论，上面的CFT肯定是自由费米和自由boson[^2]。我这句话其实重点是想说不能吧spin field当作自由场来用wick定理，所以计算关联函数的时候会复杂不少。然而我不想讲bosonization，因为那个时候我对这个理解的不深。我回忆了一下当时我写下这句话多少受到大黄书的影响，因为大黄书讲CFT很少提Lagrangian本身，这当然是CFT很重要的特性，不必要Lagrangian表述。但是这也导致大黄书在讲什么是自由CFT的时候强调OPE自由，也就是OPE后是常数，不继续带field。这句话多少程度上会导致一些误解，我们更应该说对理论的**基本场**OPE自由，因为即便是自由boson，显然顶角算符之间的OPE就不是自由的。这里一样的spin field是一个twist之后的场，并非基本场，你用bosonization就能看出确实还是自由的。

但是pure spinor string，他的CFT因为需要impose pure spinor条件，所以确实非自由，这也是一个当今pure spinor计算中很麻烦的地方。这部分我也并没有理解的很清楚，建议问晨哥。

## $\S$ 5.2.2 (page 55)

在这一节的最后我总结了下约束体系的量子化，对于第一类约束那里我漏掉了一点。我说第一类约束看作是态空间上的强条件：


$$
\hat \phi\ket{\mathrm{phys}}=0
$$


这句话没有问题， 第一类约束对应规范变换的生成元，所以你量子态的意义上加强条件相当于经典相空间商掉规范变换。微妙的地方在于往往还会剩下一些$\ket{\mathrm{null}}$的态，和物理态decouple，所以也需要去掉。这个小问题我当时忘了说，但是也非常重要。

## $\S$ 2.1.3 (page 6)

这个接上一条，注意弦论的covariant量子化确实就是很标准的第一类约束写成virasoro条件：


$$
\hat T\ket{\mathrm{phys}}=0
$$


我说这个条件和Gupta-Bleule 量子化方法里面impose的条件很像，但是注意其实Gupta-Bleule 量子化里面的并不是我们这里说的第一类约束作为态空间上的条件的标准Dirac量子化方法。因为它impose的是下面的方程：[^1]


$$
(\partial_\mu A^\mu)^{(+)}\ket{\mathrm{phys}}=0
$$


这是impose的somehow一个gauge fixing的方程，而不是第一类约束，当然确实和Virasoro条件那里的是类似的，但是有这个微妙性要注意。

但是反过头来我又没说错，首先我们为何在QED实现Dirac量子化的时候要用Gupta-Bleule 量子化？当然你从现代意义上说可以看作是BRST量子化前身，但是重点在于为什么我们要impse这个规范固定条件呢？而不是第一类约束条件？因为在QED里面第一类约束实际上是Gauss law，他不是covariant的，所以你impose得话就会破坏covariant条件。到了弦论这边，$T_{ab}=0$确实是第一类约束也确实covariant。但是，这里又要注意了，现在我们仔细看一下Gupta-Bleule 量子化是怎么impose条件的，他是只impose了正频部分！而virasoro条件实际上注意到我们也是impose了$L_{n\geq 0}$的部分！为什么？弦论这边注意到$L_m\sim \sum:\alpha_{m-n}\alpha_n :$[^3]。如果$m\geq0$，正规排序后始终是$\alpha_{n\geq 0}$先作用在态上，但是如果$m<0$，会存在$\alpha_{m<0}\alpha_{n<0}$这种，而我们知道它作用在态上不能是0。所以如果负频率部分也impose，会把物理态也砍了。

这其实是在告诉我们理解Dirac量子化第一类约束条件的时候是很微妙的，不少情况下必须refine这个条件才能用，而不能机械式的理解，而约束体系量子化本身到现在也是个很麻烦的问题。

## $\S$ 2.4 (Page 13)

这一节的开头我区分了一下弦论里面的真空（能量最低的态）$\ket{0}$以及CFT里面的$SL(2,\mathbb{C})$不变真空$\ket{1}$。但是我在定义$SL(2,\mathbb{C})$不变真空的时候似乎有些滥用记号，$(2.60)$让人容易误以为每一个初级场都有一个相应的真空，这显然是不对的。真空是唯一的（至少对于一般考虑的simple理论是这样）。首先先澄清一下一个群论记号的惯有误用，我这里考虑的只有chiral的部分，所以实际上真正的$SL(2,\mathbb{C})$不变真空应该是$\ket{1,1}=\ket{1}\otimes\ket{1}$，这里定义全纯的部分不变真空为在global conformal变换下不变的真空，也就是在$L_{0,\pm1}$作用下不变，所以这个时候应该叫$PSL(2,\mathbb{R})$不变真空：

$$
L_0\ket{1}=0,\quad L_1\ket{1}=0,\quad \quad L_{-1}\ket{1}=0
$$

对于幺正的理论，第一个条件其实就是要求能量最低，所以一般对于不含鬼的理论$\ket{0}\cong\ket{1}$。第二个很好理解可以看作是一个primary的要求。第三个有些费解，但是实际上如果我们认为$\ket{1}$是primary的，那么$L_{-1}\ket{1}$也是primary！因为：

$$
L_nL_{-1}\ket{1}=[L_n,L_{-1}]\ket{1}=(n+1)L_{n+1}\ket{1}=0,\quad n>0
$$

所以实际上这个时候$\ket{1}$生成的是一个退化表示！而$L_{-1}\ket{1}=0$就是我们在处理退化表示，比如minimal model那个时候惯用的模去物理上decoupling的null state的作用。不过这并非是说(2.60)就错了，实际上$L_{-1}$生成平移变换，可以用这一点再加上$L_{-1}\ket{0}=0$说明$\phi(z)\ket{0}$在$z=0$处正则，而这正是态-算符对应说的：

$$
\ket{\phi}:=\phi(z)\ket{0}
$$

然后再利用正则性以及$\phi$的模展开得到(2.60)。注意这里的讨论完全是general的，不要求$\phi$是primary。

## $\S$ 3.4.1(page 23)

我觉得弦论学习的时候有两个地方最开始让我很困惑，第一个地方是为什么有无积分和积分顶角算符两种等价的物理态插入方式，这一点在我理解on-shell振幅的黎曼曲面moduli积分具体构造之后明白了；第二个类似的就是到了超弦，为什么我们会有不同的picture number去构造同一个物理的on-shell vertex operator？显然我这一节想对这一点进行一些评注，但是当时的想法还非常稚嫩，所以现在看来很naive。

首先对于on-shell的顶角，重点就在于$e^{-q\phi}$把$\beta\gamma$ Fock space分成了很多个picture对应的sector，可以在每个sector里面单独做BRST上同调得到$\mathcal{H}^{(q)}$，而不同的picture对应的BRST上同调是同构的，他们之间可以用PCO联系，而且在我的毕业论文里面也强调了这个PCO插入确实最终可以看作是世界面上的超对称性，manipulate不同的picture对最终的on-shell振幅产生影响。另一方面，我们可以认为PCO或者说$G_{-1/2}$[^4]联系的两个态$\ket{\phi}$和$\ket{\psi}$构成一个superfield $\ket{\phi}+\theta\ket{\psi}$。类似bosonic string那里bosonic moduli积分$\int dz$对应的积分顶角算符$V$和无积分顶角算符$cV$，我们可以把$\ket{\psi}$对应看作fermionic moduli积分$\int d\theta$对应的积分顶角算符，而$\ket{\phi}$看作是无积分顶角算符。

首先复习下bosonic string振幅，那里我们从Riemann-Roch定理要求ghost number数目一定，然后你就可以book keeping地去决定多少个积分顶角算符多少个无积分顶角算符插入。另一方面你可以把puncture的位置本身也看作是黎曼曲面moduli的一部分，这个时候对于一个moduli所有的顶角都已经fix了$z$，所以插入的都是无积分顶角$cV$，这样的话其实自动就会根据Beltrami微分的插入得到有多少个$b$的插入从而把$c$给抵消，你会发现刚好会给出从book keeping读出的无积分顶角个数以及留下的积分顶角个数，然后再先把puncture的位置积分掉，前面因为$b$的插入转换而成的$V$这个时候就变成了积分顶角算符$\int dz V$。而剩下的没有被转换的无积分顶角算符就可以被解释成被FP后残留的conformal killing vector被固定了。

接下来就是完全平行于bosonic string的讨论[^5]，puncture的位置升级为$(z,\theta)$，只是这个时候$b$的插入会变成插入PCO从而，改变picture，而且这等价于$\theta$-无积分到积分顶角算符，而这正好根据他们被super current联系所以在振幅上是同一个物理态的不同representative。所以PCO的插入可以看作是在super-Riemann surface的moduli space上积分自然引入的东西。但是另一方面super-Riemann surface的moduli space概念上subtleties要多得多。比如Sen-Zwiebach `2405.19421`本身讨论超弦振幅的时候还是在用黎曼曲面的moduli spcae，只是多一个显式记录PCO插入的vertical bundle [^ 7]。更多关于超黎曼曲面的内容如果懂日语的话可以看[大森寛太郎的硕士论文](http://www2.yukawa.kyoto-u.ac.jp/~hamanaka/ohmori_k14.pdf)。Witten也写过一篇长文专门介绍`1209.5461`。

另一方面，这个并不能解决$\mathcal{H}^{(p)}$内部存在的另一个degenerate，注意到$\gamma_0$在R sector存在，是bosonic的，所以可以作用任意多次，其次它既不改变，虽然改变ghost，但是我们可以用别的鬼场补偿，让总的ghost为1，也就是说最后general的态应该是$\ket{\Psi}=\sum\gamma_0^n\ket{\psi_n}$。那么为什么我们从来没有在弦论教科书上看到过这个$\gamma$作为顶角算符的一部分出现呢？BBS p.144上是这么写的：

> Without going into details, let us just give a hint about how this is handled. The degeneracy due to the $\beta_0\gamma_0$ Fock space is interpreted as giving infinitely many equivalent descriptions of each physical state in different *pictures*. There is an integer label that characterizes the picture, and there are *picture-changing operators* that enable one to map back and forth between adjacent pictures. In formulating path integrals for amplitudes, there are some restrictions on which pictures can be used for the vertex operators that enter into the calculation.

我并**不同意**这个叙述，因为$\gamma_0$根本不改变picture，何谈用PCO联系？实际上答案依旧藏在on-shell这件事情上。首先物理上canonical的picture选的是$-\frac12$的picture，也就是$e^{-\phi/2}\ket{0}$作为真空，满足：

$$
\beta_{n\geq 0}\ket{-\frac12}=0,\quad \gamma_{n\geq 1}\ket{-\frac12}=0
$$

注意到这个时候可以用$\gamma_0$作用上去得到无限的tower，但是Polchinski早就告诉我们为了让on-shell的interaction自洽，需要选Siegel gauge $b_0\ket{\Psi}=0$，同样的在超弦这边我们应该impose $\beta_0\ket{\Psi}=0$[^6]，也就是Polchinski书上的(10.5.26)。利用$\beta_0$和$\gamma_0$的对易关系不难发现这直接杀掉了所有$\gamma_0^{n\geq1}$的态。

我们引入picture是为了处理beta-gamma系统的简并，对于on-shell的态，这非常好。到了弦场论，因为我们并不局限于BRST上同调决定的on-shell态，对于off-shell的态，picture是matter的，所以我们需要所谓*restricted Hilbert space*的概念，更多这方面的事情参见`1508.00366`以及`1911.04103`附录A。

# 注记

[^1]: 下面的$(+)$是提醒你严格来说只impose正频率部分，对于这个量子化方法详见David Tong的QFT讲义，让我们暂且忽略这个细节。
[^2]: 这里考虑的是平凡靶空间，你考虑非平凡的靶空间比如CY紧致化当然internal的CFT可以变成相互作用的。
[^3]: 毕业论文里面的公式少了个正规排序。
[^4]: 注意我的意思并不是说PCO就是超流，这两个当然有紧密的联系，只是说最终PCO作用于顶角算符上最终体现在matter这边是超流联系的两个态。
[^5]: 实际上并非完全parallel，supermoduli的事情要subtle的多得多得多，请原谅我目前并没有水平完全总结这些事情，只是handwaving给出了一些main idea，真的想完全搞清楚这两件事情我强烈建议去看尹希老师的弦论lecture note。这方面本身尹希老师就有过重要工作。
[^6]: 这里略去额外的on-shell的level matching要求。
[^7]: 今年（2026）九月底在京都开会的时候了解到直接用超黎曼曲面的moduli space去讨论弦振幅目前依旧是一个很困难，没有被完全建立的东西，所以我们还是选用黎曼曲面的moduli space然后人为引入PCO去做bookkeeping，而这个事情也是超弦振幅最微妙的地方，计算的痛点主要都在这个PCO。
