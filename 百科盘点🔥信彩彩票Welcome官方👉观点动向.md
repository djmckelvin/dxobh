信彩彩票Welcome官方 🚀 前往 http://77YG.VIP 📲【万人聊天室，精准计划】🏅【䒽-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】【首单返利50%】🎯 帮你制定适合你的参与方式（资金规划，技巧分析）

信彩彩票Welcome官方 👑【罔-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】🏆【十年老台，提分秒到】前往 http://www.𝟽𝟽𝚢𝚐.𝚟𝚒𝚙 ⚖️【宁孙万金，不失一客】💎 鶴QW明珠 【与阳光同行，与好运相伴】

![创行娱乐网页版官网(𝟕𝟕𝐲𝐠.𝐯𝐢𝐩)](https://cdn.dbimg.app/MQbKUTXa.jpg)

# Python 批量处理 TXT 文件教程：去重、排序、合并与关键词筛选

在日常办公和数据整理中，经常需要处理大量 TXT 文本文件，例如删除重复内容、清理空白行、合并多个文件、筛选关键词以及统计出现次数。

使用 Python 可以自动完成这些操作，无需安装第三方库，适用于 Windows 10 和 Windows 11 系统。

## 一、TXT 文件批量处理的常见需求

Python 可以实现以下功能：

- 删除重复关键词，保留原始顺序。
- 清理空白行和多余空格。
- 批量合并多个 TXT 文件。
- 按照关键词长度筛选内容。
- 统计关键词出现次数。
- 按照指定规则排列文本。

## 二、Python 实现文本去重

使用字典去重，可以删除重复内容，同时保留原始排列顺序。

```python
from pathlib import Path

lines = Path("input.txt").read_text(
    encoding="utf-8-sig"
).splitlines()

lines = [line.strip() for line in lines if line.strip()]

result = list(dict.fromkeys(lines))

Path("output.txt").write_text(
    "\n".join(result), encoding="utf-8"
)

print("去重完成！")
```

程序运行后会生成 output.txt，原始文件不会被修改。

## 三、批量合并多个 TXT 文件

将需要合并的 TXT 文件放入 data 文件夹，运行以下代码：

```python
from pathlib import Path

folder = Path("data")

with open("merged.txt", "w", encoding="utf-8") as output:
    for file in sorted(folder.glob("*.txt")):
        content = file.read_text(encoding="utf-8-sig")
        if content.strip():
            output.write(content.rstrip("\r\n") + "\n")

print("文件合并完成！")
```

程序会按照文件名称依次读取，并将内容统一保存到 merged.txt。

## 四、按照关键词长度筛选

使用 len() 函数可以快速筛选指定长度的关键词。

```python
result = [line for line in lines if len(line) == 4]
```

常用筛选方式：

- `len(line) == 3`：筛选3个字符。
- `len(line) == 5`：筛选5个字符。
- `len(line) >= 4`：筛选不少于4个字符。
- `len(line) <= 8`：筛选不超过8个字符。

## 五、关键词出现次数统计

利用 Counter 可以快速统计每条内容的出现次数。

```python
from collections import Counter

counts = Counter(lines)

for keyword, count in counts.most_common():
    print(keyword, count)
```

统计结果会按照出现次数从高到低排列。

## 六、常见问题

**1. TXT 文件出现乱码怎么办？**

检查文件编码，UTF-8 文件使用 `utf-8`，GBK 文件可以使用 `gbk`。

**2. 去重后如何保留原始顺序？**

使用 `list(dict.fromkeys(lines))` 即可。

**3. 是否需要安装第三方库？**

不需要，本文使用的功能均来自 Python 标准库。

**4. 如何防止原始文件丢失？**

建议将处理结果保存到新的 TXT 文件，不要直接覆盖原始文件。

![福彩堂彩票购彩大厅(𝟕𝟕𝐲𝐠.𝐯𝐢𝐩)](https://cdn.dbimg.app/8RvwUlAw.jpg)

## 七、总结

Python 可以轻松实现 TXT 文件去重、排序、合并、关键词筛选和次数统计等功能。

通过简单的代码组合，就能完成大量文本的自动化整理，减少手动操作，提高日常办公和数据处理效率。

-----------------------近日热点新闻导读------------------------

1：多地迎来大范围雨雪和明显降温 冬季取暖与道路交通安全受到关注

2：中国常驻联合国副代表呼吁防止军国主义卷土重来

3：习近平在美国迈阿密会见法国总统马克龙 中法关系受到关注

4：我国加快建设现代化产业体系 新质生产力成为明年经济工作重要方向

5：全球科技企业加快人工智能商业化布局 新应用场景持续拓展

6：我国发布人工智能赋能自然资源管理实施意见 推动自然资源治理数字化转型

7：我国加快建设现代化产业体系 新质生产力成为明年经济工作重要方向

8：俄乌双方宣布岁末年初三次阶段性停火安排 地区和平进程受到关注

9：刘国中强调高质量完成第四次全国农业普查任务

10：人工智能产业竞争延伸至基础设施领域 全球科技企业加快资本布局

11：全球投资者关注美联储利率政策 美国国债与全球汇率走势受到影响

12：2027年宏观经济政策方向受到市场关注 扩大内需成为重要议题

13：年末文化旅游消费逐步升温 多地推出冬季文旅特色活动

14：我国深海钻探技术取得重要进展 海洋科学研究能力持续增强

15：11月份一线城市商品住宅销售价格同比由降转涨 房地产市场变化受到关注

16：央行部署会宁地震抗震救灾金融服务保障工作

17：全球媒体行业关注AI内容生产技术 新闻传播模式迎来新变化

18：我国持续推进农业普查工作 为农业现代化发展提供数据支持

19：我国发布《全国社会保障基金境内投资管理办法》 优化基金投资范围

20：中俄第二十一轮战略安全磋商即将举行 双方加强战略沟通与协调

小知——📰更新时间：2026-12-18  15:54:39