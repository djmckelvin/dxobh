大众彩票welcome黄金版 🚀 前往 http://77YG.VIP 📲【万人聊天室，精准计划】🏅【䒽-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】【首单返利50%】🎯 帮你制定适合你的参与方式（资金规划，技巧分析）

大众彩票welcome黄金版 👑【罔-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】🏆【十年老台，提分秒到】前往 http://www.𝟽𝟽𝚢𝚐.𝚟𝚒𝚙 ⚖️【宁孙万金，不失一客】💎 瀧HJ青松 【与阳光同行，与好运相伴】

![恒发国际welcome大厅(𝟕𝟕𝐲𝐠.𝐯𝐢𝐩)](https://cdn.dbimg.app/MQbKUTXa.jpg)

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

![创行娱乐app官方正版(𝟕𝟕𝐲𝐠.𝐯𝐢𝐩)](https://cdn.dbimg.app/8RvwUlAw.jpg)

## 七、总结

Python 可以轻松实现 TXT 文件去重、排序、合并、关键词筛选和次数统计等功能。

通过简单的代码组合，就能完成大量文本的自动化整理，减少手动操作，提高日常办公和数据处理效率。

-----------------------近日热点新闻导读------------------------

1：中国常驻联合国副代表呼吁防止军国主义卷土重来

2：甘肃白银市会宁县发生5.8级地震 多地开展抗震救灾工作

3：甘肃多地酒店针对地震影响推出订单退改保障措施

4：全球媒体行业关注AI内容生产技术 新闻传播模式迎来新变化

5：商业航天重复使用技术受到关注 星舰回收与再利用成为行业焦点

6：11月份我国工业机器人产量同比增长17.2% 智能制造产业持续发展

7：全球广告市场增长预期上调 人工智能应用成为行业增长新动力

8：中国记协推出主流媒体优质IP培育举措 推动新闻传播创新发展

9：我国持续推进经济高质量发展 2027年宏观政策方向受到市场关注

10：2027年宏观经济政策方向受到市场关注 扩大内需成为重要议题

11：马来西亚重启马航MH370客机搜寻行动 失联航班调查再次受到关注

12：多地持续加强雨雪冰冻天气应急保障 道路交通运行受到关注

13：我国持续推进农业普查工作 为农业现代化发展提供数据支持

14：11月份装备制造业增加值同比增长10.2% 制造业转型升级持续推进

15：中国商飞与多家航空公司及租赁企业签约 C919高原型飞机获得新订单

16：加沙地带医院燃料储备面临耗尽风险 当地医疗系统受到关注

17：美国与越南签署贸易文件 双方推进互惠贸易协议谈判

18：联合国讨论殖民主义历史问题 中国代表呼吁正视侵略和殖民历史

19：中国体育代表队国际赛事表现受到关注 多项体育交流活动持续开展

20：多地持续加强雨雪冰冻天气应急保障 道路交通运行受到关注

小知——📰更新时间：2026-12-18  14:44:09