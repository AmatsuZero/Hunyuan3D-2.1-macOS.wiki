# Hunyuan3D-2.1 macOS

在 Apple Silicon 上，从一张照片生成带材质的 3D 模型。这里介绍生成原理，记录实机测试，并提供可复核的数据和成品。

## 使用与原理

- **[安装与运行](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS#readme)**：准备环境和模型，选择命令行或图形界面。
- **[项目架构与技术原理](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/Hunyuan3D%E2%80%902.1%E2%80%90macOS%EF%BC%9A%E9%A1%B9%E7%9B%AE%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86)**：从 Shape 生成几何、Paint 绘制材质讲起，附源码阅读指南和常见问题。

## 实验记录

**当前结论：混合模式保留 rembg / U2NET。** Vision 能降低抠图阶段的内存和安装负担，但没有稳定降低完整生成的内存峰值，红杯浅斑也在复测中再次出现。

| 日期 | 实验 | 回答的问题 |
| --- | --- | --- |
| 2026-12-13 | [U2NET 懒加载与 MLX 成品对照](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/U2NET-lazy-loading-and-MLX-2026-12-13) | 透明图能省多少内存？为什么换成同权重 MLX 后，红杯仍有变化？ |
| 2026-12-12 | [前景推理的内存与依赖](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/%E5%89%8D%E6%99%AF%E6%8E%A8%E7%90%86%E7%9A%84%E5%86%85%E5%AD%98%E4%B8%8E%E4%BE%9D%E8%B5%96) | 去掉 ONNX 能省多少？八次完整生成能否复现之前的峰值差距？ |
| 2026-12-11 | [推理性能与杯壁浅斑归因](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/macOS-MLX-performance-and-Vision-attribution-2026-12-11) | 三种后端各慢在哪里？为什么浅斑跟着白模变化？ |
| 2026-12-10 | [Vision 与 rembg 实机对照](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/Vision-rembg-macOS-2026-12-10) | 同一张原图换抠图引擎，最终模型看起来有什么不同？ |

## 数据与成品

- [12 月 13 日的入口记录、内存曲线与红杯四视图](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/U2NET-lazy-loading-and-MLX-2026-12-13#%E5%A4%8D%E6%A0%B8%E6%95%B0%E6%8D%AE)
- [12 月 12 日：测量表、杯壁裁片与成品四视图](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/%E5%89%8D%E6%99%AF%E6%8E%A8%E7%90%86%E7%9A%84%E5%86%85%E5%AD%98%E4%B8%8E%E4%BE%9D%E8%B5%96#%E5%A4%8D%E6%A0%B8%E6%95%B0%E6%8D%AE)
- [12 月 10 日：三张原图、证据包与五份 PBR 模型](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/Vision-rembg-macOS-2026-12-10#%E6%95%B0%E6%8D%AE%E5%9B%BE%E7%89%87%E5%92%8C%E6%A8%A1%E5%9E%8B%E4%B8%8B%E8%BD%BD)
