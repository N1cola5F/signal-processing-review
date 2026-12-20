# 信号处理导论 · Introduction to Signal Processing

[打开复习空间](https://n1cola5f.github.io/signal-processing-review/) · [直接进入最短复习路径](https://n1cola5f.github.io/signal-processing-review/#fast-track)

## 考前怎么用

老师说明考试覆盖四次 TD 的知识，形式接近 TD4。答题时要说明判断依据、选择处理工具的原因和结果的物理意义。

从[最短复习路径](https://n1cola5f.github.io/signal-processing-review/#fast-track)开始，依次学习信号分类、频谱与变换、采样与混叠、收敛域与稳定性。四讲都按以下三步学习，可以分步勾选掌握情况。

1. **学基础**。19 个知识点从符号和定义讲起，用例子和反例说明结论何时成立，配有 13 个图解。
2. **看解法**。11 个示范带你找出判断题里的限制条件、排除错误选项、分步计算并解释结果。
3. **独立做**。练习覆盖 TD4 的 30 道客观题、12 个综合题小问，以及从前面 TD 选出的 9 道题。可以写下理由，核对后回到对应的知识点。客观题自动核对答案，推理过程和主观题自行对照评估。

学完后可以用 [TD4 整卷](https://n1cola5f.github.io/signal-processing-review/#ex-7)独立自测，或到[按题型加练](https://n1cola5f.github.io/signal-processing-review/#fast-practice)补弱项。15、30 和 50 分钟只估算额外练习时间。三处进度各自保存。

## 离线使用

网页版按需加载课件与插图。需要离线复习时，请[下载离线包](https://n1cola5f.github.io/signal-processing-review/offline.zip)，解压后用浏览器打开其中的 HTML。单文件包含全部课件和习题原页。学习进度保存在当前浏览器中，网页版与本地文件的进度各自独立。

## 信号背景

首页用旋转向量、采样点和单边幅度谱展示同一个周期信号。纸面上方展示调幅信号采样，下方用另一组扫频信号生成频谱瀑布图。两者都在浏览器本地计算，无需音频输入。

默认使用 ASCII 字符。电脑端点击右下角的 `ASCII` 或 `LINE` 切换样式。手机端点击语言切换旁的设置图标，选择「ASCII 字符」或「线稿」。暂停后切换可以对比同一时刻的信号。

默认固定整屏底图，保留可见的标题动画和描字。滚动和输入答案时自动暂停。可在背景设置中开启「阅读时播放整屏背景」，或点击展开图标单独看动态信号图。按 Esc 或再点一次返回。低功耗设备也可选「纯纸面」。

傅里叶旋转圆会沿手绘涂鸦的轮廓逐笔描出两行文字。宽屏放在正文右侧的留白中，窄屏放在章节标题旁。在背景设置里可以关闭「傅里叶描字」。也可以[单独播放动画](https://n1cola5f.github.io/signal-processing-review/epicycles.html)，点击画面或按空格键暂停和继续。

字符绘制沿用 [Character Ocean](https://github.com/jiezi1234/character-ocean) 的上游 [ascii-sharks](https://github.com/stackedlol/ascii-sharks) 的网格与字符着色逻辑，使用 Geist Mono 字体。傅里叶图解改编自 [Jez Swanson 的 Fourier](https://github.com/Jezzamonn/fourier)，频谱计算使用 [Fedor Indutny 的 FFT.js](https://github.com/indutny/fft.js)。许可说明保留在 `index.html` 文件头部。
