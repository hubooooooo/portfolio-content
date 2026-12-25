# Web 端 APNG 播放实现原理
### 写在前面
 在云音乐的直播开发中会常遇到动画播放的需求，每个需求的应用场景不同，体积较小的动画大都采用 APNG 格式。
 如果动画仅单独展示可以使用 <img> 直接展示 APNG 动画，但是会存在兼容性 Bug，例如：部分浏览器不支持 APNG 播放，Android 部分机型重复播放失效。
 如果需要将 APNG 动画 和 其他 DOM 元素 结合 CSS3 Animation 展示动画，APNG 就需要预加载和受控，预加载能够防止 APNG 解析花费时间，从而出现二者不同步的问题，受控能够有利于用户在 APNG 解析成功或播放结束等时间节点进行一些操作。
 这些问题 [apng-canvas](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2Fdavidmz%2Fapng-canvas) 都可以帮我们解决。apng-canvas 采用 canvas 绘制 APNG 动画，可以兼容更多的浏览器，抹平不同浏览器的差异，且便于控制 APNG 播放。下面将具体介绍 APNG 、apng-canvas 库实现原理以及在 apng-canvas 基础上增加的 WebGL 渲染实现方式。

### APNG 简介
 APNG（Animated Portable Network Graphics，Animated PNG）是基于 PNG 格式扩展的一种位图动画格式，增加了对动画图像的支持，同时加入了 24 位真彩色图像和 8 位 Alpha 透明度的支持，动画拥有更好的质量。APNG 对传统 PNG 保留向下兼容，当解码器不支持 APNG 播放时会展示默认图像。
 除 APNG 外，常见的动画格式还有 GIF 和 WebP。从浏览器兼容性、尺寸大小和图片质量三方面比较，结果如下所示（其中尺寸大小以一张图为例，其他纯色或多彩图片尺寸大小比较可查看 [GIF vs APNG vs WebP](https://link.juejin.cn/?target=http%3A%2F%2Flittlesvr.ca%2Fapng%2Fgif_apng_webp3.html) ，大部分情况下 APNG 体积更小）。综合比较 APNG 更优，这也是我们选用 APNG 的原因。

![图片](../../media/boxcn8YocWDgq9VqQNYGs82JIQd.png)

### APNG 结构
 APNG 是基于 PNG 格式扩展的，我们首先了解下 PNG 的组成结构。

#### PNG 结构组成
 PNG 主要包括 PNG Signature、IHDR、IDAT、IEND 和 一些辅助块。其中，PNG Signature 是文件标示，用于校验文件格式是否为 PNG ；IHDR 是文件头数据块，包含图像基本信息，例如图像的宽高等信息；IDAT 是图像数据块，存储具体的图像数据，一个 PNG 文件可能有一个或多个 IDAT 块；IEND 是结束数据块，标示图像结束；辅助块位于 IHDR 之后 IEND 之前，PNG 规范未对其施加排序限制。
 PNG Signature 块的大小为 8 字节，内容如下：

 其他每个块的组成结构基本如下所示：

![图片](../../media/boxcnmiE74UjlU5uUBvM1EmTCRg.png)
 4 个字节标识数据的长度，4 个字节标识块类型，length 个字节为数据（如果数据的长度 length 为 0，则无该部分），最后4个字节是CRC校验。

#### APNG 结构组成
 APNG 在 PNG 的基础上增加了 acTL、fcTL 和 fdAT 3 种块，其组成结构如下图所示：

![图片](../../media/boxcn8iRF5nBEszNXq8UgH9TlZb.webp)

- acTL：动画控制块，包含了图片的帧数和循环次数（ 0 表示无限循环）
- fcTL：帧控制块，属于 PNG 规范中的辅助块，包含了当前帧的序列号、图像的宽高及水平垂直偏移量，帧播放时长和绘制方式（dispose_op 和 blend_op）等，每一帧只有一个 fcTL 块
- fdAT：帧数据块，包含了帧的序列号和图像数据，仅比 IDAT 多了帧的序列号，每一帧可以有一个或多个 fcTL 块。fdAT 的序列号与 fcTL 共享，用于检测 APNG 的序列错误，可选择性的纠正
 IDAT 块是 APNG 向下兼容展示时的默认图片。如果 IDAT 之前有 fcTL， 那么 IDAT 的数据则当做第一帧图片（如上图结构），如果 IDAT 之前没有 fcTL，则第一帧图片是第一个 fdAT，如下图所示：

![图片](../../media/boxcnuQGV2cJioPqBWDTUuT3X1d.png)
 APNG 动画播放主要是通过 fcTL 来控制渲染每一帧的图像，即通过 dispose_op 和 blend_op 控制绘制方式。

-  dispose_op 指定了下一帧绘制之前对缓冲区的操作

  -  0：不清空画布，直接把新的图像数据渲染到画布指定的区域

  -  1：在渲染下一帧前将当前帧的区域内的画布清空为默认背景色

  -  2：在渲染下一帧前将画布的当前帧区域内恢复为上一帧绘制后的结果

-  blend_op 指定了绘制当前帧之前对缓冲区的操作

  -  0：表示清除当前区域再绘制

  -  1：表示不清除直接绘制当前区域，图像叠加

### apng-canvas 实现原理
 了解 APNG 的组成结构之后，我们就可以分析 apng-canvas 的实现原理啦，主要分为两部分：解码和绘制。

#### APNG 解码
 APNG 解码的流程如下图所示：

![图片](../../media/boxcn7zbXZKtENpnOCtfSjCPWVb.png)
 首先将 APNG 以arraybuffer 的格式下载资源，通过视图操作二进制数据；然后依次校验文件格式是否为 PNG 及 APNG；接着依次拆分 APNG 每一块处理并存储；最后将拆分获得的 PNG 标示块、头块、其他辅助块、一帧的帧图像数据块和结束块重新组成 PNG 图片并通过加载图像资源。在这个过程中需要浏览器支持 Typed Arrays 和 Blob URLs。
 APNG 的文件资源是通过 XMLHttpRequest 下载，实现简单，这里不做赘述。

##### 校验 PNG 格式
 校验 PNG 格式就是校验 PNG Signature 块，将文件资源从第 1 个字节开始依次比对前 8 个字节的内容，关键实现如下：

##### 校验 APNG 格式
 校验 APNG 格式就是判断文件是否存在类型为 acTL 的块。因此需要依序读取文件中的每一块，获取块类型等数据。块的读取是根据上文所述的 PNG 块的基本组成结构进行处理，流程实现如下图所示：

![图片](../../media/boxcnlXJMGlSpkWgKFXuYNf7Vhf.png)
 off 初始值为 8，即 PNG Signature 的字节大小，然后依序读取每一块。首先读取 4 个字节获取数据块长度 length，继续读取 4 个字节获取数据块类型，然后执行回调函数处理本块的数据，根据回调函数返回值 res、块类型和 off 值判断是否需要继续读取下一块（res 值表示是否要继续读取下一块数据，默认为 undefined 继续读取）。如果继续则 off 值累加 4 + 4 + length + 4，偏移到下一块的开始循环执行，否则直接结束。关键代码如下：

 调用 parseChunks 从头开始查找，一旦存在 type === 'acTL' 的块就返回 false 停止读取，关键实现如下：

##### 按照类型处理每一块
 APNG 结构中的核心类型块的详细结构如下图所示：

![图片](../../media/boxcnYW4qlsmvL8QYCXwdeQgDJe.png)

![图片](../../media/boxcn9s7zQZOWYbBOwURYFNPayb.png)
 调用 parseChunks 依次读取每一块，根据每种类型块中包含的数据及其对应的偏移和字节大小分别进行处理存储。其中在处理 fcTL 和 fdAT 块时跳过了帧序列号 (sequence_number)的读取，似乎没有考虑序列号出错的问题。关键实现如下：

##### 组装 PNG
 拆分完数据块之后就可以组装 PNG 了，遍历 anim.frames 将 PNG 的通用数据块 PNG_SIGNATURE_BYTES、 headerDataBytes、preDataParts、一帧的帧数据 dataParts 和postDataParts 按序组成一份 PNG 图像资源（bb），通过 createObjectURL 创建图片的 URL 存储到frame中，用于后续绘制。

 到这里我们已经完成了解码工作，调用 APNG.parseUrl 就可以实现动画资源预加载功能：页面初始化之后首次调用加载资源，渲染时再次调用直接返回解析结果进行绘制操作。

#### APNG 绘制
 APNG 解码完成后就可以根据动画控制块和帧控制块绘制播放啦。具体是使用 requestAnimationFrame在 canvas 画布上依次绘制每一帧图片实现播放。apng-canvas 采用 Canvas 2D 渲染。

 Canvas 2D 绘制主要是使用 Canvas 2D 的 API drawImage、clearRect、getImageData、putImageData 实现。

### WebGL 绘制
 渲染方式除 Canvas 2D 外还可以使用 WebGL。WebGL 渲染性能优于 Canvas 2D，但是 WebGL 没有可以直接绘制图像的 API，绘制实现代码较为复杂，本文就不展示绘制图像的具体代码，类似 drawImage API 的 WebGL 实现可参考 [WebGL-drawimage](https://link.juejin.cn/?target=https%3A%2F%2FWebGLfundamentals.org%2FWebGL%2Flessons%2Fzh_cn%2FWebGL-2d-drawimage.html)，[二维矩阵](https://link.juejin.cn/?target=https%3A%2F%2Fwebglfundamentals.org%2Fwebgl%2Flessons%2Fzh_cn%2Fwebgl-2d-matrices.html)等。下面将介绍作者选用的绘制实现方案的关键点。
 由于 WebGL 没有 getImageData、putImageData 等 API 可以获取或复制当前画布的图像数据，所以在 WebGL 初始化时就初始化多个纹理，使用变量 glRenderInfo 记录历史渲染的纹理数据。

 渲染每一帧时根据 glRenderInfo.frames 使用多个纹理依次渲染，同时更新 glRenderInfo 数据。

### 小结
 本文介绍了 APNG 的结构组成、图片解码、使用 Canvas 2D / WebGL 渲染实现。希望阅读本文后，能够对您有所帮助，欢迎探讨。

### 参考

- [Animated PNG graphics](https://link.juejin.cn/?target=https%3A%2F%2Fdeveloper.mozilla.org%2Fzh-CN%2Fdocs%2FMozilla%2FTech%2FAPNG)
- [apng-canvas](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2Fdavidmz%2Fapng-canvas)
- [APNG 那些事](https://link.juejin.cn/?target=https%3A%2F%2Faotu.io%2Fnotes%2F2016%2F11%2F07%2Fapng%2Findex.html)
- [二进制数组](https://link.juejin.cn/?target=https%3A%2F%2Fjavascript.ruanyifeng.com%2Fstdlib%2Farraybuffer.html)

作者：网易云音乐技术团队
链接：https://juejin.cn/post/6857678436304388104
来源：稀土掘金
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。
