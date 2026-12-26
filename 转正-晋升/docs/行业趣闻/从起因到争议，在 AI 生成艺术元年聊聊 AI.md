# 从起因到争议，在 AI 生成艺术元年聊聊 AI

<bookmark name="从起因到争议，在 AI 生成艺术元年聊聊 AI" href="https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/"></bookmark>

今年 AI 生成艺术或者说是 AI 绘画有了爆发性增长，在谷歌指数中可以看到其惊人的上升曲线，它在以前所未有的惊人的速度从学术界扩散到大众视野 ，可以说 2022 年是 AI 生成艺术的元年。

![这是一张展示2006年9月12日至2022年10月12日期间，"ai painting"（蓝色折线）与"AI Generated Art"（红色折线）两个关键词的谷歌搜索热度趋势图。在2022年之前两个关键词的搜索热度始终处于低位，长期维持在接近平均值的极低水平，从2022年开始两条曲线同步快速陡峭攀升，其中2022年8月时，"ai painting"热度值为52，"AI Generated Art"热度值为61，后续热度仍在持续冲高，直观印证了AI生成艺术在2022年迎来搜索热度爆发式增长的态势。](../../media/boxcnQeVvrX3AiYPRNZxunO29Tc.png)

AI 绘画的 Google 指数

这背后带来了很多的变化与争议，这里我们就作为「设计类软件开发者」、「 UI 设计师」、「平面设计师」、「非专业绘画爱好者」的身份在这个 AI 生成艺术的元年一起来聊一聊 AI 生成艺术和其相关的争议话题，希望结合多方面的视角，更全面的认识 AI 生成艺术，并预测一下它可能带来的变化。

## [背后的技术原因](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#%E8%83%8C%E5%90%8E%E7%9A%84%E6%8A%80%E6%9C%AF%E5%8E%9F%E5%9B%A0)

AI 生成艺术爆发背后主要的技术原因是 Diffusion Model (扩散模型) 在这 2 年的发展，突破了 AI 生成艺术多年以来的技术瓶颈，结合已经发展得很成熟了的文本语言模型 [GTP-3](https://en.wikipedia.org/wiki/GPT-3) ,带来了可用性极高的文本生成图片工具

### [GAN（生成对抗网络） 的瓶颈](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#gan%EF%BC%88%E7%94%9F%E6%88%90%E5%AF%B9%E6%8A%97%E7%BD%91%E7%BB%9C%EF%BC%89-%E7%9A%84%E7%93%B6%E9%A2%88)

上一代 AI 生成艺术的基于 GAN (生成对抗网络， [GAN 的发展简史](https://blog.floydhub.com/gans-story-so-far/))，简单来说就是使用 2 个神经网络：一个作为生成器一个作为判别器，生成器生成不同的图像让判别器去判断结果是否合格，二者互相对抗以此训练模型。

GAN（生成对抗网络）经过不断发展其有了不错的效果，但有些始终难以克服的问题：生成结果多样性缺乏、模式坍缩（生成器在找到最佳模式后就难以进步了）、训练难度高。 这些困难导致 AI 生成艺术一直难以做出实用的产品。

![这张图直观呈现了早期不同GAN模型的人像生成转绘效果：最左侧的“Input”列是真实人像的原始输入照片，剩余六列依次对应CycleGAN、UNIT、MUNIT、DRIT、U-GAT-IT、AttentionGAN六款不同早期GAN模型的生成结果。所有模型的输出都将真实人像转换为二次元动漫风格的图像，整体生成效果存在明显的风格局限，也直观体现出早期GAN模型生成结果多样性不足、存在模式坍缩的固有瓶颈，对应文档中提及的早期GAN技术难以产出实用AI生成艺术产品的相关内容。](../../media/boxcnFMH7bDjLlAFNoc2Ns6snSf.png)

早期 GAN 生成的图片（https://arxiv.org/pdf/1911.11897.pdf）

### [Diffusion Model（扩散模型） 的突破](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#diffusion-model%EF%BC%88%E6%89%A9%E6%95%A3%E6%A8%A1%E5%9E%8B%EF%BC%89-%E7%9A%84%E7%AA%81%E7%A0%B4)

在 GAN 多年的瓶颈期后，科学家想出了非常神奇的 Diffusion Model (扩散模型) 的办法去训练模型：

把原图用马尔科夫链将噪点不断地添加到其中，最终成为一个随机噪声图像，然后让训练神经网络把此过程逆转过来，从随机噪声图像逐渐还原成原图，这样神经网络就有了可以说是从无到有生成图片的能力。而文本生成图片就是把描述文本处理后当做噪声不断添加到原图中，这样就可以让神经网络从文本生成图片。

![这张图直观演示了扩散模型的加噪过程，画面由一条带向右箭头的灰色长箭头串联起四幅从左到右依次排列的图像，对应逐步向原图添加噪声的过程：最左侧是清晰可辨、趴在桌面的可爱猫咪实拍图，往右的第二幅图已经混入大量彩色噪点，猫咪轮廓仍可隐约分辨，第三幅图的噪点进一步加密，猫咪身形变得极为模糊，最右侧的图像完全布满密集的彩色杂点，已没有任何原图像的有效内容，成为完全随机的噪声点阵。底部的向左箭头也反向示意扩散模型可从纯噪声逐步还原出清晰原图的核心逻辑。](../../media/boxcnJpXWo9lHwBvEBrlwh3tuSz.png)

图片添加噪声

Diffusion Model (扩散模型) 让训练模型变得更加简单，只需大量的图片就行了，其生成图像的质量也能达到很高的水平，并且生成结果能有很大的多样性，这也是新一代 AI 能有难以让人相信的“想象力”的原因。

在 Diffusion Model (扩散模型) 诞生短短 2 年内，就把 AI 生成艺术带到了可用的程度：

- [这篇 2020 年的论文 Denoising Diffusion Probabilistic Models](https://arxiv.org/abs/2006.11239) ，首次把[2015 年诞生的扩散模型](https://arxiv.org/abs/2006.11239)用在了图像生成上
- 2021 年 1 月 openAI 公布了 [Dall-E](https://openai.com/blog/dall-e/) 并在 [论文中宣布 Diffusion Model (扩散模型) 击败了 GAN (生成对抗网络)（Diffusion Models Beat GANs on Image Synthesis)](https://arxiv.org/pdf/2105.05233.pdf)，为工程界指明了方向。
- 2021 年 10 月开源的文本生成图像工具 [disco-diffusion](https://github.com/alembics/disco-diffusion) 诞生，此后有相当多的基于此的产品出现。
- 2022 年 8 月 [stability.ai](https://stability.ai/) 开源了 [Stable Diffusion](https://github.com/CompVis/stable-diffusion) , 这是目前可用性最高的开源模型，很多商业产品都基于此如： [NovelAI](https://novelai.net/)

![这张图展示了三幅由AI生成的艺术作品，每幅作品下方配有对应的提示词说明。左侧作品呈现出拟人化的咖啡机，正用酷似人手的部件产出一杯咖啡，提示词标注其为“能从人类灵魂中萃取出咖啡的意式咖啡机”；中间作品是戴着墨镜、身着白大褂的熊猫科学家，正操作调配闪亮的化学试剂；右侧作品将柯基的头部塑造为星云爆炸的奇幻效果。这三幅作品直观展现了基于Stable Diffusion等扩散模型的AI生成艺术的创意表现力。](../../media/boxcn2HHvcUP3XmSvGem6nulWHe.png)

[采用 Diffusion Model 的 Dall-E-2 生成的图片](https://cdn.openai.com/papers/dall-e-2.pdf)

## [AI 生成艺术对绘画的冲击](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#ai-%E7%94%9F%E6%88%90%E8%89%BA%E6%9C%AF%E5%AF%B9%E7%BB%98%E7%94%BB%E7%9A%84%E5%86%B2%E5%87%BB)

随着 AI 生成艺术工具的成熟，最近无论是绘画爱好者还是平面设计师，AI 生成对行业会不会造成冲击，AI 会不会取代艺术家成为了备受争议的话题。不过在人们讨论的同时， AI 生成艺术已经开始取代一部分原有的场景下的工作了，所谓「面对汽车，当大多数车夫还在争论汽车有没有用时，聪明的车夫已经在考驾照了」

[*The Atlantic*](https://newsletters.theatlantic.com/galaxy-brain/62fc502abcbd490021afea1e/twitter-viral-outrage-ai-art/) 这样的新闻网站已经在文章的头图中使用 AI 生成的图片来取代原本「图库」网站中人类的作品了

![这是《The Atlantic》2022年8月9日发布的一篇文章页面，文章标题为《Where Does Alex Jones Go From Here?》，作者是Charlie Warzel，文章主题围绕Alex Jones相关审判展开。文章的头图是由AI生成的艺术作品，画面里Alex Jones身处堆满旧报纸的狭小密闭空间内，整体风格带有超现实的艺术质感。图片底部标注有该作品的创作说明，明确说明这是由AI工具Midjourney生成的艺术图，对应了文中提及的该新闻网站用AI生成图片替代传统人类创作图库作品的相关内容。](../../media/boxcntLwSrpoPreYAJlcMYocuHg.jpg)

FZ1XYqJWQAEpygY

甚至连「央视新闻」都已经在时事新闻中都使用 AI 生成的图片

![这是一张AI生成的致敬山火逆行者的主题新闻类图片，画面整体被橙红色的火光笼罩，群山之间山火正肆虐蔓延。几名骑行摩托车的人员正沿着公路向着熊熊燃烧的山火方向前行，义无反顾冲向火场。图片左上角标注有“央视新闻”的蓝色标识，右上角标注有“非新闻图片”的字样。画面下方配有醒目文字“面前是漫天山火 身后是万家灯火”，底部还标注有“致敬最美逆行者”的字样，直观展现出AI生成内容已经进入新闻相关的应用场景中。](../../media/boxcnt5qAjBGxK90IrZrzfjQidf.png)

[连央视新闻的新闻图片（封面）都已经在“偷偷”使用 AI 生成的图片了](https://weibo.com/2656274875/M2P0PsB5A?layerid=4806727516815758)

很可能在更多不注意的角落，AI 生成的作品已经开始被使用了，而大家却还不知道，这意味着一件重要的事实：**大众已经无法分辨** AI 生成作品与纯手工作品了，虽然高质量的艺术创作还很难用 AI 取代，但 AI 生成作品的效率足够高，在大部分日常消费艺术作品（插画、封面、海报）中使用 AI 生成的素材是非常有吸引力的事情。对于艺术创作者而言，不得不承认的使用 AI 生成工具会慢慢的成为创作者必备的技术之一。

### [对 AI 的抵触情绪](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#%E5%AF%B9-ai-%E7%9A%84%E6%8A%B5%E8%A7%A6%E6%83%85%E7%BB%AA)

因为 AI 对于大部分人而言都是难以真正理解的，所以人们会用各种各样的角度看待 AI，其中不乏很多抵触的声音

![这张图片展示了普通网友针对AI生成绘画发布的三类抵触相关观点：成长中的年轻小画师担忧自身尚未形成独立画风，即便保有对绘画的热爱，毕业后也难以获得从业机会；有网友提出设想，呼吁出台法律禁止AI商用绘画，要求用于AI训练的图画需由公司出资买断并明确约定用途，认为画师可请求执法机关核查AI数据库里是否存在自己的作品；还有网友表示应当抵制AI作画，担忧若等到AI绘画发展完全成熟后再行动，普通画师将会彻底失去议价筹码，也清醒地意识到这类抵制大概率难以阻挡AI绘画技术持续迭代完善的趋势。](../../media/boxcnB0Gr9kyVAu17c0qp8sbEkb.png)

不少人会畏惧 AI 生成绘画

我认为在目前国内偏保守的氛围下，这是声音是需要关注的，他们类似于 「新卢德主义者」，核心是因为害怕 「劳动机会的缺乏」而抵触新技术的群体，他们会「自发」的出现，虽然我认为这个时代已经不可能会有新的「[卢德运动](https://baike.baidu.com/item/%E5%8D%A2%E5%BE%B7%E8%BF%90%E5%8A%A8/2928311)」，但是要考虑到如果经济环境不好，产生这些群体的土壤会增加，届时在 AI 技术的宣传与推广上就得考虑到这部分人的存在， 避免产生一些争议。

![这张黑白版画是英国卢德运动的典型场景，画面中两名纺织工正对工厂里的动力纺织机进行破坏：左侧工人高举铁锤，做出砸击纺织机的动作，地面还掉落了一枚工具；右侧工人则操控设备上的部件配合破坏。这一图像是文档中对“新卢德主义者”的具象说明，这类群体正是因惧怕AI绘画替代绘画劳动机会，而产生抵触情绪的人群，和图中因畏惧新技术冲击而破坏生产工具的纺织工群体本质相类。](../../media/boxcnvfmS9x8JdGJkuYcvW9Tced.jpg)

卢德运动中破坏纺织机的纺织工

### [版权与垄断](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#%E7%89%88%E6%9D%83%E4%B8%8E%E5%9E%84%E6%96%AD)

与很多艺术工作者把「AI 当做敌人」把「版权当成保护自己的武器」的观点不一样，在我看来「过于严苛的版权保护将会造成大公司对 AI 的垄断与对创作者的过度剥削」。

研发 AI 生成艺术工具需要大量的「数据」来训练模型，可以说对于 AI 来说「技术」大家最终总会趋于接近，而「数据」才是最重要的资源，对于大公司而言最佳的环境就是对任何艺术作品都进行严格的法律保护，不允许用作 AI 模型的训练，这样大公司就可以运用其资金优势购买艺术作品版权用作数据集制造出效果最好的的 AI 艺术生成工具，这样大公司就可以垄断 AI 艺术生成工具，而垄断的成本由谁支付呢？当然是由创作者们支付，这样创作者只能面对必须高价购买大公司的 AI 工具或者被别的购买了 AI 工具的创作者淘汰的场面。

这在其他领域已经发生过了，现在任何人都能从网络得到上免费开源的可用性极高的人脸识别 AI 工具，因为人脸照片是非常易得的数据源。而医药研发的 AI 工具则被少数的大公司垄断，因为没有人能轻易得到昂贵的医药研发数据。

当然我不是在说不对作品做任何限制与保护才是对的，而是想表达这是一个非常复杂的问题，「简单的严格保护版权」并不是对创作者最有利的选择，因为 AI 生成艺术能释放的生产力实在太大了，生产关系可能需要做出一些改变。

![这是一幅AI生成的名为《AI在作画》的艺术作品：银灰色的简约人形机器人侧对画面，它的一只机械手指尖捏着沾有红色颜料的细锋画笔，另两只机械手臂轻放在桌面上，旁侧斜支着一支沾取了多彩颜料的画笔，桌面还留着晕开的彩色画迹。暗调深灰的背景衬出机器人亮泽的金属质感，呼应了文中AI生成绘画的核心主题，直观呈现出AI参与艺术创作的场景，也关联着相关版权与行业争议的探讨语境。](../../media/boxcnq1czfqUDSzo00jjqJh0rBe.png)

AI 生成的「AI 在作画」

从事实上来说，现在的 AI 生成工具并不是有些人想象中的存储了大量的图片数据然后用某些规则去「拼合」，AI 所用的模型是使用数据集去「训练」产生的，而不是数据本身，用几千 TB 的数据源去训练最终可能只得到几 GB 的模型，大小只有数据集的百万分之一，而使用这个模型生成新作品并不能用简单的「拼合」去理解。

并且人们几乎不可能去判断一个巨大的数据集一定用了某张图去训练，而人类也很难去分辨一张图是否是使用 AI 去创作或者有 AI 参与创作，也就是说只能当做普通作品去看待，看最终的作品有没有侵犯版权。

### [AI 艺术生成工具取代图库](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#ai-%E8%89%BA%E6%9C%AF%E7%94%9F%E6%88%90%E5%B7%A5%E5%85%B7%E5%8F%96%E4%BB%A3%E5%9B%BE%E5%BA%93)

与版权相关的另一个问题是，AI 生成艺术工具可以取代视觉中国、[Shutterstock](https://www.shutterstock.com/zh/explore/flex-subscriptions?pl=PPC_GOO_CN_BD-0&cr=bm&kw=shutershock) 、[Getty](https://gettyimagesgallery.com/) 这样的图库，事实上相比画师们他们才是对 AI 版权的法律判断影响更大的因素，AI 生成工具非常有机会取代他们，版权是唯一的问题，拥有大量图片版权的他们会倾向于阻止 AI 使用图片训练模型。

### [图片真实性危机](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#%E5%9B%BE%E7%89%87%E7%9C%9F%E5%AE%9E%E6%80%A7%E5%8D%B1%E6%9C%BA)

另一个 AI 生成艺术的争议是图片真实性的危机，以前虽然有 Photoshop 甚至胶片时代也有「暗房技术」来制造假图片，但是始终有不小的技术门槛，但是 AI 生成艺术工具让生成假照片的门槛降低了很多，并且 AI 生成的图片很可能比真实照片更有表现力，更利于传播，现在已经有很多时事新闻中的图片是用 AI 生成的了

![这张图围绕重庆缙云山山火事件展开，顶部文字提及重庆人民感谢云南森林消防驰援，且提出以火制火应对山火的观点。下方展示了8张AI生成的山火相关图片，画面呈现山林间燃烧的火焰，以及骑行奔赴火场的消防队员，左侧还配有一段解释以火制火原理的文字说明，底部标注的“大理白族自治州”等信息，结合内容可判断该图片是用于对应AI生成艺术讨论的山火相关素材，契合文档中关于AI生成图片在新闻场景应用的争议背景。](../../media/boxcn9hEqHBDyTgiMzYI4b9k6kb.png)

[10 张新闻图片有 8 张是 AI 生成作品](https://weibo.com/1864280172/M2Ib8e6vH#repost)

## [AI 能不能作用于 UI 设计](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#ai-%E8%83%BD%E4%B8%8D%E8%83%BD%E4%BD%9C%E7%94%A8%E4%BA%8E-ui-%E8%AE%BE%E8%AE%A1)

有的人认为现在 AI 生成艺术虽然看起来「想象力丰富」但却不「精确」不「稳定」，并不适合 UI 创作。但我觉得这其实是「工程」问题而非是 AI 的能力限制。

目前生成图片的 AI 除了生成插画，确实不太适合 UI 设计，因为 UI 设计非常的结构化，神经网络确实很难去「理解规则」，但现实中还会有神经网络与规则算法协作的办法，让 AI 生成「精确」的设计图理论上不存在问题。

而且实际上还有更 UI 合适的模型，就是像 [Github Copilot](https://github.com/features/copilot) 一样，把 UI 设计当做结构化的语法，根据上下文去补全，达到设计一半自动生成剩下一半的效果。我觉得 AI 技术走进 UI 设计领域只是时间问题，目前还没有相关产品可能是因为 UI 设计的结构化数据集比较缺乏，可能只有 Figma 这样拥有大量用户设计图原始数据的厂商才能训练出可靠的模型。

![这张图片展示了一个代码编辑界面，顶部标签栏显示了多个代码文件选项，当前处于选中状态的是名为rating.py的Python文件，其余选项还有rating.js、rating.rb、rating.ts和rating.go。界面内的Python代码区域中，第1行代码为导入os、requests、json、bs4库，第2行代码是从环境变量中读取GOODREADS_API_KEY作为变量key，第4行开始定义一个名为get_rat的函数，代码编辑状态看起来是正在编辑该Python文件，这和上下文提到的用于设计补全的AI工具相关技术形态或代码开发场景有一定关联。](../../media/boxcnzXqoOh4JG7OzZuPJNtgFLe.gif)

[Github Copilot](https://github.com/features/copilot)

## [未来的预测](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#%E6%9C%AA%E6%9D%A5%E7%9A%84%E9%A2%84%E6%B5%8B)

> *人们总是高估新技术在 3 年内的发展，却又低估其在 10 年后的影响* —— *阿玛拉定律*

![这是2015年谷歌DeepDream生成的创意艺术图像，整体呈现出迷幻超现实的视觉风格。画面以大量经AI畸变处理的类猴子奇异生物为主体，这些生物的眼部被夸张放大，分布在画面各处，中心位置的主体生物最为醒目。图像色彩浓烈绚烂，融合荧光绿、暖橙、艳紫等高饱和度色调，背景也填充着层层叠叠的同类畸变形象，完全是神经网络算法对图像特征进行过度解析、重组生成的独特奇幻效果，直观展现了早期AI生成艺术的典型特征。](../../media/boxcnU88M2XI1G4kiFvDmiq0SUf.png)

2015 年谷歌的 [DeepDream](https://en.wikipedia.org/wiki/DeepDream) 生成的蒙娜丽莎

AI 生成艺术从 2014 真正开始起步，花了快 10 年时间迎来了技术突破，影响力进入了指数型的增长，非常不容易，因为技术门槛较低（有高质量的开源实现），接下来的一年里会有非常多的 AI 生成艺术的产品出现，但生成的质量可能并不会在短期有较大的提升，也就是说并不会达到轻易取代人工的地步，使用门槛还是有的，毕竟这次的 AI 生成艺术爆发的原因来自 Diffusion Model (扩散模型)，它解决了 AI 生成的多样性的问题，但还有很多问题等待下一次技术突破，比如对内容逻辑的形式化理解、模型训练的可控性。不过 AI 生成艺术工具的实用性在短时间内很可能会有很大提升，真是无比期待下一个 10 年。

### [速度](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#%E9%80%9F%E5%BA%A6)

AI 生成技术有一个不可能三角：质量、速度、多样性，目前的 Diffusion Model (扩散模型) 着力在质量与多样性上，而速度则是个问题，所以目前的 AI 艺术生成工具的生成速度都非常慢，几十秒甚至几分钟才能出图，虽然比人手工画可快多了，但是由于生成结果的不可预期性，人们需要反复尝试，体验不佳，接下来随着 AI 生成艺术工具的发展，速度一定会得到提升，当能做到输入内容一秒内就能预览到多个结果时，AI 生成艺术工具就会真正改变艺术创作流程。

### [提示词（](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#%E6%8F%90%E7%A4%BA%E8%AF%8D%EF%BC%88prompt%EF%BC%89)[*Prompt*](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#%E6%8F%90%E7%A4%BA%E8%AF%8D%EF%BC%88prompt%EF%BC%89)[）](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#%E6%8F%90%E7%A4%BA%E8%AF%8D%EF%BC%88prompt%EF%BC%89)

另一个会影响 AI 生成工具体验的是提示词，也就是操作 AI 生成绘画的方式，现在 AI 生成艺术依赖的提示词还非常原始和难以操控，甚至写提示词的过程还被称为提示工程（Prompt Engineering），得非常有经验才能生成想要的内容。为了更好的写提示词，还出现了 [promptbase](https://promptbase.com/) 这样贩卖提示词的市场，和很多生成提示词的辅助工具。

未来如何操作 AI 生成绘画将会是 AI 生成工具的重要提升点，除了直接增加提示词的可用性，二次编辑、从草图生成、编辑细节等功能都亟待实现，这些是工程问题，只要时间就可以实现。

>  可以想象会出现一个类似 Github Copilot 的 AI 帮助你编写提示词去操纵另一个 AI 生成图片

### [绘画辅助工具](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#%E7%BB%98%E7%94%BB%E8%BE%85%E5%8A%A9%E5%B7%A5%E5%85%B7)

现在的 AI 生成工具大多面向普通人，针对创作者群体的工具也有很大的发展空间，比如根据已完成内容完成剩下的内容、根据现有作品拓展不同的版本、指导下一步可能的操作这样融入创作工作流的工具。比如 Figma 的 Ando 插件就是一个例子

![这张图展示了名为Ando的AI设计工具的核心功能，左上角以醒目的亮绿色标注出品牌标识“A Ando”。图中用亮绿色连线清晰演示工具的工作逻辑：左侧的线稿运动鞋、抽象图形等输入素材，可经由中间的Ando AI操作面板处理，最终生成右侧的写实3D运动鞋、建筑空间等具象设计成果。面板上设置有Prompt输入框、Reference参考设置项、Prompt Weight参数滑块，底部配有Render生成按钮，右上角标注出该工具的核心能力：“从提示词、形状和图像生成设计创意”，直观体现它作为设计师AI副驾驶的属性。](../../media/boxcnCn7zMeeKsAR7Px5rs6mHxc.png)

Ando - AI Copilot for Designers

### [AI 生成视频](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#ai-%E7%94%9F%E6%88%90%E8%A7%86%E9%A2%91)

既然 AI 可以生成图片，那生成视频自然将会成为下一个待开垦的地带，现在也已经有一些初级尝试了比如：[phenaki.video](https://phenaki.video/#interactive) 和 [Meta 的 Make A Video](https://makeavideo.studio/?fbclid=IwAR0mcw16yIxBQUvoRQtToEFAjuipwlZCpa8fJNjztJfbvsmSWxEM1DQqnoE)

![](../../media/boxcntwJuV0ZbzZ7WFpylPxqenb.webp)

### [AI 生成 3D 模型](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#ai-%E7%94%9F%E6%88%90-3d-%E6%A8%A1%E5%9E%8B)

视频有了，3D 模型也不能少，现在也有一些初期尝试 [dreamfusion3d](https://dreamfusion3d.github.io/gallery.html)

![这是AI生成3D模型项目DreamFusion生成的系列3D成果展示图，共呈现六款不同的生成内容：怀抱红色果实的黑熊、踩着轮滑鞋的绿色螳螂、青蓝色的复古踏板摩托、手举金色奖杯的大猩猩、摆弄蓝色拼图的狐狸、推着绿色割草机的兔子。这些生成的创意3D模型风格诙谐有趣，直观体现了DreamFusion这类AI生成3D模型技术的初期尝试效果，展现出AI生成新奇3D内容的能力。](../../media/boxcnl4Xv7rjiRDrZwVsbhRPKxb.png)

dreamfusion3d

## [最后...](https://moonvy.com/blog/post/2022/diffusion-accelerates-diffusion/#%E6%9C%80%E5%90%8E...)

有些绘画爱好者认为绘画艺术重要的是过程的体验，AI 可以生成优秀的「作品」，但它无法取代创造艺术的体验和乐趣，而创作者体验这些的过程就是艺术的美，这种看法或许有些狭隘了，如果把绘画当做描绘内心与表达自我的一种手段，AI 生成其实也是一种手段， AI 艺术创作者也会在使用 AI 的过程中得到自己的「心流体验」，体会到用 AI 创作的乐趣与艺术的美。

AI 生成艺术，会让更多的人去思考「艺术」的意义与 「人与艺术的关系」。绘画不是一成不变的，它从诞生开始就与技术难解难分，化学工业给绘画带了丰富的色彩，让写实成为可能，给与绘画记录历史的意义。而印刷术让大众能学习绘画成为可能。摄影术又剥夺了绘画写实的价值，让绘画重新去关注内心描述与自我表达，而 AI 生成艺术或许会改变更多。
