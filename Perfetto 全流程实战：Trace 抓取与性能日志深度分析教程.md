# Perfetto 全流程实战：Trace 抓取与性能日志深度分析教程.md
## 前言
在Android应用性能优化工作中，卡顿、掉帧、CPU抢占、主线程阻塞、内存抖动这类问题一直是排查难点。传统Systrace工具存在输出信息有限、文件体积受限、分析能力弱的短板，而**Perfetto**作为谷歌推出的新一代性能追踪工具，已经成为Android平台性能诊断的首选方案。

Perfetto不仅可以替代Systrace，还支持抓取CPU、内存、GPU、线程调度、Binder调用、IO、进程生命周期等多维度数据，产出的Trace文件可在网页端可视化查看。本文将完整覆盖环境准备、Trace录制、参数配置、核心视图解读、实战定位性能问题，带你完成从抓Trace到根因分析的完整链路。

> 适用场景：Android App掉帧、页面滑动卡顿、启动慢、主线程阻塞、后台耗电、Binder调用耗时分析。
> 适用人群：Android开发、性能测试、性能优化工程师。

## 一、Perfetto 基础介绍
Perfetto由两部分组成：
1. **Perfetto 服务（traced + traced_probes）**：运行在Android设备侧，负责采集系统与应用的性能事件，将原始事件写入trace文件；Android 10（API29）及以上系统原生内置，低版本Android需要手动部署。
2. **Perfetto UI**：网页可视化分析工具，地址 `ui.perfetto.dev`，无需本地安装软件，直接浏览器打开加载trace文件，支持时间轴缩放、筛选、查询、统计。

对比旧版Systrace，Perfetto核心优势：
- 支持更长时间的Trace录制，不再受文件大小硬限制；
- 采集维度更丰富，支持内存采样、调度事件、文件IO、网络事件；
- 支持自定义数据源，可添加应用内自定义埋点（track事件）；
- 查询能力强大，内置SQL查询，可以批量统计事件耗时，适合大批量性能数据分析。

## 二、环境准备
### 2.1 设备要求
Android 10 及以上真机/模拟器，推荐使用真机，模拟器部分硬件指标（GPU、IO）数据存在失真，不适合做真实性能评估。
> 开发者选项必须开启：USB调试。

### 2.2 PC端环境
需要配置ADB环境，确保电脑可以正常连接设备：
```bash
adb devices
```
命令执行后能看到设备序列号，代表连接正常。

> 注意事项：
> 1. 部分厂商定制ROM会限制Perfetto采集权限，需要关闭MIUI/ColorOS等系统的后台限制，部分设备需要开启“USB调试（安全设置）”；
> 2. 录制Trace前，关闭其他后台应用，减少无关进程干扰采集结果；
> 3. 建议设备电量≥50%，避免录制中途设备降频，导致性能数据失真。

## 三、Trace抓取：三种录制方式
Perfetto支持网页录制、ADB命令行录制、应用内API埋点录制，日常排查最常用前两种。

### 方式1：网页UI直接录制（新手首选）
1. 浏览器打开 `ui.perfetto.dev`；
2. 左侧菜单栏选择 **Record new trace**；
3. 在录制配置页勾选需要采集的数据源，这一步是关键，勾选过多数据源会增大trace体积，增加分析难度；
推荐基础组合（排查卡顿、启动耗时）：
- CPU：CPU Scheduling（线程调度）、CPU Frequency（CPU频率）
- Memory：内存采样（按需开启，内存采样开销较大）
- Android：App Startup、Binder驱动、SurfaceFlinger（帧信息，掉帧必备）
- 自定义：Atrace，可填写应用包名，抓取应用内部atrace埋点。

4. 点击Start Recording，网页会通过ADB向手机下发采集指令；
5. 此时操作手机，复现性能问题（例如打开页面、滑动列表）；
6. 完成复现后，点击Stop Recording，等待Trace文件自动下载。

> 提示：录制时长建议控制在**5~30秒**。过长Trace文件加载缓慢，短Trace更容易聚焦问题现场。

### 方式2：ADB命令行录制（自动化、CI流水线推荐）
适合自动化性能脚本、批量回归测试，无需人工操作网页。
基础录制命令示例：
```bash
adb shell perfetto -o /data/misc/perfetto-traces/trace.perfetto-trace -t 10s \
sched freq atrace -a com.xxx.myapp
```
参数说明：
- `-o`：设备上trace文件保存路径；
- `-t 10s`：录制时长10秒；
- `sched`：线程调度事件；
- `freq`：CPU频率；
- `atrace -a 包名`：抓取目标App的atrace埋点。

录制结束后，将文件拉取到电脑：
```bash
adb pull /data/misc/perfetto-traces/trace.perfetto-trace ./
```
之后在ui.perfetto.dev打开这个文件即可分析。

### 方式3：应用内埋点（自定义业务Track）
如果想在Trace中看到自己业务代码的执行时间段，需要在代码中添加Perfetto埋点。Android SDK提供`android.os.Trace`，可以创建自定义track，标记业务阶段（如网络请求、数据解析、页面渲染）。埋点之后录制Trace，在UI中就能直观看到业务方法耗时，区分是系统耗时还是应用业务代码耗时。

## 四、Perfetto UI核心视图解读
打开Trace文件后，界面从上到下分为多层时间轨道（Track），重点看懂下面几个核心Track。
1. **Process（进程）与Thread（线程）轨道**
所有进程会按名称分组，展开后可以看到每个线程。主线程（UI Thread）是排查卡顿的重点。色块代表线程运行状态：
- 绿色：线程正在CPU上运行（Running）
- 蓝色：可运行，等待CPU调度（Runnable）
- 灰色：休眠，等待锁/IO（Sleeping）
> 主线程出现大量蓝色块，说明线程就绪但是抢不到CPU，属于CPU调度竞争；主线程长时间绿色块，代表主线程在执行耗时代码。

2. **CPU轨道**
展示每个CPU核心的占用情况，可以观察多核负载，看是否存在大核没有被利用、小核跑重任务的问题，同时观察CPU频率变化，判断是否存在温控降频。

3. **SurfaceFlinger / Frames 帧轨道**
掉帧分析核心轨道。每一个长条代表一帧，标记预期vs实际绘制时间。如果帧超出了vsync周期，就判定为掉帧。可以直接定位是App主线程渲染慢，还是SurfaceFlinger合成耗时。

4. **Binder Track**
展示Binder跨进程调用，能看到调用方、被调用方、调用耗时。很多卡顿是因为主线程发起同步Binder调用，阻塞等待其他进程返回。

5. **Counter计数器轨道**
包括内存、CPU频率、帧率等随时间变化的折线图，适合观察内存抖动、频率波动。

### 基础操作技巧
- 鼠标滚轮：缩放时间轴；
- 按住鼠标拖拽：框选一段时间，底部自动统计选中区间的事件汇总；
- 点击线程色块：查看事件详细参数（开始时间、结束时间、耗时、调用栈）；
- 搜索框：支持按进程名、线程名、事件名称快速检索。

## 五、实战：定位一次主线程卡顿
下面演示一套标准分析流程。
1. 复现问题并抓取Trace，加载到Perfetto UI；
2. 找到目标应用进程，展开主线程；
3. 观察主线程色块，定位长时间运行的时间段；
4. 选中该时间段，查看Atrace埋点/调用栈，确认执行的业务逻辑；
案例现象：主线程在页面onCreate中同步读取大量本地文件，IO阻塞导致单帧耗时超过16ms，发生掉帧。
分析结论：文件IO操作放在主线程执行，阻塞UI渲染。优化方案：把文件读取迁移到子线程异步执行。

> 容易踩坑：看到主线程卡顿，不一定就是代码执行慢。有可能是锁等待、Binder同步调用、内存GC阻塞，Perfetto的线程状态可以区分这几类场景。

## 六、Perfetto高级分析：SQL查询
Perfetto内置Trace SQL，适合批量统计事件，不局限肉眼看图。点击UI左下角“Query”打开SQL面板。
示例：统计主线程所有超过20ms的事件
```sql
SELECT ts, dur, name
FROM slice
WHERE dur > 20000000 AND thread.name LIKE 'UI Thread'
ORDER BY dur DESC;
```
> 时间单位是纳秒，20ms = 20000000ns。
SQL能力适合自动化分析脚本，批量统计多份trace的启动耗时、卡顿次数，用于性能回归平台。

## 七、常见踩坑与排查经验
1. Trace采集数据不全
原因：权限不足、数据源勾选太少；部分厂商系统限制。解决：确认USB安全调试，增加atrace数据源。
2. Trace文件巨大，加载卡顿
原因：勾选过多数据源，录制时间过长。解决：按需勾选采集项，控制录制时长。
3. 抓不到应用自定义埋点
原因：没有调用Trace埋点API，或者应用为release包被编译器优化。解决：debug包验证埋点，确认atrace选中目标应用包名。
4. 数据异常波动
录制时设备温度过高触发降频、后台应用抢占资源。录制前清空后台，等待设备冷却。

## 八、总结
Perfetto已经是Android性能优化的核心工具，完整链路分为：**确定复现场景 → 配置采集项抓取Trace → UI可视化查看时间轨道 → 定位线程/帧/IO/Binder耗时 → 区分应用问题与系统问题 → 优化验证**。

很多开发者只停留在抓取Trace，但缺少系统分析思路。看懂线程状态、帧信息、Binder调用，才能从“看到卡顿”到找到卡顿根因。掌握Perfetto之后，无论是应用启动优化、滑动流畅度、耗电、内存抖动问题，都能拿到量化证据，而不是依靠主观感受判断性能好坏。

后续进阶方向：结合Perfetto的埋点体系、SQL查询，接入CI自动化性能回归，每次版本构建自动抓取trace，监控性能指标退化。

---




https://yuanzhuo.bnu.edu.cn/user/441f886641b9e3d2d2165fc9f6f063e4268977c5/favorited
https://yuanzhuo.bnu.edu.cn/user/b35937059c84913b3c2112eff36155412c9ba40f/favorited
https://yuanzhuo.bnu.edu.cn/user/a46f3a382abeeaef2b2cb119e5eeabfd407a8cb5/group
https://yuanzhuo.bnu.edu.cn/user/b35937059c84913b3c2112eff36155412c9ba40f/following
https://yuanzhuo.bnu.edu.cn/user/a88fecdd866c2bfcdbe12100b7a588edf9acd1d4/about
https://yuanzhuo.bnu.edu.cn/user/adfc476d96135243cf3b05f1a528e0c10c071b3f/about
https://yuanzhuo.bnu.edu.cn/user/bf1217c59ed41fee3d781d83eea5ed13611b7146/following
https://yuanzhuo.bnu.edu.cn/user/d8ba9ac47feb0d632c6995433ed8b0c7a89c8165/group
https://yuanzhuo.bnu.edu.cn/user/a25884060c733c36d5f0bce326f931c0c6b45d59/following
https://yuanzhuo.bnu.edu.cn/user/efd00bf8fcbfc3786622fc14af4bc01c7689afce/following
https://yuanzhuo.bnu.edu.cn/user/8a4ee0d27cdaf49d867d7834817bb8e8e3470b0c/about
https://yuanzhuo.bnu.edu.cn/user/e5202acc01cc6162cb95689ebdd12702a0cc527f/learn
https://yuanzhuo.bnu.edu.cn/user/d6dfacfe0b73d258b45e727e995f178f71885ea0/about
https://yuanzhuo.bnu.edu.cn/user/dc3698032ed917b49b8824982869a24b2ea368c4/group
https://yuanzhuo.bnu.edu.cn/user/efd00bf8fcbfc3786622fc14af4bc01c7689afce/group
https://yuanzhuo.bnu.edu.cn/user/1b36d0e4aa9b5493851c617a0d5d94af61a3b4f5/about
https://yuanzhuo.bnu.edu.cn/user/2419fa1441fbee3c168ebb418dc68d93fc0c261e/favorited
https://yuanzhuo.bnu.edu.cn/user/c3bfb085be1a5c7763de865ba6da866c205818fa/about
https://yuanzhuo.bnu.edu.cn/user/6fe099a04e2d61d17ee60f4b518c9a4a75ea8ac4/favorited
https://yuanzhuo.bnu.edu.cn/user/8a4ee0d27cdaf49d867d7834817bb8e8e3470b0c/following
https://yuanzhuo.bnu.edu.cn/user/abc887384d9c9db104b369653a678e84450b807a/learn
https://yuanzhuo.bnu.edu.cn/user/f7adc7af02d664b2a2f757b5f6ec452fcba6fa5d/following
https://yuanzhuo.bnu.edu.cn/user/e5202acc01cc6162cb95689ebdd12702a0cc527f/favorited
https://yuanzhuo.bnu.edu.cn/user/f7adc7af02d664b2a2f757b5f6ec452fcba6fa5d/group
https://yuanzhuo.bnu.edu.cn/user/e5202acc01cc6162cb95689ebdd12702a0cc527f/group
https://yuanzhuo.bnu.edu.cn/user/3658a42128f7bbe540781cdc1ad4065bf0efe6cd/following
https://yuanzhuo.bnu.edu.cn/user/f7adc7af02d664b2a2f757b5f6ec452fcba6fa5d/learn
https://yuanzhuo.bnu.edu.cn/user/f946540ba819852764074643afaed5304d3ec9f2/following
https://yuanzhuo.bnu.edu.cn/user/adfc476d96135243cf3b05f1a528e0c10c071b3f/following
https://yuanzhuo.bnu.edu.cn/user/1f8863f7271f5771e673965cfddc47e96e126e75/about
https://yuanzhuo.bnu.edu.cn/user/4f00eeaddfb8a63d002eb14cdb732bff70f856d1/learn
https://yuanzhuo.bnu.edu.cn/user/6fe099a04e2d61d17ee60f4b518c9a4a75ea8ac4/learn
https://yuanzhuo.bnu.edu.cn/user/80ca684d4f119d7dbabfa4c9a6ce0498a0f9cb1a/following
https://yuanzhuo.bnu.edu.cn/user/3658a42128f7bbe540781cdc1ad4065bf0efe6cd/learn
https://yuanzhuo.bnu.edu.cn/user/80ca684d4f119d7dbabfa4c9a6ce0498a0f9cb1a/learn
https://yuanzhuo.bnu.edu.cn/user/adfc476d96135243cf3b05f1a528e0c10c071b3f/favorited
https://yuanzhuo.bnu.edu.cn/user/6fe099a04e2d61d17ee60f4b518c9a4a75ea8ac4/following
https://yuanzhuo.bnu.edu.cn/user/efd00bf8fcbfc3786622fc14af4bc01c7689afce/favorited
https://yuanzhuo.bnu.edu.cn/user/c3bfb085be1a5c7763de865ba6da866c205818fa/group
https://yuanzhuo.bnu.edu.cn/user/441f886641b9e3d2d2165fc9f6f063e4268977c5/group
https://yuanzhuo.bnu.edu.cn/user/a8e8d1e785c0bb3d406b5b9c7380decec19029a7/about
https://yuanzhuo.bnu.edu.cn/user/adfc476d96135243cf3b05f1a528e0c10c071b3f/learn
https://yuanzhuo.bnu.edu.cn/user/bf1217c59ed41fee3d781d83eea5ed13611b7146/learn
https://yuanzhuo.bnu.edu.cn/user/efd00bf8fcbfc3786622fc14af4bc01c7689afce/learn
https://yuanzhuo.bnu.edu.cn/user/a8e8d1e785c0bb3d406b5b9c7380decec19029a7/learn
https://yuanzhuo.bnu.edu.cn/user/d8ba9ac47feb0d632c6995433ed8b0c7a89c8165/learn
https://yuanzhuo.bnu.edu.cn/user/e5202acc01cc6162cb95689ebdd12702a0cc527f/about
https://yuanzhuo.bnu.edu.cn/user/441f886641b9e3d2d2165fc9f6f063e4268977c5/following
https://yuanzhuo.bnu.edu.cn/user/b35937059c84913b3c2112eff36155412c9ba40f/about
https://yuanzhuo.bnu.edu.cn/user/a25884060c733c36d5f0bce326f931c0c6b45d59/learn
https://yuanzhuo.bnu.edu.cn/user/80ca684d4f119d7dbabfa4c9a6ce0498a0f9cb1a/favorited
https://yuanzhuo.bnu.edu.cn/user/c3bfb085be1a5c7763de865ba6da866c205818fa/favorited
https://yuanzhuo.bnu.edu.cn/user/1f8863f7271f5771e673965cfddc47e96e126e75/learn
https://yuanzhuo.bnu.edu.cn/user/52ac2943e219925fc1e8ea7344a03cba346e88a7/favorited
https://yuanzhuo.bnu.edu.cn/user/b35937059c84913b3c2112eff36155412c9ba40f/learn
https://yuanzhuo.bnu.edu.cn/user/52ac2943e219925fc1e8ea7344a03cba346e88a7/following
https://yuanzhuo.bnu.edu.cn/user/1f8863f7271f5771e673965cfddc47e96e126e75/group
https://yuanzhuo.bnu.edu.cn/user/a88fecdd866c2bfcdbe12100b7a588edf9acd1d4/following
https://yuanzhuo.bnu.edu.cn/user/f946540ba819852764074643afaed5304d3ec9f2/learn
https://yuanzhuo.bnu.edu.cn/user/a8e8d1e785c0bb3d406b5b9c7380decec19029a7/group
https://yuanzhuo.bnu.edu.cn/user/2419fa1441fbee3c168ebb418dc68d93fc0c261e/learn
https://yuanzhuo.bnu.edu.cn/user/ad94b63c5d8524cf3d6325c70f12c8b9fc4e5d65/following
https://yuanzhuo.bnu.edu.cn/user/4f00eeaddfb8a63d002eb14cdb732bff70f856d1/following
https://yuanzhuo.bnu.edu.cn/user/ae90ffa92aeae2b8f61bd7652979c6bdd1176086/favorited
https://yuanzhuo.bnu.edu.cn/user/a46f3a382abeeaef2b2cb119e5eeabfd407a8cb5/favorited
https://yuanzhuo.bnu.edu.cn/user/ae90ffa92aeae2b8f61bd7652979c6bdd1176086/learn
https://yuanzhuo.bnu.edu.cn/user/441f886641b9e3d2d2165fc9f6f063e4268977c5/about
https://yuanzhuo.bnu.edu.cn/user/1b36d0e4aa9b5493851c617a0d5d94af61a3b4f5/group
https://yuanzhuo.bnu.edu.cn/user/efd00bf8fcbfc3786622fc14af4bc01c7689afce/about
https://yuanzhuo.bnu.edu.cn/user/6fe099a04e2d61d17ee60f4b518c9a4a75ea8ac4/about
https://yuanzhuo.bnu.edu.cn/user/2419fa1441fbee3c168ebb418dc68d93fc0c261e/following
https://yuanzhuo.bnu.edu.cn/user/abc887384d9c9db104b369653a678e84450b807a/following
https://yuanzhuo.bnu.edu.cn/user/c3bfb085be1a5c7763de865ba6da866c205818fa/learn
https://yuanzhuo.bnu.edu.cn/user/dc3698032ed917b49b8824982869a24b2ea368c4/following
https://yuanzhuo.bnu.edu.cn/user/a46f3a382abeeaef2b2cb119e5eeabfd407a8cb5/following
https://yuanzhuo.bnu.edu.cn/user/ad94b63c5d8524cf3d6325c70f12c8b9fc4e5d65/learn
https://yuanzhuo.bnu.edu.cn/user/a88fecdd866c2bfcdbe12100b7a588edf9acd1d4/learn
https://yuanzhuo.bnu.edu.cn/user/3658a42128f7bbe540781cdc1ad4065bf0efe6cd/about
https://yuanzhuo.bnu.edu.cn/user/f7adc7af02d664b2a2f757b5f6ec452fcba6fa5d/favorited
https://yuanzhuo.bnu.edu.cn/user/4f00eeaddfb8a63d002eb14cdb732bff70f856d1/favorited
https://yuanzhuo.bnu.edu.cn/user/d6dfacfe0b73d258b45e727e995f178f71885ea0/following
https://yuanzhuo.bnu.edu.cn/user/e5202acc01cc6162cb95689ebdd12702a0cc527f/following
https://yuanzhuo.bnu.edu.cn/user/bf1217c59ed41fee3d781d83eea5ed13611b7146/about
https://yuanzhuo.bnu.edu.cn/user/b35937059c84913b3c2112eff36155412c9ba40f/group
https://yuanzhuo.bnu.edu.cn/user/3658a42128f7bbe540781cdc1ad4065bf0efe6cd/favorited
https://yuanzhuo.bnu.edu.cn/user/d6dfacfe0b73d258b45e727e995f178f71885ea0/group
https://yuanzhuo.bnu.edu.cn/user/dc3698032ed917b49b8824982869a24b2ea368c4/about
https://yuanzhuo.bnu.edu.cn/user/a25884060c733c36d5f0bce326f931c0c6b45d59/group
https://yuanzhuo.bnu.edu.cn/user/a8e8d1e785c0bb3d406b5b9c7380decec19029a7/favorited
https://yuanzhuo.bnu.edu.cn/user/a88fecdd866c2bfcdbe12100b7a588edf9acd1d4/favorited
https://yuanzhuo.bnu.edu.cn/user/abc887384d9c9db104b369653a678e84450b807a/favorited
https://yuanzhuo.bnu.edu.cn/user/ae90ffa92aeae2b8f61bd7652979c6bdd1176086/following
https://yuanzhuo.bnu.edu.cn/user/f946540ba819852764074643afaed5304d3ec9f2/group
https://yuanzhuo.bnu.edu.cn/user/d6dfacfe0b73d258b45e727e995f178f71885ea0/learn
https://yuanzhuo.bnu.edu.cn/user/52ac2943e219925fc1e8ea7344a03cba346e88a7/learn
https://yuanzhuo.bnu.edu.cn/user/6fe099a04e2d61d17ee60f4b518c9a4a75ea8ac4/group
https://yuanzhuo.bnu.edu.cn/user/1b36d0e4aa9b5493851c617a0d5d94af61a3b4f5/learn
https://yuanzhuo.bnu.edu.cn/user/bf1217c59ed41fee3d781d83eea5ed13611b7146/favorited
https://yuanzhuo.bnu.edu.cn/user/1f8863f7271f5771e673965cfddc47e96e126e75/favorited
https://yuanzhuo.bnu.edu.cn/user/a46f3a382abeeaef2b2cb119e5eeabfd407a8cb5/about
https://yuanzhuo.bnu.edu.cn/user/8a4ee0d27cdaf49d867d7834817bb8e8e3470b0c/group
https://yuanzhuo.bnu.edu.cn/user/d8ba9ac47feb0d632c6995433ed8b0c7a89c8165/favorited
https://yuanzhuo.bnu.edu.cn/user/1b36d0e4aa9b5493851c617a0d5d94af61a3b4f5/favorited
https://yuanzhuo.bnu.edu.cn/user/f946540ba819852764074643afaed5304d3ec9f2/about
https://yuanzhuo.bnu.edu.cn/user/1b36d0e4aa9b5493851c617a0d5d94af61a3b4f5/following
https://yuanzhuo.bnu.edu.cn/user/ad94b63c5d8524cf3d6325c70f12c8b9fc4e5d65/about
https://yuanzhuo.bnu.edu.cn/user/52ac2943e219925fc1e8ea7344a03cba346e88a7/group
https://yuanzhuo.bnu.edu.cn/user/3658a42128f7bbe540781cdc1ad4065bf0efe6cd/group
https://yuanzhuo.bnu.edu.cn/user/d8ba9ac47feb0d632c6995433ed8b0c7a89c8165/about
https://yuanzhuo.bnu.edu.cn/user/f7adc7af02d664b2a2f757b5f6ec452fcba6fa5d/about
https://yuanzhuo.bnu.edu.cn/user/d8ba9ac47feb0d632c6995433ed8b0c7a89c8165/following
https://yuanzhuo.bnu.edu.cn/user/abc887384d9c9db104b369653a678e84450b807a/about
https://yuanzhuo.bnu.edu.cn/user/abc887384d9c9db104b369653a678e84450b807a/group
https://yuanzhuo.bnu.edu.cn/user/c3bfb085be1a5c7763de865ba6da866c205818fa/following
https://yuanzhuo.bnu.edu.cn/user/dc3698032ed917b49b8824982869a24b2ea368c4/learn
https://yuanzhuo.bnu.edu.cn/user/ad94b63c5d8524cf3d6325c70f12c8b9fc4e5d65/favorited
https://yuanzhuo.bnu.edu.cn/user/a25884060c733c36d5f0bce326f931c0c6b45d59/about
https://yuanzhuo.bnu.edu.cn/user/a8e8d1e785c0bb3d406b5b9c7380decec19029a7/following
https://yuanzhuo.bnu.edu.cn/user/a88fecdd866c2bfcdbe12100b7a588edf9acd1d4/group
https://yuanzhuo.bnu.edu.cn/user/8a4ee0d27cdaf49d867d7834817bb8e8e3470b0c/learn
https://yuanzhuo.bnu.edu.cn/user/d6dfacfe0b73d258b45e727e995f178f71885ea0/favorited
https://yuanzhuo.bnu.edu.cn/user/80ca684d4f119d7dbabfa4c9a6ce0498a0f9cb1a/about
https://yuanzhuo.bnu.edu.cn/user/2419fa1441fbee3c168ebb418dc68d93fc0c261e/about
https://yuanzhuo.bnu.edu.cn/user/a46f3a382abeeaef2b2cb119e5eeabfd407a8cb5/learn
https://yuanzhuo.bnu.edu.cn/user/ae90ffa92aeae2b8f61bd7652979c6bdd1176086/about
https://yuanzhuo.bnu.edu.cn/user/f946540ba819852764074643afaed5304d3ec9f2/favorited
https://yuanzhuo.bnu.edu.cn/user/8a4ee0d27cdaf49d867d7834817bb8e8e3470b0c/favorited
https://yuanzhuo.bnu.edu.cn/user/adfc476d96135243cf3b05f1a528e0c10c071b3f/group
https://yuanzhuo.bnu.edu.cn/user/a25884060c733c36d5f0bce326f931c0c6b45d59/favorited
https://yuanzhuo.bnu.edu.cn/user/ad94b63c5d8524cf3d6325c70f12c8b9fc4e5d65/group
https://yuanzhuo.bnu.edu.cn/user/bf1217c59ed41fee3d781d83eea5ed13611b7146/group
https://yuanzhuo.bnu.edu.cn/user/441f886641b9e3d2d2165fc9f6f063e4268977c5/learn
https://yuanzhuo.bnu.edu.cn/user/1f8863f7271f5771e673965cfddc47e96e126e75/following
https://yuanzhuo.bnu.edu.cn/user/dc3698032ed917b49b8824982869a24b2ea368c4/favorited
https://yuanzhuo.bnu.edu.cn/user/80ca684d4f119d7dbabfa4c9a6ce0498a0f9cb1a/group
https://yuanzhuo.bnu.edu.cn/user/4f00eeaddfb8a63d002eb14cdb732bff70f856d1/group
https://yuanzhuo.bnu.edu.cn/user/52ac2943e219925fc1e8ea7344a03cba346e88a7/about
https://yuanzhuo.bnu.edu.cn/user/2419fa1441fbee3c168ebb418dc68d93fc0c261e/group
https://yuanzhuo.bnu.edu.cn/user/4f00eeaddfb8a63d002eb14cdb732bff70f856d1/about
https://yuanzhuo.bnu.edu.cn/user/ae90ffa92aeae2b8f61bd7652979c6bdd1176086/group
