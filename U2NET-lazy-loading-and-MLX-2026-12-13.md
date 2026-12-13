[Wiki 首页](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki) / 实验记录 · 2026-12-13 · [上次实验](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/%E5%89%8D%E6%99%AF%E6%8E%A8%E7%90%86%E7%9A%84%E5%86%85%E5%AD%98%E4%B8%8E%E4%BE%9D%E8%B5%96)

# U2NET 什么时候加载，换成 MLX 会怎样？

**保留 rembg / U2NET，把初始化推迟到首张需要抠图的图片。** 在只加载前景模块的进程里，处理透明机器人后，懒加载让 RSS 少了 **494 MiB**。首张 RGB 咖啡要多等 **0.73 秒**。一旦会话已经建立，两种策略的内存就很接近。

另一项实验让 MLX 用同一份权重做分割。它处理咖啡更快，但两次生成的红杯正面都多出一块斑纹。**同权重 MLX 原型到此停止。** 下面的改动仅在实验工作树验证，产品默认引擎和安装依赖均未变更。

[查看测量表和图片](#复核数据) · [下载复核包](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/u2net-2026-12-13/measurements.zip)

## 已经有透明背景，为什么还要加载分割模型？

命令行每次处理一张图。Gradio 和 HTTP 服务会常驻，原版启动时就为抠图创建会话。即使用户只上传已处理好的透明 PNG，也要承担初始化成本。

实验让两个常驻进程走同一套请求顺序。一组启动时就创建会话，另一组等到首张需要分割的图片才导入 rembg、创建会话，后续一直复用。两组都跳过透明机器人，排除了入口修复的影响。

| 位置 | 立即加载 RSS / 物理占用 | 懒加载 RSS / 物理占用 | 处理时间，立即 → 懒加载 |
| --- | ---: | ---: | ---: |
| 启动就绪 | 531.52 / 459.25 | 29.11 / 18.48 | 0.748 → 0.010 秒 |
| 透明机器人 | 532.36 / 459.95 | 38.08 / 27.31 | 均小于 1 毫秒 |
| 首张 RGB 咖啡 | 759.13 / 685.99 | 764.97 / 691.80 | 0.210 → 0.939 秒 |
| RGB 芦荟 | 822.19 / 749.03 | 828.11 / 754.97 | 0.206 → 0.203 秒 |
| 再次咖啡 | 822.63 / 749.47 | 828.86 / 755.70 | 0.195 → 0.192 秒 |

每种策略测 3 个独立进程，交替先后顺序，表中取各组中位数。内存单位 MiB，启动取就绪时刻，图片取返回后 2 秒。RSS 与 macOS physical footprint 是两种计量，不能相加。请求耗时不含解码、空闲和保存。**24 次输出的 RGBA 全通道与单独 alpha 都和原基准逐字节相同**。暖请求吞吐为 4.975 → 5.069 张/秒，样本不足以证明稳定提速。

**494 MiB 适用于隔离的前景进程。** 实际 Gradio 和 API 在启动时还会经 Diffusers 导入 ONNX Runtime，真实服务能省多少仍需单独测量。[上轮约 336 MiB](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/%E5%89%8D%E6%99%AF%E6%8E%A8%E7%90%86%E7%9A%84%E5%86%85%E5%AD%98%E4%B8%8E%E4%BE%9D%E8%B5%96) 的导入范围和保存时点不同，两次结果不能直接相减。

## 为什么还要单独修入口？

观察每张图实际调用分割的次数，顺序为机器人、咖啡、芦荟、再次咖啡。理想结果是 **0 / 1 / 1 / 1**。

| 入口 | 原版 | 仅懒加载 | 懒加载加入口修复 |
| --- | --- | --- | --- |
| CLI，每张图独立启动 | 0 / 1 / 1 / 1 | 0 / 1 / 1 / 1 | CLI 未改 |
| Gradio，默认勾选抠图 | 1 / 1 / 1 / 1 | 1 / 1 / 1 / 1 | 0 / 1 / 1 / 1 |
| HTTP API，默认请求 | 0 / 0 / 0 / 0 | 0 / 0 / 0 / 0 | 0 / 1 / 1 / 1 |

- Gradio 组件会把照片包装成 RGBA。原回调又强制转回 RGB，丢掉了真正的透明背景。实验补丁保留 alpha，有透明像素就直接返回，全不透明的组件输入才交给分割。
- API 原先把输入转为 RGBA，随后才判断是否为 RGB，导致三次 RGB 请求都漏抠，即使 HTTP 返回 200。补丁在转换前看原始模式，并尊重 `remove_background=false`。原始 RGBA 继续保留。
- 两个修复后的服务在启动和透明请求后都没有分割会话，首张 RGB 各创建一个，之后重复使用。另一次测试让首次初始化故意失败，再让四个线程并发重试，只成功创建一个会话，四份输出都与基准相同。

这里验收到 Shape 收到图片为止。CLI 走真实参数解析，Gradio 走组件预处理与回调，API 经进程内 HTTP 请求访问 `POST /generate`。没有覆盖浏览器、真实端口或完整 HTTP 成品下载。下文的成品由专门的配对实验生成。

## 同一份权重，为何还要看成品？

**A** 是现有 rembg / U2NET，使用 ONNX Runtime CPU。**X** 是实验性的 MLX GPU 实现。两者取自同一 ONNX 文件，238 个 FP32 张量经过布局转换再逆转，字节一致。两张 RGB 的缩放、归一化后输入字节也完全一致。

| 输入 | 首次前景 A → X | 暖请求 A → X | RGBA 差异像素 | alpha 最大差 |
| --- | ---: | ---: | ---: | ---: |
| 咖啡 | 953 → 230 ms | 199 → 59 ms | 12,115 / 240,000 | 1 |
| 芦荟 | 945 → 222 ms | 204 → 69 ms | 242 / 1,048,576 | 1 |
| 透明机器人 | 均小于 1 ms | 均小于 1 ms | 0 | 0 |

每种 RGB 每组 3 个新进程，首进程再测两次暖请求。这里两组都从第一次需要抠图时开始计时。最早一次独立 X 冒烟耗时 712 ms，包含首次求值、同步和读回。未清空系统编译缓存。

咖啡的分割概率最大差约 0.000032，转为 8 位蒙版后，边缘平均绝对差达到 0.279 灰阶，超过预设的 0.1。芦荟有 5 个像素的 alpha 在 0 和 1 之间翻转，透明底色使 RGB 通道最大差达到 254。两张图都未通过等价验证。咖啡的 RGBA 各通道最多偏一级，为了看清这种微小差异的后果，额外做了四次完整生成。

![咖啡成品正面。左右两列是 A，中间两列是 X。上半是机位 0，下半是机位 1，各有基色与固定光照。](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/u2net-2026-12-13/front-exploratory.png)

**从左到右是 A、X、X、A。** 旧 Vision 试验中的背面浅斑这次没有复现。新的变化在正面，两张 X 的基色和固定光照图中都能看到棕褐斑纹。看图后在机位 1 选取共同可见的 1,872 个像素，统计水平方向相邻亮度相差超过 10 级的位置，结果为 **0、69、69、0**。这是事后描述，尚不能推断其他图片和种子会出现相同问题。

四份 GLB 都有 40,000 个三角面，两张 2048 × 2048 材质纹理均可解码。两次 A 都有 23,032 个顶点，两次 X 都有 23,500 个。几何也跟着变化，不能把斑纹只归因于材质模型。

## 内存和依赖的账要分开算

| 观察位置 | A | X |
| --- | ---: | ---: |
| 咖啡首次返回 2 秒后的 RSS | 757.25 MiB | 324.55 MiB |
| 同一时刻的 physical footprint | 684.06 MiB | 814.03 MiB |
| 删除会话引用并回收垃圾 2 秒后的 physical footprint | 684.55 MiB | 815.45 MiB |
| 两次完整生成的峰值 RSS | 17.249、21.728 GiB | 21.604、21.649 GiB |

前景 RSS 下降的同时，physical footprint 上升。删除 Python 引用后，分配器仍会保留缓存。两对完整生成按 A 减 X 计算，峰值 RSS 分别节省 **−4.355 和 +0.080 GiB**，两对 X 的系统换入页数也更多。没有满足所有配对均下降、中位至少节省 1 GiB 或 10%、压力和换页无一致恶化的标准。方向仍不确定，未启动固定 RGBA 归因对照。

![内存原始采样。首行是常驻启动到四次请求，中行是咖啡冷暖和清理，末行是四次完整生成。左侧为 RSS，右侧为 physical footprint。](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/u2net-2026-12-13/memory.png)

图中前两行各展示第一对进程，末行展示全部四次生成。中行末尾 X 的骤降来自额外清理 MLX 全局缓存，不能当作自动释放收益。目标采样间隔 20 ms，实际中位约 25 ms，整程最大间隔 5.33 秒，超过 1 秒处断线。整程 RSS 峰值采用进程高水位。

同一混合 UI 环境按已安装文件核算，保留共享依赖并恢复普通版 OpenCV 后，145 个包减到 133 个，逻辑大小少 **61.49 MiB**。不计可编辑的本地扩展、外部命令和字节码。独立环境验证了 X 不依赖 rembg、ORT 或 Torch，但混合 Shape 和 Paint 仍用 Torch。转换工具单列，运行时权重仍约 **167.84 MiB**。这项减包收益仅属于原型，懒加载本身不会减少安装体积。

## 复核数据

测试于 2026 年 12 月 12 至 13 日，Apple M5 Pro、48 GiB、macOS 27.2.1。[产品代码基点 b5fe750](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/tree/b5fe75094d64c65ef77dd9d62527a94458064970)。四次生成复用相同噪声和机位，种子 42，Paint 内部种子 0，Shape 50 步、Paint 15 步、6 视角、512 分辨率。逐次核对 Shape 和 Paint 都读入各自真实前景，成品比较使用固定机位的 384 渲染图。

- [常驻测量 CSV](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/u2net-2026-12-13/life-requests.csv) · [入口记录 CSV](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/u2net-2026-12-13/entries.csv) · [像素与边缘差 CSV](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/u2net-2026-12-13/clean-smoke-pixels.csv) · [四次完整生成 CSV](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/u2net-2026-12-13/full.csv)
- [复核数据 ZIP](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/u2net-2026-12-13/measurements.zip) 内含指标说明、时间序列、配对差、输入哈希、依赖差异与共同可见区域数据。另附[文件 SHA-256](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/u2net-2026-12-13/SHA256SUMS.txt)。
- [正面放大图](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/u2net-2026-12-13/front-exploratory.png) · [背面裁片](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/u2net-2026-12-13/natural-crops.png) · [基色四视图](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/u2net-2026-12-13/natural-albedo-views.png) · [固定光照四视图](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/u2net-2026-12-13/natural-lit-views.png) · [金属度与粗糙度四视图](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/u2net-2026-12-13/natural-mr-views.png) · [内存曲线](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/u2net-2026-12-13/memory.png)
