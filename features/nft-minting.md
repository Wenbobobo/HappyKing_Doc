# NFT 铸造与收藏 (NFT Minting & Collection)

HappyKing 平台独特的 [AI 生成 NFT](../core-concepts/ai-nfts.md) 为创作者提供了将热门内容转化为独特数字藏品的机会。

## 铸造资格 (Minting Eligibility)

要获得铸造 AI NFT 的资格，创作者的“空间 (Space)”需要满足以下条件：

1.  **热度达标：** “空间”的 [热度值 (Heat Value)](../core-concepts/heat-value.md) 必须达到平台设定的阈值。
2.  **代币已发行：** 该“空间”必须已经成功发行了其专属的 [内容生成代币 (Content-Generated Token)](../core-concepts/content-tokens.md)。

只有满足这两个条件的**空间创作者**，才有资格铸造与该空间关联的 AI NFT。

## 铸造流程 (Minting Process)

1.  **获取资格：** 创作者在平台内收到其空间符合 NFT 铸造资格的通知。
2.  **发起铸造：** 创作者选择执行铸造操作。
3.  **AI 生成：** 平台后端调用 AI 模型，分析空间内容并生成独特的 NFT 图像或媒体。
4.  **元数据上链：** NFT 的元数据（包含 AI 生成的媒体链接、属性等）被上传至去中心化存储网络，并将元数据链接记录在区块链上。
5.  **NFT 到账：** 铸造完成的 NFT 会发送到创作者的钱包地址。

## NFT 收藏与展示

*   **个人中心展示：** 用户可以在自己的 [个人中心 (User Profile)](user-profile.md) 页面查看到自己铸造或拥有的 NFT。
*   **NFT 市场（未来）：**
    *   未来，这些 AI NFT 以及平台可能发行的官方 NFT，将可能在主流的 NFT 市场（如 OpenSea）上进行交易和流通。
    *   平台也可能内置 NFT 展示或交易的功能模块。
*   **潜在的稀有度与等级：** 如 [核心概念 - AI 生成 NFT](../core-concepts/ai-nfts.md) 中所述，未来可能为 NFT 增加等级、边框等视觉元素，提升其收藏价值和稀有度。

NFT 铸造与收藏功能为 HappyKing 的创作者提供了独特的荣誉象征和潜在的价值回报，也为收藏家带来了新颖的数字艺术品类。