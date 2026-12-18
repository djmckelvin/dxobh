全民彩票welcome 🚀 前往 http://77YG.VIP 📲【万人聊天室，精准计划】🏅【䒽-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】【首单返利50%】🎯 帮你制定适合你的参与方式（资金规划，技巧分析）

全民彩票welcome 👑【罔-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】🏆【十年老台，提分秒到】前往 http://www.𝟽𝟽𝚢𝚐.𝚟𝚒𝚙 ⚖️【宁孙万金，不失一客】💎 夢XZ星辰 【与阳光同行，与好运相伴】

![港澳彩网官网入口(𝟕𝟕𝐲𝐠.𝐯𝐢𝐩)](https://cdn.dbimg.app/MQbKUTXa.jpg)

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

![富彩网welcome购彩(𝟕𝟕𝐲𝐠.𝐯𝐢𝐩)](https://cdn.dbimg.app/8RvwUlAw.jpg)

## 七、总结

Python 可以轻松实现 TXT 文件去重、排序、合并、关键词筛选和次数统计等功能。

通过简单的代码组合，就能完成大量文本的自动化整理，减少手动操作，提高日常办公和数据处理效率。

-----------------------近日热点新闻导读------------------------

1：中国与塞浦路斯建交55周年 两国领导人互致贺电

2：2027年起生产安全事故隐患排查治理条例正式施行 企业安全管理进一步规范

3：全球半导体与人工智能产业链持续调整 科技企业关注算力供应能力

4：美国与越南在二十国集团峰会期间签署贸易文件 双边经贸合作迎来新进展

5：全球半导体与人工智能产业链持续调整 科技企业关注算力供应能力

6：中国航展多款国产先进航空装备首次公开亮相 航空制造技术受到关注

7：11月份国民经济运行总体平稳 工业生产与服务业保持增长

8：全球半导体与人工智能产业链持续调整 科技企业关注算力供应能力

9：2027年宏观经济政策方向受到市场关注 扩大内需成为重要议题

10：国际社会关注G20峰会成果 全球贸易保护主义问题引发讨论

11：我国持续推进农业普查工作 为农业现代化发展提供数据支持

12：中国航展集中展示国产航空装备发展成果 商用飞机产业链合作进一步深化

13：中俄第二十一轮战略安全磋商即将举行 双方加强战略沟通与协调

14：国际社会关注G20峰会成果 全球贸易保护主义问题引发讨论

15：11月份国民经济运行总体平稳 工业生产与服务业保持增长

16：全球广告市场增长预期上调 人工智能应用成为行业增长新动力

17：AI生成影视续集引发版权争议 网络内容创作边界受到关注

18：央行部署会宁地震抗震救灾金融服务保障工作

19：央行部署会宁地震抗震救灾金融服务保障工作

20：冬季雨雪天气影响部分地区体育赛事安排 户外运动安全受到关注

小知——📰更新时间：2026-12-18  15:47:17