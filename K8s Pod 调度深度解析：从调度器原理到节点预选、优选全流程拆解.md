# K8s Pod 调度深度解析：从调度器原理到节点预选、优选全流程拆解.md
## 前言
Kubernetes（简称K8s）作为容器编排平台，核心能力之一就是自动完成Pod的调度。很多运维、开发同学日常使用K8s，只需要编写Deployment、StatefulSet资源清单提交给APIServer，并不关心Pod最终会被调度到集群哪个节点上。但当集群规模变大、业务出现Pod调度失败、节点负载不均衡、业务实例扎堆部署引发单点故障时，调度相关的问题就会集中暴露。

想要解决这类线上问题，不能只停留在会写`nodeSelector`、污点容忍这类简单配置，需要理解K8s默认调度器的完整工作链路：调度器监听Pod、筛选可用节点、对节点打分排序，最后完成节点绑定。本文将从底层原理入手，完整拆解预选、优选两大核心阶段，同时结合亲和性、污点、调度失败排查等实战内容，把Pod调度整个流程讲透。

## 一、K8s调度器基础原理
### 1. 调度器的定位
K8s集群组件中，kube-scheduler是独立的控制平面组件，它的核心职责：**为新建的未绑定节点的Pod，在集群中挑选一个最合适的节点，然后把Pod和目标节点做绑定**。

> 注意：调度器只负责“选节点”，真正创建并启动容器的工作，是目标节点上的kubelet完成。调度成功仅仅代表选定节点，不代表Pod一定能正常运行。

调度器的工作模式是**事件驱动+循环调度**：
1. 持续监听APIServer，获取所有`.spec.nodeName`为空的Pod（还没有绑定节点的Pod）；
2. 拿到待调度Pod后，执行调度算法，筛选、打分，选出最优节点；
3. 尝试向APIServer发起绑定操作，将Pod绑定到目标节点；
4. 绑定成功后，对应节点kubelet感知到Pod资源，拉取镜像、启动容器；
5. 如果绑定失败（比如并发调度冲突，其他调度抢占了节点），调度器会重新进入调度循环，再次选节点。

### 2. 调度的并发竞争问题
K8s调度存在**抢占式竞争**。当短时间大量Pod同时创建，多个Pod进入调度流程，可能出现多个调度协程同时选中同一个节点。此时第一个成功提交绑定请求的Pod会抢占节点资源，其余Pod的绑定请求会被APIServer拒绝，触发调度重试。这也是高并发创建Pod场景下，部分Pod短暂处于Pending状态的常见原因。

## 二、调度完整两大阶段：预选(Predicates) + 优选(Priorities)
K8s默认调度器调度算法分为两大阶段，**先预选过滤掉不符合条件的节点，再对剩下合格节点打分排序**。只有通过预选的节点，才有资格进入优选打分环节。

> 版本说明：新版K8s已经将Predicates重命名为Filter（过滤器），Priorities改名为Score（打分），但行业内依旧大量沿用预选、优选的叫法。

### 阶段1：预选（Filter 过滤阶段）
预选阶段是**硬条件判断**，只要节点不满足任意一条过滤规则，直接被剔除，不会进入打分。所有预选规则是“与”关系，全部满足才算通过。

下面介绍几个内置核心预选过滤器：
1. **NodeResourcesFit 资源适配过滤器**
检查节点剩余CPU、内存、Pod数量，是否满足Pod资源请求`requests`。这里判断的是Pod声明的requests，不是limits，也不是节点当前实际负载。如果节点剩余资源不足以满足Pod的requests，直接过滤。
> 很多人踩坑：节点看top还有空闲内存，但Pod调度失败Pending，大概率就是requests总和超过节点可分配资源。

2. **NodeName 节点名称过滤器**
如果Pod清单指定`spec.nodeName`，直接校验节点名称是否匹配。一旦指定nodeName，调度器不再做任何调度逻辑，直接绑定指定节点，跳过预选优选。

3. **NodeSelector 节点标签过滤器**
校验Pod中`nodeSelector`定义的标签，节点必须拥有全部对应的标签键值对，否则过滤。

4. **TaintsTolerations 污点容忍过滤器**
节点配置污点（Taint），Pod必须拥有对应的容忍（Toleration）才能调度到该节点。例如节点打上`node-role.kubernetes.io/control-plane`污点，默认禁止普通业务Pod调度到控制平面节点。

5. **PodAffinity / PodAntiAffinity Pod亲和与反亲和过滤器**
- Pod亲和：要求Pod和**已存在的指定Pod**部署在同一拓扑域（同一节点/同一机房）；
- Pod反亲和：要求Pod和指定Pod**不能部署在同一拓扑域**，常用于高可用，避免多个副本落在同一个节点，节点宕机全部实例挂掉。

6. **Volume相关过滤器**
检查存储卷的挂载限制，比如PV/PVC的节点亲和、本地存储卷只能挂载到特定节点，校验节点是否可以挂载Pod需要的存储资源。

预选阶段执行完毕后，会得到一个**候选节点列表**。如果候选列表为空，Pod直接进入Pending状态，事件中会报调度失败：`0/3 nodes are available`，后面会列出是哪条预选规则不满足。

### 阶段2：优选（Score 打分阶段）
预选筛掉不合格节点之后，调度器对剩余候选节点**打分**，分数范围0~100分，分数越高越优先。调度器内置多个打分插件，每个插件独立打分，最后按权重加权求和，得到节点总分，选择总分最高节点。

核心内置打分插件：
1. **NodeResourcesBalancedAllocation 资源均衡打分**
目标：让节点CPU、内存使用率尽量均衡。优先选择资源使用更均衡的节点，避免出现部分节点内存打满、CPU空闲，另一些节点CPU高负载内存空闲的情况。

2. **NodeResourcesLeastAllocated 最少资源优先**
优先选择剩余资源更多的节点，分散Pod，防止Pod集中部署在少数节点，适合大部分通用业务集群。

3. **ImageLocality 本地镜像优先**
如果节点本地已经存在Pod所需容器镜像，给节点加分。镜像已经存在，kubelet不需要拉取镜像，Pod启动速度更快。

4. **PodTopologySpread Pod拓扑分布约束打分**
配合Pod拓扑分布约束，让Pod副本在不同拓扑域（节点、可用区）均匀分布，避免副本扎堆。

5. **InterPodAffinity 亲和性打分**
根据Pod亲和规则，符合亲和条件的节点额外加分。

> 重点：打分只是偏好，不是硬性约束。哪怕某个节点分数很高，也不代表一定会选中；并发调度场景下绑定竞争会改变最终结果。

## 三、Pod绑定流程与调度失败之后的重试机制
调度器选出最优节点后，不会直接修改Pod对象。出于并发安全，调度器会创建`Binding`请求提交给APIServer。
1. APIServer校验Binding请求合法性；
2. 校验通过，修改Pod的`spec.nodeName`，完成节点绑定；
3. 一旦绑定成功，Pod归属该节点，kubelet很快感知Pod；
4. 若绑定失败（并发冲突、节点资源瞬间被抢占），调度器会放弃本次选中节点，重新进入调度循环，重新执行预选+优选。

如果多次调度重试依旧找不到可用节点，Pod会持续处于Pending状态，我们可以通过`kubectl describe pod xxx`查看Events事件，定位失败原因：
- 资源不足：NodeResourcesFit不满足；
- 标签不匹配：nodeSelector不匹配；
- 污点没有容忍：Taints相关报错；
- Pod反亲和不满足：拓扑域内副本数量超限；
- 存储卷无法挂载：PV/PVC节点亲和校验失败。

## 四、常用调度策略实战要点
### 1. nodeSelector：简单节点标签调度
最简单的节点定向调度，给节点打标签`kubectl label nodes node-01 env=prod`，Pod清单配置nodeSelector：
```yaml
spec:
  nodeSelector:
    env: prod
```
缺点：只能做精确匹配，不支持复杂的逻辑判断，灵活性差。

### 2. Taint & Toleration 污点与容忍
节点污点是节点拒绝Pod的机制。节点打上污点，只有带对应容忍的Pod才能调度。
```bash
# 给节点添加污点，禁止普通Pod调度
kubectl taint nodes node-02 key=value:NoSchedule
```
- NoSchedule：新Pod不能调度上去，已运行Pod不受影响；
- NoExecute：不仅不能调度新Pod，还会驱逐节点上不具备容忍的存量Pod；
- PreferNoSchedule：优选阶段尽量不调度，属于软限制，不是硬性阻止。

### 3. Pod亲和与反亲和
适合高可用业务，例如部署Web服务，配置Pod反亲和，保证多个副本不在同一个节点，防止单节点故障导致业务全部不可用。
核心要点：拓扑域`topologyKey`一般使用`kubernetes.io/hostname`代表节点维度。

### 4. Pod拓扑分布约束
相比Pod反亲和，拓扑分布约束更灵活，控制Pod副本在节点、可用区均匀分布，是生产集群高可用推荐方案。

## 五、自定义调度扩展：调度器扩展机制
K8s调度器支持多种扩展方式，满足业务特殊调度需求：
1. **调度插件（Scheduler Plugin）**：K8s 1.18+ 主推架构，可以在预选、打分、绑定等各个阶段自定义插件，替换、新增调度逻辑，是主流扩展方案；
2. **外部调度器**：自定义独立调度器，Pod通过`spec.schedulerName`指定使用自定义调度器，和默认kube-scheduler并行工作；
3. **调度抢占**：高优先级Pod，在资源不足时，可以抢占低优先级Pod资源，驱逐低优先级Pod，保障核心业务运行。

> 抢占机制注意：抢占会直接删除低优先级Pod，会造成业务中断，生产环境使用必须充分评估。

## 六、生产集群调度常见坑总结
1. 只看节点实际负载，忽略Pod requests：调度器判断资源基于requests，不是节点实时使用率，这是最常见误区；
2. 大量Pod同时创建引发调度竞争：短时间批量创建Pod，部分Pod短暂Pending，属于正常调度竞争现象；
3. 污点类型混淆：误将PreferNoSchedule当成硬性禁止调度；
4. Pod反亲和配置错误导致Pod无法调度：拓扑域内副本数量达到上限，没有多余节点；
5. 拓扑分布约束配置不合理，引发副本无法扩容；
6. 调度成功不等于Pod能正常运行：调度只负责选节点，镜像拉取失败、容器启动命令错误、存储挂载失败都只会在kubelet阶段出现。

## 七、总结
K8s Pod调度的核心逻辑可以概括一句话：**调度器监听未绑定节点的Pod，预选阶段过滤掉所有不满足硬约束的节点，剩下节点通过多个打分插件加权计算总分，选出最优节点尝试绑定；绑定失败则重试，无可用候选节点Pod进入Pending**。

预选是硬性门槛，优选是择优偏好。污点容忍、nodeSelector、Pod亲和反亲和、拓扑分布约束都作用在预选过滤阶段；资源均衡、本地镜像、资源剩余量等属于优选打分策略。

理解这套完整链路之后，再遇到Pod Pending、集群节点负载不均、业务实例单点扎堆等问题，就可以顺着调度流程定位根因，而不是单纯依靠网上复制yaml配置。生产环境可以结合业务高可用要求，合理组合各类调度策略，实现集群资源高效分配与业务容灾能力提升。





https://www.720yuntu.com/tour/62c1a840cb153587
https://www.720yuntu.com/tour/a228ddeb59268aa4
https://www.720yuntu.com/tour/389a8634a4bc6d66
https://www.720yuntu.com/tour/389a8634a4bc6d66
https://www.720yuntu.com/tour/df6f950a582634a9
https://www.720yuntu.com/tour/c61da3e5cd176fdb
https://www.720yuntu.com/tour/f4b323d680360da3
https://www.720yuntu.com/tour/cf60dde66a616ea4
https://www.720yuntu.com/tour/31798d2fc7b791fa
https://www.720yuntu.com/tour/e6e4b40c5c5a7464
https://www.720yuntu.com/tour/486dc4fb01425ebd
https://www.720yuntu.com/tour/486dc4fb01425ebd
https://www.720yuntu.com/tour/cd19b7445755b36e
https://www.720yuntu.com/tour/5257c5f739f59894
https://www.720yuntu.com/tour/96fb73ac8b3e872e
https://www.720yuntu.com/tour/fa7acde4384f1ea4
https://www.720yuntu.com/tour/d5f6eff77857269a
https://www.720yuntu.com/tour/fd251f3f1a0cfaa4
https://www.720yuntu.com/tour/c464ff612bb6e1f6
https://www.720yuntu.com/tour/4e92014e23ded826
https://www.720yuntu.com/tour/dcf91b4995abd61f
https://www.720yuntu.com/tour/77002202c38b32b1
https://www.720yuntu.com/tour/5523f939b136fe51
https://www.720yuntu.com/tour/bce1cf80d2aaff05
https://www.720yuntu.com/tour/51e14e10e9079b2d
https://www.720yuntu.com/tour/71671d0f72e070ff
https://www.720yuntu.com/tour/6409d07dbf592b1b
https://www.720yuntu.com/tour/a74d1b9bd54455b5
https://www.720yuntu.com/tour/c8187146841b75ad
https://www.720yuntu.com/tour/12f6e5f76d470cd1
https://www.720yuntu.com/tour/dfca312ccdef4d2c
https://www.720yuntu.com/tour/ca49a9569df638c7
https://www.720yuntu.com/tour/93c400b1dbb3c437
https://www.720yuntu.com/tour/5dff01dbf99beb89
https://www.720yuntu.com/tour/2cee08cd1132aad1
https://www.720yuntu.com/tour/eccb1acbbaed50ef
https://www.720yuntu.com/tour/d91605079deacdc4
https://www.720yuntu.com/tour/2edec936d8154b7e
https://www.720yuntu.com/tour/f7e6aed658e31940
https://www.720yuntu.com/tour/8873fb9889ee593b
https://www.720yuntu.com/tour/99d00d57858dbca6
https://www.720yuntu.com/tour/7be0d14845640290
https://www.720yuntu.com/tour/c6a799d29492e25a
https://www.720yuntu.com/tour/6ed118369f3b6304
https://www.720yuntu.com/tour/0514bb8aa8ffd0e1
https://www.720yuntu.com/tour/499bb6b32fb79778
https://www.720yuntu.com/tour/29e9218b8ce47173
https://www.720yuntu.com/tour/ad9e49ff0dedd1af
https://www.720yuntu.com/tour/a03dc9b7afd99991
https://www.720yuntu.com/tour/1f1a71f5abc4cf55
https://www.720yuntu.com/tour/7dec165f72f71b5f
https://www.720yuntu.com/tour/4aa16984012d2a27
https://www.720yuntu.com/tour/b61a435c74e28698
https://www.720yuntu.com/tour/f6bb08207e8fc639
https://www.720yuntu.com/tour/04c8f54e014f1944
https://www.720yuntu.com/tour/75dea68110a90d2b
https://www.720yuntu.com/tour/9397c2fb523e86b3
https://www.720yuntu.com/tour/f8846c8d5a5eccdb
https://www.720yuntu.com/tour/ffc6b88a323bcd6a
https://www.720yuntu.com/author?pk=131835
https://www.720yuntu.com/author?pk=131834
https://720yuntu.zhuangneizhu.com/tour/62c1a840cb153587
https://720yuntu.zhuangneizhu.com/tour/a228ddeb59268aa4
https://720yuntu.zhuangneizhu.com/tour/389a8634a4bc6d66
https://720yuntu.zhuangneizhu.com/tour/389a8634a4bc6d66
https://720yuntu.zhuangneizhu.com/tour/df6f950a582634a9
https://720yuntu.zhuangneizhu.com/tour/c61da3e5cd176fdb
https://720yuntu.zhuangneizhu.com/tour/f4b323d680360da3
https://720yuntu.zhuangneizhu.com/tour/cf60dde66a616ea4
https://720yuntu.zhuangneizhu.com/tour/31798d2fc7b791fa
https://720yuntu.zhuangneizhu.com/tour/e6e4b40c5c5a7464
https://720yuntu.zhuangneizhu.com/tour/486dc4fb01425ebd
https://720yuntu.zhuangneizhu.com/tour/486dc4fb01425ebd
https://720yuntu.zhuangneizhu.com/tour/cd19b7445755b36e
https://720yuntu.zhuangneizhu.com/tour/5257c5f739f59894
https://720yuntu.zhuangneizhu.com/tour/96fb73ac8b3e872e
https://720yuntu.zhuangneizhu.com/tour/fa7acde4384f1ea4
https://720yuntu.zhuangneizhu.com/tour/d5f6eff77857269a
https://720yuntu.zhuangneizhu.com/tour/fd251f3f1a0cfaa4
https://720yuntu.zhuangneizhu.com/tour/c464ff612bb6e1f6
https://720yuntu.zhuangneizhu.com/tour/4e92014e23ded826
https://720yuntu.zhuangneizhu.com/tour/dcf91b4995abd61f
https://720yuntu.zhuangneizhu.com/tour/77002202c38b32b1
https://720yuntu.zhuangneizhu.com/tour/5523f939b136fe51
https://720yuntu.zhuangneizhu.com/tour/bce1cf80d2aaff05
https://720yuntu.zhuangneizhu.com/tour/51e14e10e9079b2d
https://720yuntu.zhuangneizhu.com/tour/71671d0f72e070ff
https://720yuntu.zhuangneizhu.com/tour/6409d07dbf592b1b
https://720yuntu.zhuangneizhu.com/tour/a74d1b9bd54455b5
https://720yuntu.zhuangneizhu.com/tour/c8187146841b75ad
https://720yuntu.zhuangneizhu.com/tour/12f6e5f76d470cd1
https://720yuntu.zhuangneizhu.com/tour/dfca312ccdef4d2c
https://720yuntu.zhuangneizhu.com/tour/ca49a9569df638c7
https://720yuntu.zhuangneizhu.com/tour/93c400b1dbb3c437
https://720yuntu.zhuangneizhu.com/tour/5dff01dbf99beb89
https://720yuntu.zhuangneizhu.com/tour/2cee08cd1132aad1
https://720yuntu.zhuangneizhu.com/tour/eccb1acbbaed50ef
https://720yuntu.zhuangneizhu.com/tour/d91605079deacdc4
https://720yuntu.zhuangneizhu.com/tour/2edec936d8154b7e
https://720yuntu.zhuangneizhu.com/tour/f7e6aed658e31940
https://720yuntu.zhuangneizhu.com/tour/8873fb9889ee593b
https://720yuntu.zhuangneizhu.com/tour/99d00d57858dbca6
https://720yuntu.zhuangneizhu.com/tour/7be0d14845640290
https://720yuntu.zhuangneizhu.com/tour/c6a799d29492e25a
https://720yuntu.zhuangneizhu.com/tour/6ed118369f3b6304
https://720yuntu.zhuangneizhu.com/tour/0514bb8aa8ffd0e1
https://720yuntu.zhuangneizhu.com/tour/499bb6b32fb79778
https://720yuntu.zhuangneizhu.com/tour/29e9218b8ce47173
https://720yuntu.zhuangneizhu.com/tour/ad9e49ff0dedd1af
https://720yuntu.zhuangneizhu.com/tour/a03dc9b7afd99991
https://720yuntu.zhuangneizhu.com/tour/1f1a71f5abc4cf55
https://720yuntu.zhuangneizhu.com/tour/7dec165f72f71b5f
https://720yuntu.zhuangneizhu.com/tour/4aa16984012d2a27
https://720yuntu.zhuangneizhu.com/tour/b61a435c74e28698
https://720yuntu.zhuangneizhu.com/tour/f6bb08207e8fc639
https://720yuntu.zhuangneizhu.com/tour/04c8f54e014f1944
https://720yuntu.zhuangneizhu.com/tour/75dea68110a90d2b
https://720yuntu.zhuangneizhu.com/tour/9397c2fb523e86b3
https://720yuntu.zhuangneizhu.com/tour/f8846c8d5a5eccdb
https://720yuntu.zhuangneizhu.com/tour/ffc6b88a323bcd6a
