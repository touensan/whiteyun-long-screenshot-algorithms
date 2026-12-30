# 白云长截屏合并算法方案 | WhiteYun Long Screenshot Stitching Algorithms

这是一个独立于 Android APP 的、长期维护的算法研究与协作仓库。目标是把“连续滚动截图如何可靠地合成一张长图”拆成可验证、可替换的模块，方便对计算机视觉、图像处理、OCR、GPU 和跨平台实现感兴趣的开发者参与。方案已在大量 Android 长截屏实践中持续迭代，在常见连续滚动页面上大多数情况下有效；遇到证据不足的页面会明确保留复核路径。

白云截屏 APP 的实现位于 [`touensan/whiteyun-screenshot`](https://github.com/touensan/whiteyun-screenshot)；本仓库只讨论方案、实验、接口和可复现的思路。

## 多语言入口

中文是维护语言，技术细节以 [`docs/algorithm.md`](docs/algorithm.md) 为准。

| 语言 | 入口 |
| --- | --- |
| English | [`README.en.md`](README.en.md) |
| 日本語 | [`README.ja.md`](README.ja.md) |
| 한국어 | [`README.ko.md`](README.ko.md) |
| Español | [`README.es.md`](README.es.md) |
| Français | [`README.fr.md`](README.fr.md) |
| Deutsch | [`README.de.md`](README.de.md) |
| Русский | [`README.ru.md`](README.ru.md) |
| العربية | [`README.ar.md`](README.ar.md) |
| Bahasa Indonesia | [`README.id.md`](README.id.md) |

欢迎补充更多语言。翻译不要求逐字对应，但算法名称、阈值单位和失败语义不能被弱化。

## 更新日志

算法方案的公开迭代记录见 [`CHANGELOG.md`](CHANGELOG.md)。这里记录的是算法与实验方案的演进，不等同于 Android APP 的版本号；每次重要调整都应附上场景、指标、已知限制和可复现实验。

## 方案概览

```mermaid
flowchart LR
    A[连续截图帧] --> B[检测静态边缘]
    B --> C[裁出可匹配内容区]
    C --> D[候选重叠搜索]
    D --> E[视觉评分 + 分块一致性]
    E --> F{轨迹与置信度通过?}
    F -->|是| G[安全接缝与流式输出]
    F -->|否| H[保留候选并请求人工复核]
    G --> I[临时文件校验后原子发布]
```

核心原则：**视觉证据优先，滚动轨迹只作先验；证据不足时不猜。** 周期性聊天气泡、固定工具栏、动态状态栏和轻微滚动抖动，都可能让“最高分候选”并不是真正的接缝。

## 当前算法要点

1. **内容区归一化**：从多帧采样检测稳定的顶部、底部边缘，避免状态栏、导航栏和右侧滚动指示器污染匹配。
2. **重叠搜索**：先粗搜，再以约 4 px 步长细化，最后逐像素搜索；候选按视觉差异排序，而不是直接相信无障碍事件给出的滚动距离。
3. **分块一致性**：把重叠区域切成小块，检查灰度、边缘和纹理差异。候选需要达到整体得分、分块共识和接缝得分的联合门槛。
4. **重复内容消歧**：保留最多 8 个视觉候选；连续确认的 3～5 条接缝取中位数，形成局部轨迹先验，并在预期值附近约 ±48 px 有界重搜。轨迹不能单独证明接缝正确。
5. **安全接缝**：在重叠区避开视口底部可能切断文字的一行，选择低墨迹、对齐代价较小的行作为裁切位置。
6. **失败保护**：候选不满足置信度、共识或领先幅度时，标记为待人工复核，保留最佳草稿，不发布看似完整但可能错位的长图。
7. **流式写出**：帧可先落盘，分析时只解码相邻帧；输出写入 `.part` 临时文件，校验宽高后再原子替换，降低大图内存峰值和中断损坏风险。

完整的公式、伪代码、参数解释和升级方向见 [`docs/algorithm.md`](docs/algorithm.md)。

## 可复现实验摘要

[从 GitHub 下载源码 ZIP](https://github.com/touensan/whiteyun-long-screenshot-algorithms/archive/refs/heads/main.zip)。如果在中国大陆访问 GitHub 时下载缓慢或连接不稳定，可改用[夸克网盘备用下载](https://pan.quark.cn/s/376c38e0f8ee)。

这些数字是 Android 截图上的工程验证，不是跨设备的学术基准：

| 项目 | 当前实现/观测 |
| --- | --- |
| 候选池 | 最多 8 个 |
| 轨迹先验 | 最近 3～5 条已确认接缝的中位数 |
| 轨迹有界重搜 | 预期重叠附近 ±48 px |
| 分块共识目标 | 强匹配约 95%；真实会话中已接受接缝约 96～98% |
| 近重复判定 | 采样网格变化约 2% |
| 压力样本 | 80 帧，输出约 1440×103301；32 帧，输出约 1440×25502 |

阈值必须按设备缩放、内容密度和截图编码重新标定；不要把这些常数当成所有平台的规范。

## 欢迎贡献

优先欢迎以下方向：

- 相位相关、光流、特征匹配与现有像素评分的对照实验；
- 用 Top-K / Viterbi 等方法建模可变滚动步长；
- 文本行、OCR 或版面感知的接缝避让；
- 置信度校准、合成周期内容数据集和对抗性测试；
- OpenCV、Rust、WebAssembly、GPU/NEON 等跨平台实现；
- 小语种翻译，以及从不同字体、RTL 布局和低纹理界面收集的匿名指标。

请先阅读 [`CONTRIBUTING.md`](CONTRIBUTING.md)。不要提交真实聊天记录、通知内容或带个人信息的截图；优先使用合成帧、打码帧、尺寸与哈希、评分日志。

## 许可证与范围

文档、伪代码和示例采用 MIT License。仓库不承诺任何特定设备或页面一定能自动拼接；可靠的产品行为应包括可解释的失败状态和人工复核路径。

问题反馈：[wsygxb@qq.com](mailto:wsygxb@qq.com)

<details>
<summary>微信</summary>

<img src="docs/contact/wechat-feedback.jpg" width="240" alt="微信二维码">

</details>
