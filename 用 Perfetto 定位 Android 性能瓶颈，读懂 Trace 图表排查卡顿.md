# 用 Perfetto 定位 Android 性能瓶颈，读懂 Trace 图表排查卡顿.md
## 前言
Android 应用卡顿、页面掉帧、交互延迟是性能优化中最常见的难题。过去很多开发者依赖 Logcat、Systrace 做问题排查，但Systrace存在数据维度有限、文件大小受限、大trace加载缓慢等短板。**Perfetto** 作为谷歌新一代性能追踪工具，凭借丰富采集项、强大可视化图表、内置SQL分析能力，成为定位Android性能瓶颈的主流工具。

很多同学可以成功抓出Trace文件，但面对密密麻麻的时间轨道图表无从下手，分不清哪一段是主线程阻塞、哪些是系统调度问题、哪些属于应用业务代码耗时。本文重点带你读懂Perfetto Trace各类图表，建立一套看图定位卡顿的分析思路，从看懂轨道色块到精准定位性能瓶颈。

> 适用场景：列表滑动卡顿、页面跳转掉帧、启动缓慢、UI交互延迟、主线程长时间阻塞
> 前置准备：Android10+设备、开启USB调试、ADB环境、浏览器打开`ui.perfetto.dev`

## 一、Perfetto Trace图表基础认知：轨道与色块含义
打开Trace文件后，整个页面是**时间轴**，横向代表时间，纵向是一条条独立Track（轨道），不同轨道代表进程、线程、CPU、帧、Binder、计数器等数据。所有卡顿分析，核心就是观察轨道上色块、折线的变化。

### 1. 线程轨道色块（最核心）
每个线程轨道上的彩色色块，代表该线程在对应时间段的运行状态，这是判断主线程卡顿的基础：
- **绿色 Running**：线程正在CPU核心上执行代码。主线程长时间绿色色块，代表主线程在执行业务代码、计算、解析数据等耗时代码。
- **蓝色 Runnable**：线程已经准备就绪，但暂时没有CPU核心分配，等待CPU调度。出现大量蓝色块，一般是CPU资源被其他进程/线程抢占，调度竞争导致UI延迟。
- **灰色 Sleeping**：线程休眠等待，常见于锁等待、同步IO、等待Binder返回、等待网络/磁盘操作。主线程长时间灰色，大概率是同步阻塞调用。
- 空白：线程无任务，处于空闲。

> 重点关注：目标App的**UI Thread（主线程）**轨道，Android所有页面绘制、用户交互都依赖主线程，主线程任何长时间阻塞都会直接引发掉帧卡顿。

### 2. CPU轨道图表
CPU轨道会展示每一个CPU核心的任务调度情况，同时搭配CPU频率Counter折线图。
- 观察每个核的任务填充情况：是否存在小核承担繁重计算任务，大核闲置；
- 频率折线：频率突然下降，代表设备温控触发降频，此时即使代码逻辑不变，执行耗时也会变长，造成偶现卡顿；
- 多线程并发：查看子线程任务是否合理并行，是否存在大量线程频繁抢占CPU，引发调度抖动。

### 3. Frames / SurfaceFlinger 帧轨道（掉帧专用）
这是排查滑动掉帧最重要的图表轨道。
每一条长条代表一帧绘制周期，系统VSync周期一般16.6ms（60帧）。
- 预期帧区间：浅色基准线，代表一帧必须在这个时间内完成渲染；
- 实际帧色块：如果色块超出预期时间区间，判定为**掉帧**；
- 区分卡顿来源：
  - App侧耗时：主线程无法按时完成View测量、布局、绘制；
  - SurfaceFlinger耗时：系统合成图层耗时，属于系统层面问题。

点开单帧详情，还能看到`Choreographer`信号、绘制开始结束时间，快速区分是App业务代码拖慢帧，还是图层合成耗时。

### 4. Binder调用轨道图表
Binder轨道会展示跨进程通信的调用时序图表，记录调用发起、返回时间。
主线程中**同步Binder调用**是非常隐蔽的卡顿元凶：主线程发起Binder调用后，会阻塞等待其他进程返回结果，在Trace上主线程表现为灰色休眠块。
通过Binder图表可以看到：调用包名、方法、调用起止耗时，判断跨进程调用是否超时。

### 5. Counter计数器折线图
内存、CPU频率、GPU内存、帧率这类指标以连续折线图表展示：
- 内存折线剧烈上下震荡 → 内存抖动，频繁GC，GC会暂停主线程引发卡顿；
- GPU内存持续上涨 → 图片资源未释放，显存堆积，造成渲染卡顿。

## 二、抓取Trace：适配卡顿场景的采集配置
在分析图表之前，Trace采集配置决定你能不能拿到有效数据，采集项不要全勾选，按需开启，过多数据源会造成trace文件臃肿，图表信息杂乱。

### 推荐卡顿排查采集项组合
1. CPU分组：CPU Scheduling（线程调度）、CPU Frequency（CPU频率）
2. Android分组：SurfaceFlinger、App Startup、Binder、Atrace，填写目标应用包名
3. 可选：Memory（内存采样，排查内存抖动时开启，采样会增加性能开销）

录制建议：
- 录制时长：5~20秒，刚好覆盖卡顿复现操作（滑动列表、打开页面）；
- 录制前清空后台，设备冷却，避免降频干扰图表数据；
- 优先网页端`ui.perfetto.dev`一键录制，新手不用写ADB命令。

## 三、标准分析流程：看图定位卡顿瓶颈
一套通用排查步骤，拿到Trace图表之后按顺序操作：
### 步骤1：定位卡顿时间区间
1. 找到Frames轨道，定位掉帧的那一帧；
2. 框选掉帧对应的时间范围，时间轴自动聚焦到该区间。

### 步骤2：查看主线程UI Thread轨道色块
聚焦主线程，看色块颜色判断阻塞类型：
1. 长时间绿色Running：主线程执行耗时代码，如大数据JSON解析、循环计算、图片处理；
2. 蓝色Runnable：CPU被抢占，系统资源竞争；
3. 灰色Sleep：锁等待、同步IO、同步Binder调用。

### 步骤3：查看Slice切片详情，定位代码段
点击主线程色块，展开Atrace切片信息。如果项目添加了Trace埋点，图表上会显示业务自定义标记，快速定位到对应的业务模块；没有自定义埋点，依靠系统atrace切片，看View measure/layout/draw的耗时。

> 示例场景：列表滑动卡顿
> Frames轨道出现连续掉帧，框选时间后，主线程出现大片绿色色块，切片信息显示在onBindViewHolder中做同步图片解码。
> 瓶颈结论：主线程图片解码阻塞渲染。优化：图片解码放到子线程。

### 步骤4：交叉验证其他轨道，排除干扰因素
找到主线程阻塞后，需要结合其他图表验证根因，避免误判：
- 查看CPU频率折线：确认是否温控降频；
- 查看Binder轨道：确认是否同步跨进程调用；
- 查看内存Counter折线：判断是否GC频繁阻塞主线程。

很多时候卡顿不是单一原因，比如内存频繁GC，GC暂停主线程，同时CPU降频叠加，会出现偶现、难以复现的卡顿，需要多轨道联合分析。

## 四、图表分析高频误区
1. **只看主线程耗时，忽略CPU调度**
看到主线程蓝色Runnable色块，直接认为是App代码问题。实际上可能是其他后台应用大量占用CPU，本App主线程拿不到时间片。此时要看CPU轨道，确认其他进程负载。

2. **掉帧全部归罪于App主线程**
Frames轨道掉帧，有可能是SurfaceFlinger图层合成耗时，不是应用代码问题，不要盲目修改业务代码。

3. **Trace图表数据失真**
录制时设备高温降频、后台大量应用、录制时间过长，会让图表指标异常，得到错误结论。录制Trace尽量保持设备常温，清理后台。

4. **采集项缺失，图表看不到关键切片**
没有勾选Atrace、没有填写App包名，主线程图表只能看到基础线程状态，看不到业务方法切片，无法定位具体代码。

## 五、进阶：用Trace SQL辅助图表分析
肉眼看图适合单点卡顿分析，批量统计卡顿事件可以使用Perfetto内置SQL。在UI左下角打开Query面板，基于Trace数据查询，辅助验证图表观察的结论。
示例SQL：查询主线程所有超过16ms的事件（单位纳秒）
```sql
SELECT ts, dur, name
FROM slice
WHERE dur > 16000000 AND thread.name = 'UI Thread'
ORDER BY dur DESC;
```
执行之后会列出所有主线程长耗时事件，和图表观察结果相互印证，适合做性能回归统计。

## 六、总结
Perfetto排查卡顿，核心不在于记住所有功能，而是学会读懂Trace图表里轨道、色块、折线传递的信息。
完整链路：**复现卡顿 → 配置采集抓取Trace → 在Frames轨道找到掉帧区间 → 聚焦主线程轨道判断阻塞类型 → 查看切片定位代码 → 交叉验证CPU/Binder/内存轨道确认瓶颈 → 优化后重抓Trace验证效果**。

Systrace只能看到有限的系统事件，而Perfetto多维度的图表体系，让CPU调度、帧渲染、跨进程通信、内存变化可视化，帮助性能优化工程师把“感觉卡顿”变成**可观测、可量化**的性能数据，精准定位Android应用的各类性能瓶颈。





https://720yuntu.zhuangneizhu.com/tour/d05c045de96db2cb
https://720yuntu.zhuangneizhu.com/tour/53968c087913924c
https://720yuntu.zhuangneizhu.com/tour/6c9666012a787dd7
https://720yuntu.zhuangneizhu.com/tour/b04094e08f03a8ca
https://720yuntu.zhuangneizhu.com/tour/04961daa0504841d
https://720yuntu.zhuangneizhu.com/tour/8a78695031e29965
https://720yuntu.zhuangneizhu.com/tour/34b248044726443c
https://720yuntu.zhuangneizhu.com/tour/1a46ceeb5eaee907
https://720yuntu.zhuangneizhu.com/tour/dd1a37e8ce799e44
https://720yuntu.zhuangneizhu.com/tour/75eaf0a41ac68ef5
https://720yuntu.zhuangneizhu.com/tour/382a6963c0d3ec8d
https://720yuntu.zhuangneizhu.com/tour/915fb1d3381c62f1
https://720yuntu.zhuangneizhu.com/tour/ade5e88eb6dae8dd
https://720yuntu.zhuangneizhu.com/tour/04d99f69a58d38dd
https://720yuntu.zhuangneizhu.com/tour/7a2eb3a2c109864f
https://720yuntu.zhuangneizhu.com/tour/76d3395afb5a2ff3
https://720yuntu.zhuangneizhu.com/tour/01ab6298e3f72855
https://720yuntu.zhuangneizhu.com/tour/dd56081081662106
https://720yuntu.zhuangneizhu.com/tour/b85a99fcc00aa063
https://720yuntu.zhuangneizhu.com/tour/1f29763676549f8b
https://720yuntu.zhuangneizhu.com/tour/7f784d3d406b1ef6
https://720yuntu.zhuangneizhu.com/tour/e107accf05dd04d7
https://720yuntu.zhuangneizhu.com/tour/32d4d27c8b839043
https://720yuntu.zhuangneizhu.com/tour/6821f179cd4b19ec
https://720yuntu.zhuangneizhu.com/tour/5a72947e301ae40d
https://720yuntu.zhuangneizhu.com/tour/1f860f393c132e5e
https://720yuntu.zhuangneizhu.com/tour/98fee2784bed9c2d
https://720yuntu.zhuangneizhu.com/tour/82377c3e08614419
https://720yuntu.zhuangneizhu.com/tour/6f714c465eb8ac18
https://720yuntu.zhuangneizhu.com/tour/7b94c0fc268b8423
https://720yuntu.zhuangneizhu.com/tour/fd878e96f1219acb
https://720yuntu.zhuangneizhu.com/tour/4144c66edae98381
https://720yuntu.zhuangneizhu.com/tour/4c556b9af2df06e3
https://720yuntu.zhuangneizhu.com/tour/8e9a2943a7daa4a4
https://720yuntu.zhuangneizhu.com/tour/8a4a1c45ecfdc6f9
https://720yuntu.zhuangneizhu.com/tour/e42d65e601007d25
https://720yuntu.zhuangneizhu.com/tour/ff90d6ba1de7fcfa
https://720yuntu.zhuangneizhu.com/tour/1fc068d8d2ca1044
https://720yuntu.zhuangneizhu.com/tour/cbf4c896d4e3b645
https://720yuntu.zhuangneizhu.com/tour/7cb4d6a238d7c0a1
https://720yuntu.zhuangneizhu.com/tour/b50b9c1938ee0c6e
https://720yuntu.zhuangneizhu.com/tour/283003793155e35a
https://720yuntu.zhuangneizhu.com/add/pic
https://720yuntu.zhuangneizhu.com/tour/b086bc0bacfe3a4f
https://720yuntu.zhuangneizhu.com/tour/ac1d23da81f7aa22
https://720yuntu.zhuangneizhu.com/tour/d4945cb9aac25c75
https://720yuntu.zhuangneizhu.com/tour/2b001a8171051bd1
https://720yuntu.zhuangneizhu.com/tour/902342d26a2f75cc
https://720yuntu.zhuangneizhu.com/tour/e83811a4d35c4ba0
https://720yuntu.zhuangneizhu.com/tour/57d9f1bf499adbf5
https://720yuntu.zhuangneizhu.com/tour/18fa7371ea59671a
https://720yuntu.zhuangneizhu.com/tour/3827590a39e1c945
https://720yuntu.zhuangneizhu.com/tour/b5d0f841c872dfc4
https://720yuntu.zhuangneizhu.com/tour/c74eb65a1de96c3a
https://720yuntu.zhuangneizhu.com/tour/ddac7c7c823612a3
https://720yuntu.zhuangneizhu.com/tour/5c5286d2c2658f94
https://720yuntu.zhuangneizhu.com/tour/1f5aecf8a3710c8d
https://720yuntu.zhuangneizhu.com/tour/4b210fe7b1bb2f79
https://720yuntu.zhuangneizhu.com/tour/db0417804ece80aa
https://720yuntu.zhuangneizhu.com/tour/d911aec00a00dc83
https://720yuntu.zhuangneizhu.com/tour/46067e268bc44d0c
https://720yuntu.zhuangneizhu.com/tour/c92f60b3eebd754d
https://720yuntu.zhuangneizhu.com/tour/22edbb4386b9d037
https://720yuntu.zhuangneizhu.com/tour/5ea4e1b42638c48f
https://720yuntu.zhuangneizhu.com/tour/f565c942f30ff636
https://720yuntu.zhuangneizhu.com/tour/e5044a5d38ffdbfe
https://720yuntu.zhuangneizhu.com/tour/83923306aa95e373
https://720yuntu.zhuangneizhu.com/add/pic
https://720yuntu.zhuangneizhu.com/tour/51a6e1b8e8803427
https://720yuntu.zhuangneizhu.com/tour/fbadb2550bc97cf7
https://720yuntu.zhuangneizhu.com/tour/16bba41f273faede
https://720yuntu.zhuangneizhu.com/tour/53360cf8388c63de
https://720yuntu.zhuangneizhu.com/tour/b7f488dc1325a277
https://720yuntu.zhuangneizhu.com/tour/2c5438cdb534eff2
https://720yuntu.zhuangneizhu.com/tour/f52fa979659c1079
https://720yuntu.zhuangneizhu.com/tour/73ba1a75d927df5c
https://720yuntu.zhuangneizhu.com/tour/05ddcd45385b9b38
https://720yuntu.zhuangneizhu.com/tour/124500043848846e
https://720yuntu.zhuangneizhu.com/tour/69b0fad659551411
https://720yuntu.zhuangneizhu.com/tour/fdd73b25d7ec418d
https://720yuntu.zhuangneizhu.com/tour/007c3659fd22acd2
https://720yuntu.zhuangneizhu.com/tour/5912d3becf27cedc
https://720yuntu.zhuangneizhu.com/tour/3c8558e146784f6d
https://720yuntu.zhuangneizhu.com/tour/d1731514e1b50fd9
https://720yuntu.zhuangneizhu.com/tour/947c8216d15c3f72
https://720yuntu.zhuangneizhu.com/tour/b17a76865ba4b4d0
https://720yuntu.zhuangneizhu.com/tour/b28918ef4e88e4ed
https://720yuntu.zhuangneizhu.com/tour/0ec78a816497381b
https://720yuntu.zhuangneizhu.com/tour/5f1503655adf5167
https://720yuntu.zhuangneizhu.com/tour/11ea54d65e18988d
https://720yuntu.zhuangneizhu.com/tour/7421ac66f1b65fcd
https://720yuntu.zhuangneizhu.com/tour/99c6a965ec5e9228
https://720yuntu.zhuangneizhu.com/tour/419f94d7de656abd
https://www.720yuntu.com/author?pk=131867
https://www.720yuntu.com/author?pk=131868
https://www.720yuntu.com/author?pk=131869
https://www.720yuntu.com/tour/d05c045de96db2cb
https://www.720yuntu.com/tour/53968c087913924c
https://www.720yuntu.com/tour/6c9666012a787dd7
https://www.720yuntu.com/tour/b04094e08f03a8ca
https://www.720yuntu.com/tour/04961daa0504841d
https://www.720yuntu.com/tour/8a78695031e29965
https://www.720yuntu.com/tour/34b248044726443c
https://www.720yuntu.com/tour/1a46ceeb5eaee907
https://www.720yuntu.com/tour/dd1a37e8ce799e44
https://www.720yuntu.com/tour/75eaf0a41ac68ef5
https://www.720yuntu.com/tour/382a6963c0d3ec8d
https://www.720yuntu.com/tour/915fb1d3381c62f1
https://www.720yuntu.com/tour/ade5e88eb6dae8dd
https://www.720yuntu.com/tour/04d99f69a58d38dd
https://www.720yuntu.com/tour/7a2eb3a2c109864f
https://www.720yuntu.com/tour/76d3395afb5a2ff3
https://www.720yuntu.com/tour/01ab6298e3f72855
https://www.720yuntu.com/tour/dd56081081662106
https://www.720yuntu.com/tour/b85a99fcc00aa063
https://www.720yuntu.com/tour/1f29763676549f8b
https://www.720yuntu.com/tour/7f784d3d406b1ef6
https://www.720yuntu.com/tour/e107accf05dd04d7
https://www.720yuntu.com/tour/32d4d27c8b839043
https://www.720yuntu.com/tour/6821f179cd4b19ec
https://www.720yuntu.com/tour/5a72947e301ae40d
https://www.720yuntu.com/tour/1f860f393c132e5e
https://www.720yuntu.com/tour/98fee2784bed9c2d
https://www.720yuntu.com/tour/82377c3e08614419
https://www.720yuntu.com/tour/6f714c465eb8ac18
https://www.720yuntu.com/tour/7b94c0fc268b8423
https://www.720yuntu.com/tour/fd878e96f1219acb
https://www.720yuntu.com/tour/4144c66edae98381
https://www.720yuntu.com/tour/4c556b9af2df06e3
https://www.720yuntu.com/tour/8e9a2943a7daa4a4
https://www.720yuntu.com/tour/8a4a1c45ecfdc6f9
https://www.720yuntu.com/tour/e42d65e601007d25
https://www.720yuntu.com/tour/ff90d6ba1de7fcfa
https://www.720yuntu.com/tour/1fc068d8d2ca1044
https://www.720yuntu.com/tour/cbf4c896d4e3b645
https://www.720yuntu.com/tour/7cb4d6a238d7c0a1
https://www.720yuntu.com/tour/b50b9c1938ee0c6e
https://www.720yuntu.com/tour/283003793155e35a
https://www.720yuntu.com/add/pic
https://www.720yuntu.com/tour/b086bc0bacfe3a4f
https://www.720yuntu.com/tour/ac1d23da81f7aa22
https://www.720yuntu.com/tour/d4945cb9aac25c75
https://www.720yuntu.com/tour/2b001a8171051bd1
https://www.720yuntu.com/tour/902342d26a2f75cc
https://www.720yuntu.com/tour/e83811a4d35c4ba0
https://www.720yuntu.com/tour/57d9f1bf499adbf5
https://www.720yuntu.com/tour/18fa7371ea59671a
https://www.720yuntu.com/tour/3827590a39e1c945
https://www.720yuntu.com/tour/b5d0f841c872dfc4
https://www.720yuntu.com/tour/c74eb65a1de96c3a
https://www.720yuntu.com/tour/ddac7c7c823612a3
https://www.720yuntu.com/tour/5c5286d2c2658f94
https://www.720yuntu.com/tour/1f5aecf8a3710c8d
https://www.720yuntu.com/tour/4b210fe7b1bb2f79
https://www.720yuntu.com/tour/db0417804ece80aa
https://www.720yuntu.com/tour/d911aec00a00dc83
https://www.720yuntu.com/tour/46067e268bc44d0c
https://www.720yuntu.com/tour/c92f60b3eebd754d
https://www.720yuntu.com/tour/22edbb4386b9d037
https://www.720yuntu.com/tour/5ea4e1b42638c48f
https://www.720yuntu.com/tour/f565c942f30ff636
https://www.720yuntu.com/tour/e5044a5d38ffdbfe
https://www.720yuntu.com/tour/83923306aa95e373
https://www.720yuntu.com/add/pic
https://www.720yuntu.com/tour/51a6e1b8e8803427
https://www.720yuntu.com/tour/fbadb2550bc97cf7
https://www.720yuntu.com/tour/16bba41f273faede
https://www.720yuntu.com/tour/53360cf8388c63de
https://www.720yuntu.com/tour/b7f488dc1325a277
https://www.720yuntu.com/tour/2c5438cdb534eff2
https://www.720yuntu.com/tour/f52fa979659c1079
https://www.720yuntu.com/tour/73ba1a75d927df5c
https://www.720yuntu.com/tour/05ddcd45385b9b38
https://www.720yuntu.com/tour/124500043848846e
https://www.720yuntu.com/tour/69b0fad659551411
https://www.720yuntu.com/tour/fdd73b25d7ec418d
https://www.720yuntu.com/tour/007c3659fd22acd2
https://www.720yuntu.com/tour/5912d3becf27cedc
https://www.720yuntu.com/tour/3c8558e146784f6d
https://www.720yuntu.com/tour/d1731514e1b50fd9
https://www.720yuntu.com/tour/947c8216d15c3f72
https://www.720yuntu.com/tour/b17a76865ba4b4d0
https://www.720yuntu.com/tour/b28918ef4e88e4ed
https://www.720yuntu.com/tour/0ec78a816497381b
https://www.720yuntu.com/tour/5f1503655adf5167
https://www.720yuntu.com/tour/11ea54d65e18988d
https://www.720yuntu.com/tour/7421ac66f1b65fcd
https://www.720yuntu.com/tour/99c6a965ec5e9228
https://www.720yuntu.com/tour/419f94d7de656abd
