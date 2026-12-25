---
title: 用 Linux 内核也能算偶像胜率？！
excerpt: 逐帧考据《Re:ステージ! ドリームデイズ》第 11 集屏幕与眼镜反光里的显示器界面
date: 2026-12-25
isOriginal: true
category: 
    - Anime
    - Technology
tag: 
    - Idol
    - CGDCT
---

在看动画《Re:ステージ! ドリームデイズ♪》（Re:Stage! Dream Days♪）第 11 集时，剧情正推进到大赛决战前的紧张关头：为了评估主角团 *KiRaRe* 能否战胜强大的对手 *Stellamaris*，队里的科技担当 *柊かえ* 端坐在霸气的三联屏前，号称要搜集全网资料，动用“日本屈指可数的超级计算机”来模拟计算获胜概率。

屏幕上的数据疯狂刷新，镜片反光里跳动着一串串煞有介事的代码，空气中弥漫着极客与青春交织的紧张感——当然，也少不了按下 `Enter` 键启动程序的经典特写。按理说，普通观众看到这里应该跟着捏一把汗；但作为一名代码洁癖患者，每当动画里出现高清代码画面，刻在 DNA 里的“暂停键”就会不受控制地自动触发:yum:。

于是我把这几帧画面（连同眼镜片上的反光）逐一截下来放大研究了一番。结果发现，制作组在这一幕里同时展现了令人哭笑不得的“经典糊弄学”和意想不到的硬核考据。

![三联屏全景与代码运行画面](/assets/images/restage-ep11/triple-monitor.jpg)

## 神秘代码：原来你是 Linux 内核

先看最抢镜的代码部分。无论是全屏弹出的三个重叠窗口，还是柊かえ眼镜片上左右镜像的反光，仔细辨认之后就会发现——它们其实全都是同一段 C 语言代码，而且和“全网爬虫”或“胜率预测”没有半毛钱关系。

它的真身，是 **Linux 操作系统内核源码**（`kernel/groups.c`）中一个极其经典的函数：`groups_alloc`。

![三个重叠窗口里循环粘贴的 C 语言代码](/assets/images/restage-ep11/code-windows.jpg)

::: info 这段 Linux 内核代码原本是干嘛的？
在 Linux 系统里，一个用户进程除了主用户组之外，还可以同时隶属于多个附加用户组（比如 `sudo`、`docker`、`audio` 等）。为了高效管理这些用户组 ID（`gid_t`），内核定义了 `struct group_info` 结构体，而 `groups_alloc` 的职责就是为它分配内存：

1. **小列表走快车道**：如果附加组数量很少（不超过 `NGROUPS_SMALL`，通常为 32），就直接复用结构体内部自带的 `small_blocks` 静态数组，省去额外的内存页分配开销。
2. **大列表按页分配**：如果组数量很多，就按每页容量 `NGROUPS_PER_BLOCK` 算出需要几个内存块（`nblocks`），循环调用 `__get_free_page(GFP_USER)` 向内核要内存页。
3. **优雅的错误回滚**：如果循环分配到一半内存耗尽，就通过 `goto out_undo_partial_alloc` 跳转到清理标签，把前面已经申请到的页面逐一 `free_page` 释放掉，防止内存泄漏——这是 Linux 内核 C 代码里教科书级别的异常处理范式。

换句话说，柊かえ同学在屏幕前神情凝重地敲了半天，实际上只是在帮 Linux 内核给用户组分配内存。!!难道说 KiRaRe 能不能赢下大赛，本质上取决于她们有没有拿到 `sudo` 权限？!!
:::

### 为什么偏偏是它？

动画制作组为什么会精准挑中 Linux 内核里这么一个冷门的内存分配函数？

答案其实很简单：这段代码正是著名整活网站 **[Hacker Typer](https://hackertyper.net/)**（2011 年上线，只要在网页上随便乱拍键盘，屏幕就会以黑客帝国的姿势疯狂吐出绿字代码）的**默认第一段文本**。

由于它既有指针、结构体、位运算风格的宏，又有 `kmalloc`、`EXPORT_SYMBOL` 这种一眼看上去就很硬核的标识符，过去十几年里，这段 `groups_alloc` 早已成为影视剧、广告片和动画制作组御用的“看起来很厉害的代码”万金油素材。

::: info 还有哪些作品用过 Hacker Typer？
其实不止这部动画，`kernel/groups.c` 这段代码在影视圈堪称“跨界劳模”，被网友抓包过的名场面数不胜数：

- **电影《梅根》（M3GAN）**：片中角色库尔特在电脑上窃取机密文件时，屏幕上跑的正是这段 `groups.c`。
- **美剧《犯罪现场调查：网络犯罪》（CSI: Cyber）**：经典的 “All I got is green code” 桥段里，满屏飞速滚动的绿色代码中赫然能看到熟悉的 `nblocks = (gidsetsize...`。
- **美漫《无敌少侠》（Invincible）**：角色在做高科技图像“增强分析”时，叠在画面上的代码同样出自这里。
- **电影《夜校》（Night School）&《夜幕猎人》（Night Hunter）**：前者在黑客桥段里直接上了 Hacker Typer，后者甚至还在 `groups.c` 里随机插了几个 `HUNTER71` 字符串来假装正在入侵系统。
- **《PUBG Mobile》反外挂宣传片**：官方早年发过一段号称展示“24/7 实时反外挂监控系统”的视频，结果被眼尖的网友当场抓包——里面放的其实只是山寨版 Hacker Typer 的录屏。
:::

### 编译灾难：满屏手打错别字

如果只是借用 Hacker Typer 凑数，在动画界倒也见怪不怪。但把第 11 集的截图放大细看后，我直接笑出了声:innocent:——制作组大概率不是直接复制粘贴的源码，而是**对着参考图纯手工敲了一遍（或者用了效果堪忧的 OCR）**，导致短短二十几行代码里塞满了连 `gcc` 看了都要当场罢工的离谱拼写错误：

| 源码位置 / 正确写法 | 动画画面里的实际写法 | 吐槽 |
| --- | --- | --- |
| `struct group_info init_groups = { .usage = ATOMIC_INIT(2) };` | `strucut group init_groups = {.usage = ATOMIC_INT(2)};` | 一行错三处：`struct` 变 `strucut`、结构体漏了 `_info`，原子初始化宏秒变“原子整数” |
| `struct group_info *groups_alloc(int gidsetsize)` | `strucut group_info *groups_alloc(ift gidsetsize)` | `struct` 梅开二度，`int` 敲成了 `ift`，离 `if` 只差一步 |
| `struct group_info *group_info;` <br> <br> `int nblocks;` | `struct_group_info*group_info;` <br> <br> `int nblocks` | 空格误敲成下划线粘成一个词，下一行还直接吞掉了行尾分号 `;` |
| `nblocks = (gidsetsize + NGROUPS_PER_BLOCK - 1) / NGROUPS_PER_BLOCK;` | `nblocks (gidsetsize + NGROPUPS_PER_BLOCK -1 ) NGRUUPS_PER_BLOCK;` | 吞了 `=` 和 `/`，且**同一个宏在一行里拼出了 `NGROPUPS` 和 `NGRUUPS` 两种错法** |
| `nblocks = nblocks ? : 1;` | `nblocok= nblocks ? : 1;` | `nblocks` 拼成 `nblocok`；顺带一提，省略中间项的 `x ? : 1` 倒是合法的 GNU C 扩展语法 |
| `sizeof(*group_info) + nblocks * sizeof(gid_t *)` | `size of(*group_info)+nblock*sizeof(gid_t *)` | `sizeof` 被强行拆成两个词，后面的 `nblocks` 丢了 `s` |
| `if (gidsetsize <= NGROUPS_SMALL)` | `if(gidsetsize <-NGROUPS_SMALL>)` | `<=` 直接变异成了神秘的尖括号语法 |
| `goto out_undo_partial_alloc;` | `goto out_undo_partila_alloc;` | 跳转标签拼错，编译器连门都找不到 |
| `group_info->blocks[i] = b;` | `grouop_info->blocks[i]=b;` | 变量名喜提新皮肤 `grouop` |
| `free_page(...)` / `kfree(...)` | `free_pag(...)` / `kfee(...)` | 释放内存直接变成“交费（fee）” |
| `return NULL;` | `return Null;` | C 语言严格区分大小写，且下面几行它自己又写回了全大写 `NULL` |
| `EXPORT_SYMBOL(groups_alloc);` <br> <br> `void groups_free(struct group_info *group_info)` | `EXPORT_SYMBOL (group_alloc);` <br> <br> `void group_free (struct group_info *group_inf)` | 两个函数名全都漏了 `s`，参数名还把末尾的 `o` 给吃掉了|

最敬业的是，制作组不仅把这段充满 bug 的代码在三个窗口里循环复制了三遍，在柊かえ的眼镜反光特写里，也严格遵循光学原理做了左右镜像翻转，并且原汁原味地保留了 `ATOMIC_INT(2)` 等错别字:joy:。

![眼镜片上的左右镜像代码反光](/assets/images/restage-ep11/glasses-reflection.jpeg)

## 底层界面：正经深度学习框架

就在我以为这一幕全程都在一本正经地胡说八道时，目光扫到了三个代码弹窗背后的底层软件界面——画风突然严肃了起来。

### 主屏：索尼 NNabla

把视线挪到弹窗最下方被字幕半遮住的那一行终端日志，能清晰地看到：

```text
20XX-XX-XX-[nnabla]:epoch 29 of 100 cost= 0.22484131
```

这个 `nnabla` 可不是动画编造的词，而是索尼开源的深度学习框架 **Neural Network Libraries** 的简称。而它背后的整个灰白色 GUI 界面，原型正是索尼推出的图形化深度学习开发工具 **Neural Network Console（NNC）**。

![界面底部露出的 NNabla 训练日志](/assets/images/restage-ep11/nnc-background.jpeg)

对照真实软件，动画里的还原度相当高：

- **顶部导航栏**：`EDIT / TRAINING / EVALUTION`（原版是 `EVALUATION`，这里又发挥稳定地少打了一个 `A`）。
- **左侧训练记录栏**：`Result History` 下面清清楚楚列着 `Training`、`Validation`、`Best Validation` 以及 `Multiply Add`——后者正是 Neural Network Console 用来评估神经网络计算复杂度（乘加运算次数 MACs）的特色指标。
- **中间图表区**：在切回全景镜头时，主屏中央展示的正是模型训练过程中的 Loss / 评估曲线图。

::: tip 顺手算一下：这个 `cost= 0.22484131` 训练得怎么样？
既然剧情是预测 KiRaRe 赢还是 Stellamaris 赢，本质上是一个二分类问题。如果模型采用经典的二元交叉熵损失（Binary Cross-Entropy, BCE）：

- 模型完全瞎猜（输出概率 $p = 0.5$）时，损失值约为 $-\ln(0.5) \approx 0.6931$；
- 而画面里跑到第 29 个 epoch 时，`cost` 已经降到了 `0.22484131`。

按 $e^{-0.2248} \approx 0.799$ 粗略估算，模型在训练集上的平均预测置信度已经接近 80%，说明收敛势头相当不错。!!至少比那个编译不过的 Linux 弹窗靠谱多了!!
:::

### 副屏：真实炼丹师工作流

再看左右两块副屏的配置，同样充满了“懂行”的生活气息：

- **右侧副屏**：一眼就能认出的 **Windows 任务管理器（Task Manager）**，停留在“性能”标签页盯着 CPU 占用率曲线。这简直是每一位 AI 炼丹师的肌肉记忆——中间跑训练，旁边必须挂个监控看看机器到底是在认真算矩阵，还是已经死锁摸鱼了。!!不过只盯着 CPU 曲线看，你用“日本屈指可数的超级计算机”的 CPU 资源不如去买几块 GPU 效率高，全靠 CPU 硬练 100 个 epoch 还是太……!!
- **左侧副屏**：动画原创的 `KiRaRe` 专属数据分析面板，放着六维雷达图、频谱波形图、饼图和各项能力条，负责把硬核的深度学习结果翻译成观众一眼能看懂的“战斗力评估”。

## 结语

回头看《Re:Stage!》第 11 集这短短几十秒的画面，其实能很清楚地感受到美术组和演出组各自的巧思：

在搭建软件底图时，制作组显然认真调研了 2019 年前后日本本土最流行的图形化 AI 工具，挑中了索尼的 Neural Network Console + NNabla，再配上 Windows 任务管理器，把“用神经网络预测大赛胜率”的舞台搭得有模有样；只是到了需要给观众展示“代码狂飙”的视觉特写时，图形化拖拽界面显然不够酷炫，于是顺手请出了影视圈老劳模 Hacker Typer 里的 Linux 内核代码来救场，结果还因为手打贡献了一堆程序员专属彩蛋。

虽然这行代码在现实里绝对过不了编译，但看着少女们为了站在梦想的舞台上，连 Linux 内核和索尼深度学习框架都一起搬出来助阵的样子——**这份笨拙又认真的极客浪漫，确实还挺可爱的。** !!当然，下次记得直接 `Ctrl+C` / `Ctrl+V`，别手打了。!!