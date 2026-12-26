<div align="center">

# 一词千面 · WordPrism 中文版

**FoloToy AI Passport 离线英语词卡与 26 项随身工具**

![版本](https://img.shields.io/badge/中文版-v1.0.0-18685D) ![芯片](https://img.shields.io/badge/ESP32--C3-8_MB-334155) ![词条](https://img.shields.io/badge/词条-9%2C464-B45309) ![释义](https://img.shields.io/badge/中文释义-60%2C453-18685D)

**[前往 FoloToy 官方应用商店 · 在线体验与一键安装](https://ai-passport.folotoy.cn/plays/3686/)**

**[手动下载与刷写](#install) · [三键操作](#keys) · [六本词书](#decks) · [随身工具](#tools) · [版权与侵删](#rights)**

</div>

## 30 秒看懂一词千面

看到 **address**，你先想到的可能是「地址」。读到 **address a problem** 时，它又有「着手处理」的意思。用这张词卡，先想一想自己还记得几个意思，再按一下揭晓。

<p align="center"><img src="images/cover.png" width="390" alt="一词千面中文版宣传封面，仅供参考"></p>

| 你可能想知道 | 中文版 v1.0.0 |
| --- | --- |
| 能背哪些词？ | 高考、四级、六级、熟词僻义、词组和全库联背，共 **9,464 个去重词条、60,453 条中文释义**。 |
| 怎么复习？ | 遮住释义自测，标记「不熟」后短时再练。每天可设 10–50 词的小目标，在统计里看学习进度。 |
| 小屏看得清吗？ | 衬线大词头、6 档字号、8 套主题，长释义自动分页。 |
| 需要联网吗？ | 日常背词和 26 项工具均可离线使用。备份、导出生词或对时时，在设置里开启临时热点，用手机浏览器操作。 |

> 封面和下方配图为功能示意，仅供参考。界面、按键布局和显示效果以设备实际运行为准。

<a id="install"></a>
## 一、安装与在线体验
 [《一词千面》官方应用商店页面](https://ai-passport.folotoy.cn/plays/3686/)，选择 **在线体验** 即可先试用。想装到 AI Passport 上，选择 **一键安装**，按页面提示操作即可。

### 手动下载与刷写

适用设备为 **FoloToy AI Passport（ESP32-C3、8 MB Flash、240 × 320 竖屏）**。点击下表文件，再选 GitHub 文件页的 **Download raw file**。两种镜像只选一个。

| 使用场景 | 固件下载 | 写入地址 |
| --- | --- | --- |
| 首次安装，已确认设备布局兼容 | [中文版完整镜像 · full.bin](firmware/FoloToy-AI-Passport-v1.0.0-zh-full.bin) | `0x0` |
| 已确认分区兼容，仅替换应用 | [中文版应用镜像 · app.bin](firmware/FoloToy-AI-Passport-v1.0.0-zh-app.bin) | `0x10000` |

> [!WARNING]
> **先备份学习记录，确认设备恢复方式。** 完整镜像会覆盖设置和学习数据区。两种镜像的写入范围都经过旧版曾预留的 `0x356000` 地址。若设备依赖该处的身份数据，请暂停刷写，先确认恢复方案。不要整片擦除，也不要假定跨版本升级能保留进度。

<details>
<summary>查看文件校验和命令行写入方法</summary>

打开 [SHA-256 清单](SHA256SUMS)，用 PowerShell 在下载目录执行 `Get-FileHash .\*.bin -Algorithm SHA256`，逐位核对所选文件。应用镜像从完整镜像偏移 `0x10000` 处直接提取。

用支持数据传输的 USB 线连接设备。以下命令适用于 esptool 5，将 `COM3` 替换为实际串口，**仅执行所选镜像对应的一条**。

```powershell
# 首次安装
python -m esptool --chip esp32c3 --port COM3 write-flash 0x0 FoloToy-AI-Passport-v1.0.0-zh-full.bin

# 仅替换兼容分区中的应用
python -m esptool --chip esp32c3 --port COM3 write-flash 0x10000 FoloToy-AI-Passport-v1.0.0-zh-app.bin
```

</details>

<a id="keys"></a>
## 二、三颗键，练完一个词

默认从上到下为 **UP / DOWN / OK**。第一次可以先翻到一个眼熟的词，按下面的顺序试一遍。

| 当前画面 | 按键 | 效果 |
| --- | --- | --- |
| 普通词卡 | 短按 UP / DOWN | 翻页或切词 |
| 普通词卡 | 短按 OK | 标记生词 |
| 普通词卡 | 长按 UP | 遮住释义，开始自测 |
| 释义已遮住 | 短按 OK | 揭晓答案 |
| 答案已揭晓 | 短按 UP / DOWN | 分别记为「不熟」或「认识」 |
| 词卡或菜单 | 长按 OK | 打开菜单或逐级返回 |

<p align="center">
<img src="images/gallery-zh-1-senses.png" width="47%" alt="address 的多种释义">
<img src="images/gallery-zh-3-recall.png" width="47%" alt="遮义、揭晓与自评">
</p>

<a id="decks"></a>
## 三、六本词书，共用一份进度

长按 **OK** 进入菜单切换词书。同一个词可以出现在多本词书里，切换后沿用已有学习进度。各本数量有重叠，全库按词条去重。

| 词书 | 条目 | 词书 | 条目 |
| --- | ---: | --- | ---: |
| 高考核心 | 3,962 | 熟词僻义精选 | 7,137 |
| 四级全库 | 4,833 | 六级全库 | 8,955 |
| 高频词组 | 297 | 全库联背 | 9,464 |

<a id="tools"></a>
## 四、26 项离线随身工具

| 分类 | 菜单里的工具 |
| --- | --- |
| 时间 · 6 | 日历、数字时钟、模拟时钟、秒表、计时器、番茄钟 |
| 学习 · 7 | 学习计时、单词拼写、随机抽查、速算练习、四则括号计算器、摩尔斯练习、每日一句（558 句双语，支持收藏） |
| 声音 · 4 | 分贝计、多乐器校音器、节拍器、蜂鸣求救器 |
| 日常 · 9 | 呼吸训练、屏幕手电筒、石头剪刀布、今天吃什么、电子木鱼、答案之书、骰子随机数、幸运转盘、计数器 |

<p align="center">
<img src="images/gallery-zh-4-decks.png" width="47%" alt="六本词书与主题预览">
<img src="images/gallery-zh-2-tools.png" width="47%" alt="四类随身工具">
</p>

<a id="rights"></a>
## 五、版权与侵删

**词库整理自公开网络学习资料，仅作学习交流使用，如涉及版权问题请联系作者侵删；非任何考试机构或出版社的授权产品。**

词条、释义、例句、图片等内容的权利归各自权利人所有。如有版权或署名问题，请通过 [GitHub Issues](https://github.com/timeRATE-966/WordPrism-CN/issues/new) 联系作者，注明涉及的词条或图片、对应版本及原始出处。收到后会尽快核实并删除或更正。请勿在 Issue 中上传身份证件等敏感资料。

感谢 [FoloToy](https://gitee.com/FoloToy/ai-passport)、LVGL 以及 Noto Sans SC、Noto Sans、Source Serif 4 字体项目。相关[第三方许可文本](notices/)分别适用于对应组件，不涵盖整套词库或宣传素材。

