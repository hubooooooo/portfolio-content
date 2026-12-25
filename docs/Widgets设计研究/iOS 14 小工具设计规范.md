# iOS 14 小工具设计规范
今年的 WWDC 上苹果终于为 iOS 桌面带来了小工具，会后不久官网的小工具设计规范也迅速上线，一起看下吧！

在 iOS 14 中用户可以在桌面创建小工具。比起应用图标，小工具最大的优势是允许用户在不进入程序的情况下，就可以直观的获得最重要的信息。

![图片](../../media/boxcnwAFiaIRxTbdEZVE4bOZWHf.jpg)

小工具另外一个功能则是 **智能堆叠（Smart Stacks），**将多个小工具合并在一起，通过滑动可以进行切换。

![图片](../../media/boxcnZF1L2iXcoR77gETnIZthRc.jpg)

智能堆叠的强大之处在于，能够根据具体的场景给出相应的信息。比如当一个人早上起床的时候，智能堆叠显示的是当天的天气：

![图片](../../media/boxcnQkeiouvDujQeFBQo2qH9EB.jpg)

在上班路上的时候，显示的是喜爱的歌曲：

![图片](../../media/boxcnKrZB0jEuEFd7XAIGxDUuFe.jpg)

到了下午，如果当前用户会经常查看交通状况，堆叠显示的就是路况信息：

![图片](../../media/boxcnHhYKOW0jbaKksUKSpof2U8.jpg)

到了晚上则会显示新闻等内容。

![图片](../../media/boxcnw2RdqTISltCSPYCg8Hmggf.jpg)

此外不同的用户会看到针对他们使用习惯的信息。

### 小工具设计规范

在为 App 设计小工具时，需要关注两个流程，分别是 **形成概念（Ideation）**与 **创建（Creation）。**

![图片](../../media/boxcnMFBRd45rMUHEphXHYR1lCh.jpg)

### 1、Ideation（形成概念）

Ideation 过程中需要关注三点：设计原则、可编辑小工具、以及是否提供多个小工具。

![图片](../../media/boxcnsZcqN6n05xDTJPLPTtWeXf.jpg)

### 1.1、设计原则

小工具的初衷是为了显示内容，因为有了合适的内容人们才会使用你的 App。小工具最适合用来展示三类内容：**个人类、信息类、情景相关类**。人们想看到与自己相关写信息，或者是提供整体概况的信息内容。人们在一天中会做不同的事情，在合适的时机为用户提供正确的内容会提升应用粘性。

![图片](../../media/boxcnaLkF6Ai3zbunhbBtQgIQib.jpg)

接下来看下官方示范。

**日历**

日历应用展示了星期和日期，此外会议和时间构成了最重要的信息。开始时间或是地点为用户提供一瞥即阅的体验。

![图片](../../media/boxcnNzauqfPqbVJoCrZwOig7nh.jpg)

如果日历内存在多个事件，将信息堆叠起来。提供重要信息的预览。

![图片](../../media/boxcnI72aUYl71nLvIDErSdJDaf.jpg)

另外一种个人化的信息是所处地区的节日日历。

![图片](../../media/boxcns3QiB7yZ62KruJC0SSP4Ob.jpg)

当某一位联系人的生日快到了时候，在日历小工具中置顶显示对应的生日信息。

![图片](../../media/boxcnH40Qmx2mFR57GpjCQS7Lpd.jpg)

**照片**

照片是一个非常体现个人信息的应用，通过机械学习在照片小工具中展示了用户照片中库拍的最好的照片，而不是最近拍摄的照片。

![图片](../../media/boxcnNHRy8rsTFlS2MhqQQ4QzrT.jpg)

除了个人照片外，还会根据情景向用户展示专题相册。

![图片](../../media/boxcngg1GPYQB964zf44bxIiy4f.jpg)

**天气**

天气小工具是一个非常能够体现个人化与情景化体验的例子。里边会显示当前的地址、气温和天气状况。

![图片](../../media/boxcnY7no07ZKnj4b3ggP2HhWhf.jpg)

此外天气小工具还会展示特殊天气，比如大风、暴风雨等。此时小工具会将会显示更细的时间颗粒度，提供更精确的时间预告。

![图片](../../media/boxcna3ldH4FK8FSEHCxsN3z38f.jpg)

**地图**

地图小工具会根据不同的地理位置和运动信息提供不同的内容。

![图片](../../media/boxcnAfeGnoZJCRCalXaWL7EHHe.jpg)

当用户离开家时，开车去某一个地方时，驻车后小工具会显示车所停位置。

![图片](../../media/boxcnD1nKWgHeBYQ415MZkDm5Fc.jpg)

如果用户有规划的事件，小工具则会显示规划路线以及预计到达时间

![图片](../../media/boxcnescPvjPoOD6E04jFVCMGtT.jpg)

当用户不在家时，小工具会显示 ETA 信息

![图片](../../media/boxcn6idiSGbICOfjYCH4GoDpah.jpg)

### 1.2、用户可以编辑小工具

可以编辑的小工具意味着在规划小工具功能能时，需要考虑好小工具上需要显示哪些信息。如同编辑其他应用一样，长按小工具会进入抖动模式。点击小工具可将其翻转，显示更多设置信息。

![图片](../../media/boxcngWKRmSkqOCjGqpi3TWPSQb.jpg)
![图片](../../media/boxcnoyoSz6IAj0jF4Web7QkCLc.jpg)

例如天气小工具允许用户设定地址，默认地址为当前定位。点击后可手动选择地址。

![图片](../../media/boxcnjBXu3Y2IiziNNonpqBHE2c.jpg)

iOS 14 允许用户添加多个同一个小工具，例如同时创建两个天气小工具，然后设置成不同地址。这样做的好处是避免将单个小工具设计的过于复杂。同时也可以为用户提供足够的定制自由度，让用户觉得他们想在屏幕上显示什么内容。

![图片](../../media/boxcngahFWl1O5i4wBmONl9B4hb.jpg)

### 1.3、一个应用可提供多小工具

在 Ideation 过程中需要决定是否为应用加入多个小工具，自带的股票应用包含两个小工具提供不同的信息。一个是用列表展示多个公司，另外一个则全部展示单一股票。新闻应用同样提供多个小工具。

![图片](../../media/boxcnflhLGqC7so8CrAqg3l2T7J.jpg)

### 2、创建小工具

创建小工具时，需要关注三点内容，分别是：尺寸与交互、内容与风格、以及模式

![图片](../../media/boxcnJGe2lBYffVRubeKt1I0BR0.jpg)

**2.1、尺寸与交互方式**

小工具提供小、中、大三种尺寸。

![图片](../../media/boxcn4FxTGUUgOmKfx1OzSDP4eg.jpg)

小尺寸用来展示应用中最最重要的信息。小尺寸支持单点交互，点击后可打开应用进入某一内容。

举个栗子：

小尺寸的日历小工具会显示即将到来的事件。点击后应用会自动滑动到当天的时间列表。

![图片](../../media/boxcnWocoGhqR3Rr2DRNlgRBsNb.jpg)
![图片](../../media/boxcnDvpBtkvPpNP6lLp6cXaIlg.jpg)

接下来看下小尺寸的新闻应用。默认显示用户可能感兴趣的文章大图。点击后直接进入文章。

![图片](../../media/boxcnipFX3xdmHjvo7QIfkTpZpe.jpg)
![图片](../../media/boxcn315fnUqBt6LLYseb8WLFId.jpg)

中尺寸与大尺寸小工具能够放入更多内容。点击某一内容时，直接打开应用进入点击内容。

![图片](../../media/boxcns3FNyXZgznR7JU2LR6Qlob.jpg)
![图片](../../media/boxcnoR7ruMaaiQX4JqavNzCFqe.jpg)

小工具提供三种样式：

1、Fill（填充），适合连接到某一个具体的内容；所有小尺寸小工具使用 Fill 样式。

![图片](../../media/boxcn5K2IVRYp7AergWRLLvdGlf.jpg)

2、Cell（格子），使用用户展示多个内容，并且点击后需要显示点击区域。

![图片](../../media/boxcngGGVJuN8iIgEDhgTHA30Mf.jpg)

3、Content（内容），适合展示不需要单独点击背景的多个内容。

![图片](../../media/boxcnrEaGvBPlHL9QTDPl1nz1Sg.jpg)

**2.2、内容与风格**

在设计小工具时，需要考虑其内容与风格。

最好的参考对象就是应用本身。

举栗：

对于天气应用来说，使用了与应用相同的背景和图标。

![图片](../../media/boxcn10MoyVa4AYHiBlGuo4Hjtc.jpg)

新闻应用小工具的灵感来自文章大图。

![图片](../../media/boxcnwFYfEw2CCpw5tLPg5j8Pje.jpg)

日历小工具的灵感则来自其应用简洁的布局与红色的主色，以及接下来要发生的事件列表

![图片](../../media/boxcnx5FiKWuHAni6vKVo2dTEBg.jpg)

另外一个获取小工具设计灵感的地方是应用图标。

例如记事本，提取应用图标的记事本意向，就得到了小工具的设计思路。

![图片](../../media/boxcnU9x9WHVd75UiqvGPmsregd.jpg)

Podcast 小工具使用了图标中的紫色渐变。

![图片](../../media/boxcnLiPhQw6A0mgcZ8mlfzOqNe.jpg)

提示则提取了图标中的黄色渐变

![图片](../../media/boxcn1Uq0oyhUh0wr0oxzoIp9wL.jpg)

在设计小工具布局时，主要有两种方式。

一种是三种尺寸都通用的布局方式，例如天气。不同尺寸的小工具共享相似的布局。

![图片](../../media/boxcnKkWBmQHukRDlPjhralAiGh.jpg)
![图片](../../media/boxcnjlINYBKczPAGOdTIxn1LxI.jpg)

另外一种是尺寸不同，使用完全不同的布局方式。

例如新闻，小尺寸展示了文章大图。

![图片](../../media/boxcnvbJVczHLope2PdtR0jBJ3w.jpg)

中尺寸展示故事本身。

![图片](../../media/boxcnM9E5QwMtgjpsDdvjcqRupc.jpg)

需要注意的是，在设计小工具时，不要简单的等比放大内容。思考要展示的信息，以及在不同尺寸下该如何展示这些信息。

![图片](../../media/boxcnw4YqCLxq1fM7A7FcT9Uq8b.jpg)

大尺寸的屏幕时间小工具拥有更多的空间，所以可以用来展示分类和应用详情。

![图片](../../media/boxcnOSlcmZ3beeTNCjnqHRPVbc.jpg)

如果在大尺寸下没有更多内容可以显示时，只使用小尺寸的就好。

如果设计师打算设计像下方这种布局，需要将数量控制在 4 个以下。

![图片](../../media/boxcnk18B2SJK62dy4RnPNfA9Gf.jpg)

**2.3、模式**

在设计系统内置应用时，苹果总结出了几种常见的设计模式。以下是几种模式分别在小、中、大尺寸小的展示方式。设计自己的小工具时可以参考。

![图片](../../media/boxcnq4njTCjAymviLWbSlIUzVc.jpg)
![图片](../../media/boxcn9tMwZjxoqIZn9S0PCu2Mxh.jpg)
![图片](../../media/boxcn45mYqXBwhXtlKsZUBpJNch.jpg)

设计自己的小工具布局时，需要遵守 16pt 内边距设计规范。

![图片](../../media/boxcnBOaSHr8ElQ6EYRwmZ8pLjd.jpg)

当内部使用了原型等视觉显小的元素时，使用 11pt 内边距进行设计。

![图片](../../media/boxcnjgMNtYWgymHKa4J0w0v4yb.jpg)

小工具边缘圆角处的元素在使用圆角时，需要保持与小工具圆角相对应的同心圆圆角。由于不同设备的分辨率不同，SwiftUI 提供了统一的接口来保持同心圆圆角在所有设备上都能够正确显示。

字体需要使用 SF Pro 字体，以及其他 SF 系列字体。如果必须要使用自定义字体，需要考虑与其他小工具在一起使用是否和谐。

![图片](../../media/boxcnh0YEGFfSk6Swc5ww4gmEKd.jpg)

此外还需要考虑浅色与深色模式下的小工具。

例如日历小工具在深色模式下会整体变深。

![图片](../../media/boxcnlLqeQCEKh8UMuV8pvcteGb.jpg)

而 Podcast 小工具背景已经使用了紫色渐变，在深色模式下就不需要改变了。

![图片](../../media/boxcnb48GMWTSetLDUyT5knZ5Dg.jpg)

日历小工具使用了强烈的主色和白色底色，在深色模式下只需要为下半部分内容提供深色模式即可。

![图片](../../media/boxcnqBc8BEGdHpFIsSqOlNrXZc.jpg)

所有小工具的所有尺寸都需要提供缺省状态下的占位图，展示整体的信息布局。

![图片](../../media/boxcnyTE6iuxBVdp6LZ4cbCZl8e.jpg)
![图片](../../media/boxcn1AIzbBECzIahoMxS3RLmD8.jpg)

### 额外建议

当设计小工具时，只有当你的应用具有聚合属性或是内容提供商时才可以显示 Logo。

![图片](../../media/boxcnKfdDgPeyKPyqo9I0oO7Y9d.jpg)

此外，为确保所有小工具的整体一致，所有 Logo 只能放在小工具右上角。

![图片](../../media/boxcnSYZTCysvfs4sCBrBZIQvne.jpg)

另外一个需要注意的是不要在小工具中展示应用图标。

![图片](../../media/boxcneQe1Rc1MPBRqvuvYW1COUc.jpg)

也不要在小工具中显示应用名称，小工具下方已经显示了对应的名称。

![图片](../../media/boxcn0cvgpkp2PGAbB1LvxgcVSd.jpg)

不要使用文本的形式提示与用户该如何操作，如果真的有必要，提供图形化的提示。

![图片](../../media/boxcnog7do5GEFXlOl8jmROoemf.jpg)

当在展示时间相关的信息时，不要使用 “上次更新于” 这类文案，直接展示时间本身即可。

![图片](../../media/boxcn4vCC7PVMB7vcmZok5js5We.jpg)
[https://zhuanlan.zhihu.com/p/154558020](https://zhuanlan.zhihu.com/p/154558020)
