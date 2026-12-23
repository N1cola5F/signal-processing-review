# 信号处理导论 · Introduction to Signal Processing

[打开复习空间](https://n1cola5f.github.io/signal-processing-review/) · [正常复习路径](https://n1cola5f.github.io/signal-processing-review/#normal-track) · [最短复习路径](https://n1cola5f.github.io/signal-processing-review/#fast-track) · [勘误栏](https://n1cola5f.github.io/signal-processing-review/#errata)

## 考前怎么用

老师说明本次期末考试仅考察四次 TD 中出现过的知识点，形式接近 TD4。答题时要说明判断依据、选择处理工具的原因和结果的物理意义。页面提供两条覆盖全部 TD 考点的路线，各自独立保存进度：

### 正常复习路径（9 讲 · 全覆盖）

从[正常复习路径](https://n1cola5f.github.io/signal-processing-review/#normal-track)按先修关系系统复习：分类与能量、载波与连续频谱、矩形脉冲与谐波、采集链与量化、抽样与混叠、加窗与离散频谱、拉普拉斯与终值、Z 变换与响应、卷积与数字滤波。每讲按「学基础 → 看解法 → 独立做」推进，包含 33 个概念块（均配结构化「核心概念与定义」卡片、独立展示公式框，以及对应基础讲义知识卡、原页 PPT 与交互图解直达入口）、18 道例题与全部 90 个 TD1–4 小问，且支持从原题直接跳回对应基础并一键返回。

### 最短复习路径（4 讲 · 先高频后补漏）

从[最短复习路径](https://n1cola5f.github.io/signal-processing-review/#fast-track)开始，依次学习判信号、选变换、判混叠、看 ROC 四讲：

1. **学基础**。19 个核心知识点从符号和定义讲起，配 13 个图解；每讲下方另附「TD 补漏」自查题（共 14 题），用于定位最短路径未优先覆盖的 TD 考点。
2. **看解法**。11 个示范带你找出判断题里的限制条件、排除错误选项、分步计算并解释结果。
3. **独立做**。优先练 TD4 的 42 问与 TD1–3 的 9 道高频基础题（共 51 问），可按自查缺口展开「选做 · 补漏原题」补做其余 39 问。客观题自动核对答案，推理过程和主观题自行对照评估。

学完后可用 [TD4 整卷](https://n1cola5f.github.io/signal-processing-review/#ex-7)独立自测，或在[按题型加练](https://n1cola5f.github.io/signal-processing-review/#fast-practice)按 15 分钟（5 组）/ 30 分钟（10 组）两档专练 TD 考点。课件独有的 7 组拓展题（波形变换、重极点、蝶形运算等）已移出期末路线，保留在[资料覆盖](https://n1cola5f.github.io/signal-processing-review/#resources)页的「课件选读」入口；原件笔误与判分修订汇总在[勘误栏](https://n1cola5f.github.io/signal-processing-review/#errata)。

## 离线使用

网页版按需加载课件与插图。需要离线复习时，请[下载离线包](https://n1cola5f.github.io/signal-processing-review/offline.zip)，解压后用浏览器打开其中的 HTML。单文件包含全部课件和习题原页。学习进度保存在当前浏览器中，网页版与本地文件的进度各自独立。

## 信号背景

首页用旋转向量、采样点和单边幅度谱展示同一个周期信号。纸面上方展示调幅信号采样，下方用另一组扫频信号生成频谱瀑布图。两者都在浏览器本地计算，无需音频输入。

默认使用 ASCII 字符。电脑端点击右下角的 `ASCII` 或 `LINE` 切换样式。手机端点击语言切换旁的设置图标，选择「ASCII 字符」或「线稿」。暂停后切换可以对比同一时刻的信号。

默认自动播放整屏底图、标题动画与描字，滚动和输入答案时自动暂停。如需静止底图，可在背景设置中关闭「阅读时播放整屏背景」；点击展开图标可单独看全屏动态信号图，按 Esc 或再点一次返回。低功耗设备也可选「纯纸面」。

傅里叶旋转圆会沿手绘涂鸦的轮廓逐笔描出两行文字。宽屏放在正文右侧的留白中，窄屏放在章节标题旁。在背景设置里可以关闭「傅里叶描字」。也可以[单独播放动画](https://n1cola5f.github.io/signal-processing-review/epicycles.html)，点击画面或按空格键暂停和继续。

字符绘制沿用 [Character Ocean](https://github.com/jiezi1234/character-ocean) 的上游 [ascii-sharks](https://github.com/stackedlol/ascii-sharks) 的网格与字符着色逻辑，使用 Geist Mono 字体。傅里叶图解改编自 [Jez Swanson 的 Fourier](https://github.com/Jezzamonn/fourier)，频谱计算使用 [Fedor Indutny 的 FFT.js](https://github.com/indutny/fft.js)。许可说明保留在 `index.html` 文件头部。
