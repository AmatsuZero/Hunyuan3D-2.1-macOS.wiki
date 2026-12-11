# 苹果系统抠图能否替换 rembg？三张图的 Hunyuan3D 实机对照

**2026-12-10 的发布决定：macOS 混合模式保留 rembg/ONNX 作为默认前景引擎。** Vision 在咖啡样本上抠图更快、进程峰值内存更低，但红色杯壁出现可复现的大块浅色斑。按“最终模型不能有明显可见退化”的既定条件，停止默认切换。这不改变显式启用的独立无 Torch MLX 路径，也不表示 Vision SDK 本身存在缺陷。

## 从原图看成品

![左为咖啡原图，中为 rembg，右为 Apple Vision；红框标出右侧下排两个视角中的杯壁浅色斑](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/vision-rembg-2026-12-10/coffee-review-annotated.png)

**咖啡：** 右侧下排的两个红框标出同一处杯壁浅色斑：左图在杯壁右缘，右图在杯壁左缘。与中栏 rembg 的相同角度对照，没有看到同样的斑块。Vision 的新模型与历史 Vision 成品的网格、UV、两张内嵌纹理像素完全相同。rembg 相对其历史结果的网格和 UV 也相同，四视图共同区域基础色平均绝对差为 0.54/255。输入是单张照片，背面没有实拍真值；这里记录的是可重复的外观风险。

![芦荟两种引擎生成的最终模型四视图，左为 rembg，右为 Vision](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/vision-rembg-2026-12-10/aloe-four-views.jpg)

**细叶芦荟：** 图 A 为 rembg，图 B 为 Vision，均为有效 Gradio 成品。两个模型都是白盆芦荟，叶片和叶尖轮廓不同；没有真值，不能仅靠差异判定优劣。此处复用了已核实哈希的归档，未把修复前的串图算入对照。

**透明机器人：** 两条路径都保留了原图的 RGBA，没有调用分割器。送入 Paint 的 512×512 参考图也逐像素相同。已核验原有 Vision 路径的带材质模型；本轮没有重新各生成一份机器人 GLB，因此不把这一项写成三维成品等价。

## 耗时、内存和质量

咖啡两组都是从原始 RGB 到带材质 GLB 的新进程实测。表中的完整耗时含抠图、固定前景的写入与读回、模型加载、形状、贴图和导出。RSS 是整个进程驻留内存的峰值，不等同于 GPU 显存。

| 咖啡，各 1 次 | 前景提取 | 完整生成 | 峰值 RSS | 成品面数 |
|---|---:|---:|---:|---:|
| rembg / ONNX CPU | 2.95 s | 398.92 s | 21.46 GiB | 40,000 |
| Apple Vision | 0.62 s | 426.86 s | 14.87 GiB | 40,000 |

本机这一次，Vision 减少了约 6.58 GiB 峰值 RSS，完整生成多用约 28 秒。单次样本不能给出一般性的速度排名。另一次只测前景的独立微基准：Vision / rembg 新进程首次调用为 6.37 / 5.78 秒，同进程随后四次中位数为 40.86 / 191.26 毫秒。这两个计时范围不同，不能互相替代。

| 样本与证据 | 输入前景 IoU | 成品四视图轮廓 IoU | 共同可见区域基础色 / 金属粗糙度 MAE |
|---|---:|---|---|
| 咖啡 · 新配对 | 0.99364 | 0.856 / 0.882 / 0.856 / 0.869 | 25.46 / 6.29（0–255） |
| 芦荟 · 新抠图、归档成品 | 0.98106 | 0.839 / 0.864 / 0.839 / 0.835 | 10.47 / 5.79（0–255） |
| 机器人 · 新抠图和 Paint 输入 | 1.00000 | 未做成品配对 | 未做成品配对 |

IoU 是交集面积除以并集面积；输入 alpha 按 ≥128 二值化。成品 IoU 来自几何轮廓，材质误差只比较两侧共同覆盖的像素，两者都不是“准确率”。芦荟归档两次 Gradio 请求耗时为 Vision 1403.39 s、rembg 1415.89 s；采样到的整个服务会话峰值 RSS 为 20.43 / 19.91 GiB。它们来自不同会话和修订，rembg 服务还处理了其他请求，不能据此比较引擎性能。

## 为什么重跑了咖啡、排除了早期芦荟结果

1. **最早的症状是串图。** 同一 Gradio 进程先传咖啡再传芦荟，第二次虽算出了新图特征，却输出了咖啡的顶点和面索引。直接喂已抠好的图、不运行分割也能复现。因此早期芦荟四视图 IoU 约 0.43–0.48 的记录不能用于引擎评估。
2. **修复了两处跨请求缓存。** 只重置 DiT 条件缓存能恢复芦荟的去噪结果，但几何解码器仍在读旧缓存。两处都按请求重置后，同服务「咖啡 → 芦荟 → 咖啡」每次都与各自新进程基准一致；实际 UI 也通过了全透明图报错后的下一次请求。该修复已单独发布于 [main 的 e897ff3](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/commit/e897ff3414b49d8a08fcdbf8a896a9702e2714d5)，没有切换默认引擎。
3. **接着隔离前景变量。** 旧 CLI 的 rembg 路径通常给 Paint 读原图；Vision 候选给它读处理后的图。直接比较这两条默认路径，会同时改变两件事。因此本轮在含缓存修复的验证版 `c0a758d45efbe5f4b15475fe138d379e3d900509`，让每个引擎的 Shape 和 Paint 都读该引擎的同一份 RGBA。尽管原图蒙版重合超过 99%，咖啡成品差异仍复现了。

![历史输入对照：原图和两种引擎的前景处理](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/vision-rembg-2026-12-10/foreground-review.png)

## 如何复核或延续实验

- 使用同一台 Apple M5 Pro（macOS 27.2.1），本地权重、离线、同一兼容环境。这里测试的是混合生成路径；“ONNX CPU”仅指 rembg 的前景提取，并非在 CPU 上执行完整 3D 推理。
- 先按证据包中的 `input-sources.json` 验证原图 SHA-256。分别抽取 RGBA，核对像素和 alpha 哈希。咖啡用新进程将随机种子固定为 42，Shape 50 步，Paint 6 视图 / 512 分辨率，输出内嵌基础色及金属度/粗糙度纹理的 GLB，不从旧 OBJ 恢复。
- 复核本次结论不需要重新推理：下载两份咖啡 GLB 和证据包，比对 SHA-256。包内 `views/` 有从最终 GLB 提取的四视图基础色、金属度/粗糙度和轮廓；`coffee-four-views.json` 保存网格、UV、纹理哈希与逐视图数据。按相机（仰角，方位角）(0,0)、(15,35)、(0,180)、(15,325) 比较，分辨率 384×384。
- 如要验证新的处理方式，先保留同引擎回归，再比较不同引擎。相同 GPU 守卫 `run_checked.py` 和共享 `.gpu.lock` 串行执行；本轮五项新检查均没有排除进程，预检队列均为 0/0。先确认咖啡色斑，再决定是否扩大到其他种子和素材。

## 数据、图片和模型下载

| 内容 | 下载 |
|---|---|
| 三图原始输入、两引擎 RGBA、四视图分层 PNG、测量 JSON、缓存诊断及 GPU 预检摘要 | [实验证据包 ZIP](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/vision-rembg-2026-12-10/evidence.zip) · [指标 CSV](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/vision-rembg-2026-12-10/measurements.csv) · [附件 SHA-256](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/vision-rembg-2026-12-10/SHA256SUMS.txt) |
| 咖啡本轮成品 | [rembg GLB](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/vision-rembg-2026-12-10/coffee-rembg.glb) · [Vision GLB](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/vision-rembg-2026-12-10/coffee-vision.glb) |
| 芦荟归档成品 | [rembg GLB](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/vision-rembg-2026-12-10/aloe-rembg.glb) · [Vision GLB](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/vision-rembg-2026-12-10/aloe-vision.glb) |
| 透明机器人归档成品 | [保留原始 alpha 的 GLB](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/vision-rembg-2026-12-10/robot-preserved-alpha.glb) |
| 原尺寸对照图 | [咖啡（无标注原图）](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/vision-rembg-2026-12-10/coffee-review.jpg) · [芦荟](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/vision-rembg-2026-12-10/aloe-four-views.jpg) · [输入前景](https://raw.githubusercontent.com/wiki/AmatsuZero/Hunyuan3D-2.1-macOS/assets/vision-rembg-2026-12-10/foreground-review.png) |

咖啡原图来自 [scikit-image 的 data.coffee](https://scikit-image.org/docs/stable/api/skimage.data.html#skimage.data.coffee)；芦荟和机器人为 Hunyuan3D 项目示例。证据包内记录源文件名、像素尺寸及哈希。五份公开 GLB 均已删除导出器写入的本机源路径；模型和纹理所在的二进制块逐字节未变。原始与公开文件的 SHA-256 映射见包内 `published-glbs.json`，下载请使用公开附件校验清单。

## 后续实验（2026-12-11）

2×2 白模与 Paint 参考图对照、杯壁位置索引干预、三后端性能基准及系统图像 API 的依赖和内存结论，见[后续实验报告](macOS-MLX-performance-and-Vision-attribution-2026-12-11)。
