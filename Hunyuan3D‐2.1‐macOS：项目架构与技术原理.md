<h1><span>Hunyuan3D-2.1-macOS：项目架构与技术原理</span></h1><blockquote><p><span>面向普通软件开发者的 3D 生成技术入门指南。不要求具备机器学习、大模型或计算机图形学背景。</span></p></blockquote><h2><span>目录</span></h2><ul><li><p><a href="#1-项目简介"><span>1. 项目简介</span></a></p></li><li><p><a href="#2-整体生成流程"><span>2. 整体生成流程</span></a></p></li><li><p><a href="#3-shape三维几何生成"><span>3. Shape：三维几何生成</span></a></p></li><li><p><a href="#4-paint纹理与材质生成"><span>4. Paint：纹理与材质生成</span></a></p></li><li><p><a href="#5-shape-与-paint-的关系"><span>5. Shape 与 Paint 的关系</span></a></p></li><li><p><a href="#6-macos-平台适配与优化"><span>6. macOS 平台适配与优化</span></a></p></li><li><p><a href="#7-模型生成的能力边界"><span>7. 模型生成的能力边界</span></a></p></li><li><p><a href="#8-项目技术组成"><span>8. 项目技术组成</span></a></p></li><li><p><a href="#9-源码阅读指南"><span>9. 源码阅读指南</span></a></p></li><li><p><a href="#10-常见问题"><span>10. 常见问题</span></a></p></li><li><p><a href="#11-术语表"><span>11. 术语表</span></a></p></li><li><p><a href="#12-参考资料"><span>12. 参考资料</span></a></p></li></ul><h2><span>1. 项目简介</span></h2><p><a href="https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS"><span>Hunyuan3D-2.1-macOS</span></a><span> 是基于腾讯 </span><a href="https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1"><span>Hunyuan3D-2.1</span></a><span> 的 Apple Silicon 优化项目。</span></p><p><span>项目的核心能力是：</span></p><p><strong><span>输入一张普通的二维图片，自动生成一个具有完整三维几何结构、纹理和 PBR 材质的 3D 模型。</span></strong></p><p><span>生成的模型可以进一步导入 Blender、Unity、Unreal Engine 等三维工具和游戏引擎。</span></p><p><span>对于没有机器学习背景的开发者，可以将整个项目理解为一条自动化的 3D 建模生产线，其中包含两个核心模型：</span></p>
模型 | 职责 | 通俗理解 | 参数规模
-- | -- | -- | --
Hunyuan3D-Shape | 三维几何生成 | 雕塑师 | 3.3B
Hunyuan3D-Paint | 纹理与材质生成 | 美术师 | 2B

<h2><span>12. 参考资料</span></h2><ul><li><p><a href="https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS"><span>Hunyuan3D-2.1-macOS</span></a></p></li><li><p><a href="https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1"><span>Tencent Hunyuan3D-2.1</span></a></p></li><li><p><a href="https://arxiv.org/abs/2506.15442"><span>Hunyuan3D 2.1: From Images to High-Fidelity 3D Assets with Production-Ready PBR Material</span></a></p></li><li><p><a href="https://arxiv.org/abs/2501.12202"><span>Hunyuan3D 2.0: Scaling Diffusion Models for High Resolution Textured 3D Assets Generation</span></a></p></li><li><p><a href="https://github.com/ml-explore/mlx"><span>Apple MLX</span></a></p></li><li><p><a href="https://developer.apple.com/metal/"><span>Apple Metal</span></a></p></li><li><p><a href="https://developer.apple.com/documentation/vision"><span>Apple Vision</span></a></p></li><li><p><a href="https://www.khronos.org/gltf/"><span>Khronos glTF</span></a></p></li></ul><div><hr></div><h2><span>总结</span></h2><p><span>从最简单的角度理解：</span></p><ul><li><p><strong><span>Shape 决定物体长什么样。</span></strong></p></li><li><p><strong><span>Paint 决定物体看起来是什么质感。</span></strong></p></li><li><p><strong><span>计算机图形学负责将 AI 生成的数据转换成可使用的三维资产。</span></strong></p></li><li><p><strong><span>MLX 和 Metal 负责让这些计算更加高效地运行在 Apple Silicon 上。</span></strong></p></li></ul><p><span>Hunyuan3D-2.1-macOS 不仅是一个 AI 模型的移植项目，也是机器学习、计算机图形学、GPU 高性能计算和传统软件工程相结合的实践项目。</span></p><p><span>其目标是让高质量的三维资产生成能力能够在 Apple Silicon 设备上高效、本地化地运行。</span></p><p><span>无论开发者来自机器学习、图形学、游戏引擎还是 Apple 平台开发领域，都可以从自己熟悉的技术方向出发，逐步理解并参与这个项目。</span></p># Hunyuan3D-2.1-macOS：项目架构与技术原理

> 面向普通软件开发者的 3D 生成技术入门指南。不要求具备机器学习、大模型或计算机图形学背景。

## 目录

- [1. 项目简介](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/Hunyuan3D%E2%80%902.1%E2%80%90macOS%EF%BC%9A%E9%A1%B9%E7%9B%AE%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86/_edit#1-%E9%A1%B9%E7%9B%AE%E7%AE%80%E4%BB%8B)
- [2. 整体生成流程](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/Hunyuan3D%E2%80%902.1%E2%80%90macOS%EF%BC%9A%E9%A1%B9%E7%9B%AE%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86/_edit#2-%E6%95%B4%E4%BD%93%E7%94%9F%E6%88%90%E6%B5%81%E7%A8%8B)
- [3. Shape：三维几何生成](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/Hunyuan3D%E2%80%902.1%E2%80%90macOS%EF%BC%9A%E9%A1%B9%E7%9B%AE%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86/_edit#3-shape%E4%B8%89%E7%BB%B4%E5%87%A0%E4%BD%95%E7%94%9F%E6%88%90)
- [4. Paint：纹理与材质生成](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/Hunyuan3D%E2%80%902.1%E2%80%90macOS%EF%BC%9A%E9%A1%B9%E7%9B%AE%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86/_edit#4-paint%E7%BA%B9%E7%90%86%E4%B8%8E%E6%9D%90%E8%B4%A8%E7%94%9F%E6%88%90)
- [5. Shape 与 Paint 的关系](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/Hunyuan3D%E2%80%902.1%E2%80%90macOS%EF%BC%9A%E9%A1%B9%E7%9B%AE%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86/_edit#5-shape-%E4%B8%8E-paint-%E7%9A%84%E5%85%B3%E7%B3%BB)
- [6. macOS 平台适配与优化](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/Hunyuan3D%E2%80%902.1%E2%80%90macOS%EF%BC%9A%E9%A1%B9%E7%9B%AE%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86/_edit#6-macos-%E5%B9%B3%E5%8F%B0%E9%80%82%E9%85%8D%E4%B8%8E%E4%BC%98%E5%8C%96)
- [7. 模型生成的能力边界](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/Hunyuan3D%E2%80%902.1%E2%80%90macOS%EF%BC%9A%E9%A1%B9%E7%9B%AE%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86/_edit#7-%E6%A8%A1%E5%9E%8B%E7%94%9F%E6%88%90%E7%9A%84%E8%83%BD%E5%8A%9B%E8%BE%B9%E7%95%8C)]
- [8. 项目技术组成](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/Hunyuan3D%E2%80%902.1%E2%80%90macOS%EF%BC%9A%E9%A1%B9%E7%9B%AE%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86/_edit#8-%E9%A1%B9%E7%9B%AE%E6%8A%80%E6%9C%AF%E7%BB%84%E6%88%90)
- [9. 源码阅读指南](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/Hunyuan3D%E2%80%902.1%E2%80%90macOS%EF%BC%9A%E9%A1%B9%E7%9B%AE%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86/_edit#9-%E6%BA%90%E7%A0%81%E9%98%85%E8%AF%BB%E6%8C%87%E5%8D%97)
- [10. 常见问题](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/Hunyuan3D%E2%80%902.1%E2%80%90macOS%EF%BC%9A%E9%A1%B9%E7%9B%AE%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86/_edit#10-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)
- [11. 术语表](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/Hunyuan3D%E2%80%902.1%E2%80%90macOS%EF%BC%9A%E9%A1%B9%E7%9B%AE%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86/_edit#11-%E6%9C%AF%E8%AF%AD%E8%A1%A8)
- [12. 参考资料](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/wiki/Hunyuan3D%E2%80%902.1%E2%80%90macOS%EF%BC%9A%E9%A1%B9%E7%9B%AE%E6%9E%B6%E6%9E%84%E4%B8%8E%E6%8A%80%E6%9C%AF%E5%8E%9F%E7%90%86/_edit#12-%E5%8F%82%E8%80%83%E8%B5%84%E6%96%99)

## 1. 项目简介

[Hunyuan3D-2.1-macOS](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS)是基于腾讯 [Hunyuan3D-2.1](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) 的 Apple Silicon 优化项目。

项目的核心能力是：

**输入一张普通的二维图片，自动生成一个具有完整三维几何结构、纹理和 PBR 材质的 3D 模型。**

生成的模型可以进一步导入 Blender、Unity、Unreal Engine 等三维工具和游戏引擎。

对于没有机器学习背景的开发者，可以将整个项目理解为一条自动化的 3D 建模生产线，其中包含两个核心模型：

| 模型 | 职责 | 通俗理解 | 参数规模 |
| --- | --- | --- | --- |
| Hunyuan3D-Shape | 三维几何生成 | 雕塑师 | 3.3B |
| Hunyuan3D-Paint | 纹理与材质生成 | 美术师 | 2B |

Shape 负责决定物体的形状，Paint 负责决定物体的外观。

两者相互配合，但也可以独立使用。

macOS Fork 的主要目标是在尽可能保持原有生成能力的基础上，利用 Apple Silicon、MLX、Metal 及统一内存架构，实现更加高效的本地 3D 资产生成。

## 2. 整体生成流程

假设我们希望将一张机器人的照片转换成 3D 模型。

整个处理过程可以简化为以下几个阶段：

```mermaid
flowchart TD
    A["输入二维图片<br/>PNG / JPEG"]
    B["图像预处理<br/>背景移除、主体提取"]
    C["Shape<br/>三维几何生成"]
    D["Mesh<br/>无纹理白模"]
    E["Paint<br/>纹理与 PBR 材质生成"]
    F["完整三维资产<br/>GLB"]

    A --> B
    B --> C
    C --> D
    D --> E
    B --> E
    E --> F
```

| 阶段 | 输入 | 输出 |
| --- | --- | --- |
| 图像预处理 | 原始图片 | 主体图片 |
| Shape | 主体图片 | 三维几何网格 |
| Paint | 几何网格、参考图片 | 带纹理和材质的模型 |
| Export | 完整模型数据 | GLB 等资产文件 |

这里需要注意：项目并不是简单地将二维图片拉伸成三维物体。

例如，输入图片只有机器人的正面，但最终生成的模型仍然包含机器人的背面、侧面和顶部。

这是因为模型在训练过程中学习了大量三维物体的结构特征，从而具备推测不可见区域的能力。

不过，这种推测并不意味着还原真实物体。图片中没有展示的部分，本质上是 AI 根据已有知识生成的合理结果。

## 3. Shape：三维几何生成

Shape 是整个项目的几何生成模块。

它的主要任务是回答一个问题：

**这个物体在三维空间中应该是什么形状？**

例如，输入一张汽车照片，Shape 需要推测出：

- 汽车的长、宽、高比例；
- 车身的整体轮廓；
- 车轮的位置与形状；
- 车窗和车顶的结构；
- 图片中没有展示的背面和侧面。

Shape 最终生成的是一个没有纹理的三维网格，也称为白模（Untextured Mesh）。

### 3.1 工作流程

```mermaid
flowchart TD
    A["参考图片"]
    B["图像特征提取<br/>Image Encoder"]
    C["随机 Latent 数据"]
    D["DiT + Flow Matching<br/>迭代生成形状表示"]
    E["三维 Latent"]
    F["VAE Decoder<br/>解码三维表面信息"]
    G["Surface Extraction<br/>提取三角网格"]
    H["Mesh<br/>顶点与三角面"]

    A --> B
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
```

整个过程可以分为四个主要步骤。

### 3.2 图像特征提取

计算机读取一张图片时，最初获得的只是像素数据。

但像素本身并不能直接告诉计算机：

- 图片中的物体是什么；
- 哪些区域属于同一个部件；
- 物体具有怎样的空间结构。

因此，首先需要通过图像编码器（Image Encoder），将图片转换成具有语义信息的特征表示。

可以将其理解为：把一张图片转换成 AI 更容易理解和处理的数据。

这些特征将作为后续三维形状生成过程的参考条件。

### 3.3 从随机数据生成三维形状

Shape 使用了 DiT（Diffusion Transformer）和 Flow Matching 技术。

对于普通开发者，不需要先理解其完整数学原理，可以将这个过程理解为：

**从一组随机数据出发，通过模型反复预测修正方向，逐步得到符合参考图片的三维形状表示。**

```mermaid
flowchart LR
    A["随机噪声"]
    B["初步结构"]
    C["逐步完善"]
    D["三维 Latent"]

    A --> B --> C --> D
```

模型不会在每一步直接修改最终的三角网格，而是在一个称为 Latent Space（潜在空间）的数学表示中进行计算。

Latent 可以理解为一种紧凑的、由神经网络学习得到的数据表示。

使用这种表示的主要好处是，模型不必直接处理庞大的三维网格数据，从而降低生成过程的计算成本。

最终得到的 Latent 包含了生成物体所需的三维形状信息。

### 3.4 VAE Decoder：从 Latent 到三维表面

Latent 虽然包含物体的形状信息，但它并不是一个可以直接交给 Metal、OpenGL 或 Blender 使用的三维模型。

因此，需要通过 VAE Decoder（变分自编码器的解码部分），将 Latent 转换成能够描述物体三维表面的信息。

可以粗略地将这个过程理解为：

```text
紧凑的形状描述
        ↓
解码三维空间中的表面信息
        ↓
提取物体的外部轮廓
```

解码器可以对三维空间中的位置进行查询，预测用于描述物体表面的隐式场信息。

这些信息为后续提取实际的三角网格提供基础。

### 3.5 Mesh Extraction：生成三角网格

最后，通过三维表面提取算法，例如 Marching Cubes，将隐式表面转换成由顶点和三角面组成的 Mesh。

```mermaid
flowchart LR
    A["Latent"]
    B["隐式三维表面"]
    C["三角网格"]
    A --> B --> C
```

Marching Cubes 是一种传统的计算机图形学算法，并不是大语言模型，也不是神经网络。

对于熟悉 Swift 或 Metal 的开发者，最终输出可以简化理解为：

```swift
struct Mesh {
    var vertices: [SIMD3<Float>]
    var indices: [UInt32]
}
```

其中：

- `vertices` 表示三维空间中的顶点位置；
- `indices` 表示哪些顶点组成一个三角面。

实际的 Mesh 还可能包含法线、UV 坐标等额外信息。

到这个阶段，已经可以通过传统的 3D 渲染管线显示模型了，只不过模型还没有丰富的颜色和材质。

### 3.6 Shape 小结

Shape 并不是一个直接输出 OBJ 或 GLB 文件的神经网络，而是一条由机器学习和计算机图形学共同组成的处理流水线。

| 模块 | 作用 | 技术类型 |
| --- | --- | --- |
| Image Encoder | 理解参考图片 | 机器学习 |
| DiT | 生成三维形状表示 | 机器学习 |
| Flow Matching | 引导形状生成过程 | 生成模型技术 |
| VAE Decoder | 解码三维表面信息 | 机器学习 |
| Surface Extraction | 提取三角网格 | 计算机图形学 |
| Mesh Processing | 网格整理与处理 | 计算机图形学 |

## 4. Paint：纹理与材质生成

Shape 解决了物体的几何形状问题，但生成的模型还只是一个没有纹理的雕塑。

Paint 的任务是回答另一个问题：

**这个物体的表面应该是什么颜色、什么材质，以及如何与光线发生作用？**

Paint 的核心思路，是将复杂的三维纹理生成问题转换成多个相互关联的二维图像生成问题。

### 4.1 工作流程

```mermaid
flowchart TD
    A["Shape Mesh"]
    B["网格处理与 UV 展开"]
    C["多视角几何渲染"]
    D["法线图 / 位置图"]
    R["原始参考图片"]
    E["多视角材质生成模型"]
    F["多个视角的 PBR 材质图片"]
    G["图像超分辨率"]
    H["Texture Baking<br/>纹理投影与融合"]
    I["Texture Inpainting<br/>未覆盖区域补全"]
    J["完整 PBR 三维模型"]

    A --> B
    B --> C
    C --> D
    D --> E
    R --> E
    E --> F
    F --> G
    G --> H
    B --> H
    H --> I
    I --> J
```

### 4.2 UV 展开

三维模型是立体的，而用于描述其表面颜色和材质的纹理通常是二维图片。

为了建立两者之间的对应关系，需要使用 UV Mapping。

可以将 UV 展开想象成拆开一个纸盒，并将纸盒的所有表面平铺在桌面上。

```text
       ┌─────┐
       │ Top │
       └─────┘
 ┌─────┬─────┬─────┬─────┐
 │Left │Front│Right│Back │
 └─────┴─────┴─────┴─────┘
       ┌─────┐
       │Bottom
       └─────┘
```

每个三维表面都对应到二维纹理图片上的某个区域。

对于开发者，可以将 UV 理解为每个顶点在纹理图片上的采样坐标：

```swift
struct Vertex {
    var position: SIMD3<Float>
    var normal: SIMD3<Float>
    var uv: SIMD2<Float>
}
```

其中：

- `position` 表示顶点在三维空间的位置；
- `normal` 表示表面的朝向；
- `uv` 表示顶点对应的二维纹理坐标。

在项目中，网格整理和 UV 展开主要由传统图形学算法完成，不需要大型神经网络参与。

### 4.3 多视角渲染

为了给整个模型上色，Paint 需要知道模型在不同角度下的几何结构。

因此，系统会在模型周围设置多个虚拟摄像机，从不同角度渲染模型。

```mermaid
flowchart TD
    A["三维 Mesh"]
    A --> B["正面视角"]
    A --> C["背面视角"]
    A --> D["左侧视角"]
    A --> E["右侧视角"]
    A --> F["其他视角"]
    B --> G["多视角几何信息"]
    C --> G
    D --> G
    E --> G
    F --> G
```

项目示例配置最多使用 6 个视角，实际视角数量和分布由流水线配置决定。

这些渲染结果并不是普通的彩色照片，而是用于描述几何结构的数据，例如：

| 数据 | 作用 |
| --- | --- |
| Normal Map | 描述各个像素所对应的表面朝向 |
| Position Map | 描述各个像素所对应的三维空间位置 |
| Visibility / Mask | 描述有效区域及可见性 |

这些信息能够帮助生成模型了解物体的空间结构，减少生成纹理与实际几何形状不匹配的问题。

### 4.4 多视角纹理生成

接下来，Paint 会将原始参考图片和不同视角的几何信息交给纹理生成模型。

模型基于这些条件，为不同视角生成对应的材质图片。

例如，输入一张黄色机器人的正面图片，模型需要进一步生成机器人侧面、背面等位置的外观。

这里最大的技术难点是多视角一致性（Multi-view Consistency）。

如果每个视角都独立生成，那么可能出现：

- 正面是黄色，背面变成蓝色；
- 左侧存在装饰，右侧装饰突然消失；
- 不同角度的纹理无法自然衔接。

为了缓解这个问题，Paint 的神经网络包含用于多视角信息交互的机制，让不同视角在生成过程中能够共享和关联信息。

Paint 中重要的神经网络组件之一是 UNet。

UNet 可以理解为一个用于图像生成过程中预测和修正数据的神经网络结构。

在 macOS Fork 的混合后端中，Paint 核心 UNet 的部分计算已经迁移至 MLX，以提高 Apple GPU 上的执行效率。

### 4.5 Texture Baking：纹理烘焙

前面的步骤生成的是多个不同视角下的二维材质图片。

但最终需要的是一套能够覆盖整个三维模型表面的统一纹理。

因此，需要将不同视角生成的图片投影回三维模型，再根据 UV 坐标写入纹理图片。

这个过程称为 Texture Baking。

```mermaid
flowchart LR
    A["正面材质"]
    B["侧面材质"]
    C["背面材质"]
    D["纹理投影与融合"]
    E["统一 UV 纹理"]

    A --> D
    B --> D
    C --> D
    D --> E
```

如果多个摄像机能够看到同一个表面，还需要处理不同视角之间的重叠、颜色差异和接缝。

对于没有被摄像机覆盖的区域，则通过 Inpainting 等方式进行补全。

纹理投影、融合和部分补全操作同样属于计算机图形学及图像处理范畴。

### 4.6 PBR：不仅仅是颜色

Hunyuan3D 2.1 的重要升级之一，是支持 PBR（Physically Based Rendering，基于物理的渲染）材质生成。

普通的 RGB 纹理只能描述一个物体表面的颜色。

但现实世界中的物体不仅具有颜色，还具有不同的光学特性。

例如：

| 物体 | 颜色 | 材质特性 |
| --- | --- | --- |
| 金属机器人 | 银色 | 强烈反射环境光 |
| 塑料机器人 | 银灰色 | 非金属，具有一定高光 |
| 水泥雕塑 | 灰色 | 粗糙，反射比较分散 |
| 抛光陶瓷 | 白色 | 表面光滑，具有明显高光 |

这些物体可能具有相似的颜色，但在相同光照条件下的视觉表现完全不同。

为了描述这些差异，Hunyuan3D 2.1 会生成以下核心 PBR 材质信息：

| 材质属性 | 中文名称 | 作用 |
| --- | --- | --- |
| Base Color / Albedo | 基础颜色 | 描述表面的基础颜色 |
| Metallic | 金属度 | 描述表面的金属特性 |
| Roughness | 粗糙度 | 描述表面反射的集中或分散程度 |

```mermaid
flowchart LR
    A["Base Color"]
    B["Metallic"]
    C["Roughness"]
    D["PBR Material"]
    E["3D Renderer"]
    F["最终渲染画面"]
    G["场景光照"]

    A --> D
    B --> D
    C --> D
    D --> E
    G --> E
    E --> F
```

有了这些材质信息之后，模型就能够在支持 PBR 的渲染引擎中，根据场景光照产生相应的视觉效果，而不是始终保持原始图片中固定的光照表现。

### 4.7 Paint 小结

Paint 并不是简单地给三维模型涂上颜色。

它是一套结合神经网络、多视角渲染、UV 展开、纹理烘焙和材质生成的完整流水线。

| 模块 | 技术类型 |
| --- | --- |
| Mesh Processing | 计算机图形学 |
| UV Unwrapping | 计算机图形学 |
| Multi-view Rendering | 计算机图形学 |
| Texture Generation | 机器学习 |
| Super Resolution | 机器学习 |
| Texture Baking | 计算机图形学 |
| Texture Inpainting | 图像及网格处理 |
| PBR Export | 资产工程 |

## 5. Shape 与 Paint 的关系

Shape 和 Paint 虽然组成了完整的三维生成流水线，但它们并不是一个不可拆分的整体。

```mermaid
flowchart TD
    A["参考图片"] --> B["Shape"]
    B --> C["无纹理 Mesh"]
    D["外部已有 Mesh"] --> E["Paint"]
    C --> E
    A --> E
    E --> F["完整 PBR 模型"]
```

这种设计带来了较高的灵活性。

| 使用场景 | 支持情况 |
| --- | --- |
| 从图片生成白模 | 支持 |
| 从图片生成完整三维模型 | 支持 |
| 对已有 Mesh 生成纹理 | 支持 |
| 保留几何结构，重新生成材质 | 支持 |
| 将 Shape 接入其他纹理工具链 | 可以扩展 |
| 将 Paint 接入其他几何生成工具链 | 可以扩展 |

例如，我们可以使用 Blender 手工制作一个模型，然后将这个模型与参考图片交给 Paint，利用 AI 完成纹理生成。

也可以只使用 Shape 生成几何结构，再通过其他软件完成材质设计。

### 5.1 从软件工程角度理解

如果忽略具体的机器学习实现，整个项目的调用逻辑可以抽象成以下 Swift 伪代码：

```swift
let image = loadImage("robot.png")

let foreground = removeBackground(image)

let mesh = shapePipeline.generate(
    image: foreground
)

let model = paintPipeline.generate(
    mesh: mesh,
    referenceImage: foreground
)

model.export(to: "robot.glb")
```

> 上述代码用于解释模块之间的关系，并不是项目当前提供的 Swift API。

这种设计类似于普通软件开发中的 Pipeline Pattern：每个阶段拥有相对明确的输入、输出与职责。

## 6. macOS 平台适配与优化

原始 Hunyuan3D 项目的许多高性能计算实现主要面向 NVIDIA CUDA 生态。

虽然 PyTorch 提供了 MPS 后端，使部分机器学习模型能够运行在 Apple GPU 上，但直接迁移并不一定能够充分发挥 Apple Silicon 的性能。

因此，本项目进一步使用 MLX、Metal 和 macOS 原生能力进行优化。

### 6.1 原始 CUDA 架构

```mermaid
flowchart TD
    A["Shape / Paint"]
    B["PyTorch"]
    C["CUDA / CUDA Extensions"]
    D["NVIDIA GPU"]

    A --> B --> C --> D
```

### 6.2 macOS 运行架构

本项目目前提供两种主要推理后端。

```mermaid
flowchart TD
    A["Shape / Paint"]

    A --> B["Torch / MPS Hybrid"]
    A --> C["Standalone MLX"]

    B --> D["PyTorch MPS"]
    B --> E["MLX"]
    C --> E

    D --> F["Metal"]
    E --> F

    F --> G["Apple Silicon GPU"]
```

| 后端 | 特点 |
| --- | --- |
| Torch/MPS Hybrid | 保留 PyTorch 流水线，使用 MLX 加速部分核心计算 |
| Standalone MLX | 使用独立的 MLX 推理运行时，推理阶段不依赖 PyTorch |

Standalone MLX 模式仍然需要提前准备转换后的模型权重。首次从原始 PyTorch 权重进行转换时，需要使用 PyTorch 环境。

### 6.3 MLX 是什么？

MLX 是 Apple 推出的、面向 Apple Silicon 的机器学习计算框架。

可以将它理解为 Apple Silicon 平台上的一种机器学习基础设施，提供：

- 多维数组及张量计算；
- 神经网络组件；
- CPU 和 GPU 计算；
- 自动微分；
- 延迟求值；
- 面向统一内存架构的计算支持。

MLX 并不是一个生成模型。

Hunyuan3D 才是具体的生成模型，而 MLX 负责执行模型中的数学计算。

两者的关系类似于：

| 层级 | 对应组件 |
| --- | --- |
| 应用能力 | Hunyuan3D |
| 模型结构 | DiT、VAE、UNet |
| 计算框架 | MLX |
| GPU 计算接口 | Metal |
| 计算硬件 | Apple Silicon GPU |

### 6.4 主要优化方向

| 模块 | 优化方式 |
| --- | --- |
| Shape DiT | MLX 实现 |
| Shape VAE Decoder | MLX 实现 |
| Paint UNet | MLX 实现与加速 |
| Rasterization | 原生 Metal 等实现 |
| Foreground Extraction | Apple Vision |
| Image Processing | 部分 macOS 原生图像处理实现 |
| Memory Management | 针对 Apple Silicon 统一内存进行优化 |

需要注意的是，并非所有操作都适合迁移到 GPU。

例如，Standalone 模式中的网格重建和 UV 展开仍然主要使用 CPU，而神经网络推理则主要通过 MLX 和 Metal 在 GPU 上执行。

因此，项目的目标不是将所有代码都转换成 MLX，而是根据不同任务的计算特点选择合适的实现。

### 6.5 性能表现

根据项目 README 公布的测试结果，在 M5 Pro（48 GB 统一内存）上，对三个输入进行完整的 Shape + Paint 生成测试：

| 后端 | 完整生成耗时 |
| --- | --- |
| 纯 Torch/MPS | 318–319 秒 |
| Standalone MLX | 154–178 秒 |

对应约 1.8–2.1 倍的生成速度提升。

项目还公布了较早的 M4 Max（128 GB）混合后端 Paint 阶段测试：

| 指标 | 纯 MPS | Hybrid MLX | 加速比 |
| --- | --- | --- | --- |
| Paint 总耗时 | 387s | 184s | 2.1x |
| Diffusion 推理 | 330s | 112s | 2.9x |
| UNet 单步耗时 | 22s | 6.4s | 3.4x |

这些数据来自不同硬件和测试配置，不能直接进行横向比较，也不代表所有输入都能够获得相同的性能提升。

不同后端之间的生成结果也可能存在一定的几何及纹理差异。

具体测试条件、质量对比和最新结果，请以[项目 README](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/blob/main/README.md) 及相关性能文档为准。

## 7. 模型生成的能力边界

Hunyuan3D 主要解决的是三维资产生成问题，而不是完整的游戏角色生产问题。

| 能力 | 支持情况 |
| --- | --- |
| 三维几何生成 | 支持 |
| 自动 UV 展开 | 支持 |
| 自动纹理生成 | 支持 |
| PBR 材质生成 | 支持 |
| 网格简化与整理 | 支持 |
| GLB 资产导出 | 支持 |
| 动画友好的网格拓扑 | 不保证 |
| 自动骨骼绑定（Rigging） | 不属于核心能力 |
| 蒙皮权重（Skinning） | 不属于核心能力 |
| 面部表情（BlendShape） | 不属于核心能力 |
| 角色动画生成 | 不属于核心能力 |
| 衣服、头发物理模拟 | 不属于核心能力 |

例如，通过 Hunyuan3D 生成一个人形角色之后，该角色可能具有非常精细的外观，但还不能直接播放走路或跳舞动画。

要将其转换成一个完整的可动画游戏角色，通常还需要经过以下流程：

```mermaid
flowchart TD
    A["参考图片"]
    B["Hunyuan3D<br/>几何与材质生成"]
    C["Retopology<br/>网格重拓扑"]
    D["Rigging<br/>骨骼绑定"]
    E["Skinning<br/>蒙皮权重"]
    F["Animation<br/>动画及表情"]
    G["游戏引擎集成"]

    A --> B --> C --> D --> E --> F --> G
```

其中，Hunyuan3D 主要负责初始的几何和材质生成阶段。

后续工作可以借助 Blender、其他自动绑定工具或游戏引擎完成。

## 8. 项目技术组成

虽然 Hunyuan3D 属于 AI 生成项目，但实际上包含多个传统软件工程和计算机科学领域。

```mermaid
flowchart TD
    A["Hunyuan3D-2.1-macOS"]

    A --> B["机器学习"]
    A --> C["计算机图形学"]
    A --> D["高性能计算"]
    A --> E["软件与资产工程"]

    B --> B1["DiT / VAE / UNet"]
    B --> B2["生成模型推理"]

    C --> C1["Mesh / UV"]
    C --> C2["Rasterization / Baking"]

    D --> D1["MLX / Metal / MPS"]
    D --> D2["GPU 与内存优化"]

    E --> E1["CLI / HTTP API / UI"]
    E --> E2["模型加载与 GLB 导出"]
```

| 技术领域 | 主要职责 |
| --- | --- |
| 机器学习 | 理解图片、生成几何与材质 |
| 计算机图形学 | 网格提取、渲染、UV 展开与纹理烘焙 |
| 高性能计算 | GPU 加速、张量计算、内存管理 |
| 资产工程 | 网格处理、材质组织、模型导出 |
| 软件工程 | 模块设计、接口、测试、工具链 |

这意味着，即使没有机器学习背景，开发者依然可以参与项目的许多模块。

例如，对于具有 Apple 平台开发经验的开发者，可以从以下方向切入：

- Metal 计算与渲染优化；
- Apple Vision 与原生图像处理；
- CPU/GPU 内存管理；
- 三维资产加载与导出；
- 性能分析和质量测试；
- CLI、API 和运行时工程化。

不必先掌握模型训练理论，才能开始理解和贡献这个项目。

## 9. 源码阅读指南

### 9.1 主要目录与文件

| 路径 | 主要职责 |
| --- | --- |
| `hy3dshape/` | 三维几何生成模块 |
| `hy3dpaint/` | 纹理与材质生成模块 |
| `hy3dshape/hy3dshape/pipelines.py` | Shape 流水线入口 |
| `hy3dshape/hy3dshape/mlx_dit.py` | Shape DiT 的 MLX 实现 |
| `hy3dshape/hy3dshape/mlx_vae_decoder.py` | Shape VAE Decoder 的 MLX 实现 |
| `hy3dpaint/textureGenPipeline.py` | Paint 流水线入口 |
| `hy3dpaint/mlx_unet.py` | Paint 核心 UNet 的 MLX 实现 |
| `hy3dpaint/mlx_utils.py` | MLX UNet 调度与权重加载 |
| `hy3dpaint/custom_rasterizer/` | 自定义光栅化相关实现 |
| `hy3dpaint/DifferentiableRenderer/` | 渲染及网格处理相关实现 |
| `tools/` | 环境准备、测试及辅助工具 |
| `docs/` | 技术设计、迁移记录及性能文档 |

上述文件主要用于建立对项目结构的初步理解，并非完整的源码目录清单。

### 9.2 推荐阅读顺序

对于没有机器学习背景的开发者，建议采用自顶向下的阅读方式，而不是直接从神经网络的数学实现开始。

```mermaid
flowchart TD
    A["README<br/>理解项目能力"]
    B["Shape Pipeline<br/>理解几何生成过程"]
    C["Paint Pipeline<br/>理解材质生成过程"]
    D["Mesh 与 Renderer<br/>理解图形学处理"]
    E["MLX Runtime<br/>理解平台适配"]
    F["DiT / VAE / UNet<br/>深入模型实现"]

    A --> B --> C --> D --> E --> F
```

首先理解各模块之间的数据流，再进一步研究模块内部的实现。

### 9.3 推荐技术文档

- [项目 README](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/blob/main/README.md)
- [[Standalone MLX Runtime](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/blob/main/docs/mlx-torch-free-runtime.md)](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/blob/main/docs/mlx-torch-free-runtime.md)
- [[MLX Productization Plan](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/blob/main/docs/mlx-productization-plan.md)](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/blob/main/docs/mlx-productization-plan.md)
- [[macOS Native Image Operations](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/blob/main/docs/macos-native-image-operations.md)](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS/blob/main/docs/macos-native-image-operations.md)

## 10. 常见问题

### Q1：这是一个大语言模型吗？

不是。

大语言模型主要用于理解和生成语言，而 Hunyuan3D 是面向三维资产生成的生成式 AI 系统。

虽然它们可能使用部分相似的神经网络结构，例如 Transformer，但具体的任务、训练数据和输出结果不同。

### Q2：生成三维模型时需要联网吗？

在完成依赖安装、模型权重下载及运行环境准备之后，核心生成过程可以在本地完成，不依赖远程 AI 推理服务。

### Q3：只有一张图片，为什么可以生成背面？

因为模型在训练阶段学习了大量三维物体的结构和外观规律。

它能够根据图片中的可见信息推测不可见部分。

但生成的背面不一定与真实物体完全一致。

### Q4：为什么 Shape 和 Paint 不使用同一个模型？

几何结构生成与纹理材质生成是两类不同的问题。

将其拆分能够降低系统设计的复杂度，同时支持独立运行、独立优化和组合不同工具链。

### Q5：Paint 可以对已有模型重新上色吗？

可以。

Paint 可以接收符合流水线要求的已有 Mesh 和参考图片，从而生成新的纹理及材质。

但流水线中的网格整理和 UV 展开可能改变原始网格的部分数据，因此不能简单地认为所有几何及拓扑信息都会保持不变。

### Q6：MLX 是不是用来替代 Metal 的？

不是。

MLX 是更高层次的机器学习计算框架，在 Apple GPU 上仍然利用 Metal 等底层能力执行计算。

项目中的传统图形学模块也可以直接使用 Metal，而不必通过 MLX。

### Q7：迁移到 MLX 是否需要重新训练模型？

通常不需要。

如果保持原有模型结构及权重的数学含义，可以通过实现对应算子、转换权重和验证数值一致性来完成迁移。

但不同计算框架、精度及算子实现之间可能存在数值差异，因此仍需要进行质量验证。

### Q8：Standalone MLX 是否完全不需要 PyTorch？

推理运行阶段不需要。

但首次将原始模型权重转换为对应的 MLX 权重格式时，当前工具链仍然需要 PyTorch。

### Q9：可以直接生成 USDZ 模型吗？

项目当前主要使用 GLB 等三维资产格式进行输出。

对于 RealityKit 等 Apple 平台应用，可以通过额外的资产转换工具链生成 USDZ，或使用支持 GLB 的第三方加载方案。

转换过程中需要注意材质、纹理及几何数据的兼容性。

## 11. 术语表

| 术语 | 中文名称 | 简单解释 |
| --- | --- | --- |
| Mesh | 网格 | 由顶点和三角面构成的三维物体 |
| Vertex | 顶点 | 三维空间中的一个点 |
| Face | 面 | 由多个顶点组成的表面 |
| Normal | 法线 | 表示表面朝向的向量 |
| Texture | 纹理 | 用于描述模型表面外观的图片 |
| UV | 纹理坐标 | 三维表面与二维纹理的对应关系 |
| UV Unwrapping | UV 展开 | 将三维表面映射到二维平面 |
| Latent | 潜在表示 | 神经网络学习得到的紧凑数据表示 |
| DiT | 扩散 Transformer | 用于生成过程的 Transformer 网络 |
| Flow Matching | 流匹配 | 学习如何将随机数据转换成目标数据的生成技术 |
| VAE | 变分自编码器 | 用于学习数据潜在表示及进行解码的模型 |
| UNet | U 形神经网络 | 常用于图像处理和生成任务的网络结构 |
| Marching Cubes | 移动立方体算法 | 将隐式三维表面转换成三角网格的算法 |
| Rasterization | 光栅化 | 将三维几何转换成二维像素数据的过程 |
| Baking | 烘焙 | 将生成或计算的信息写入纹理等资产 |
| Inpainting | 内容补全 | 补充缺失或未覆盖区域的信息 |
| PBR | 基于物理的渲染 | 根据材质与光照特性进行渲染 |
| Albedo | 基础颜色 | 不包含固定场景光照效果的表面颜色描述 |
| Metallic | 金属度 | 描述表面的金属特性 |
| Roughness | 粗糙度 | 描述表面反射的集中或分散程度 |
| GLB | 二进制 glTF | 用于存储和传输三维资产的文件格式 |
| MLX | Apple 机器学习框架 | 面向 Apple Silicon 的机器学习计算框架 |
| MPS | Metal Performance Shaders | Apple 提供的高性能计算及图像处理基础设施 |
| Metal | Apple GPU API | Apple 平台的图形渲染与 GPU 计算接口 |
| Inference | 推理 | 使用已经训练完成的模型执行计算 |
| Model Weights | 模型权重 | 模型训练过程中学习得到的参数 |

## 12. 参考资料

- [[Hunyuan3D-2.1-macOS](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS)](https://github.com/AmatsuZero/Hunyuan3D-2.1-macOS)
- [[Tencent Hunyuan3D-2.1](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1)](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1)
- [[Hunyuan3D 2.1: From Images to High-Fidelity 3D Assets with Production-Ready PBR Material](https://arxiv.org/abs/2506.15442)](https://arxiv.org/abs/2506.15442)
- [[Hunyuan3D 2.0: Scaling Diffusion Models for High Resolution Textured 3D Assets Generation](https://arxiv.org/abs/2501.12202)](https://arxiv.org/abs/2501.12202)
- [[Apple MLX](https://github.com/ml-explore/mlx)](https://github.com/ml-explore/mlx)
- [[Apple Metal](https://developer.apple.com/metal/)](https://developer.apple.com/metal/)
- [[Apple Vision](https://developer.apple.com/documentation/vision)](https://developer.apple.com/documentation/vision)
- [[Khronos glTF](https://www.khronos.org/gltf/)](https://www.khronos.org/gltf/)

---

## 总结

从最简单的角度理解：

- **Shape 决定物体长什么样。**
- **Paint 决定物体看起来是什么质感。**
- **计算机图形学负责将 AI 生成的数据转换成可使用的三维资产。**
- **MLX 和 Metal 负责让这些计算更加高效地运行在 Apple Silicon 上。**

Hunyuan3D-2.1-macOS 不仅是一个 AI 模型的移植项目，也是机器学习、计算机图形学、GPU 高性能计算和传统软件工程相结合的实践项目。

其目标是让高质量的三维资产生成能力能够在 Apple Silicon 设备上高效、本地化地运行。

无论开发者来自机器学习、图形学、游戏引擎还是 Apple 平台开发领域，都可以从自己熟悉的技术方向出发，逐步理解并参与这个项目。