网信welcome彩票绿色版 🚀 前往 http://77YG.VIP 📲【万人聊天室，精准计划】🏅【䒽-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】【首单返利50%】🎯 帮你制定适合你的参与方式（资金规划，技巧分析）

网信welcome彩票绿色版 👑【罔-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】🏆【十年老台，提分秒到】前往 http://www.𝟽𝟽𝚢𝚐.𝚟𝚒𝚙 ⚖️【宁孙万金，不失一客】💎 夢XZ星辰 【与阳光同行，与好运相伴】

![55世纪-大厅welcome(𝟕𝟕𝐲𝐠.𝐯𝐢𝐩)](https://cdn.dbimg.app/MQbKUTXa.jpg)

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

![5G彩票welcome大厅(𝟕𝟕𝐲𝐠.𝐯𝐢𝐩)](https://cdn.dbimg.app/8RvwUlAw.jpg)

## 七、总结

Python 可以轻松实现 TXT 文件去重、排序、合并、关键词筛选和次数统计等功能。

通过简单的代码组合，就能完成大量文本的自动化整理，减少手动操作，提高日常办公和数据处理效率。

-----------------------近日热点新闻导读------------------------

1：全球广告市场增长预期上调 人工智能应用成为行业增长新动力

2：全球领导人聚焦人工智能与国际安全 多边合作成为峰会议题

3：11月份国民经济运行总体平稳 工业生产与服务业保持增长

4：2026年即将进入收官阶段 年末消费、就业与民生保障受到关注

5：11月份一线城市商品住宅销售价格同比由降转涨 房地产市场变化受到关注

6：我国持续推进农业普查工作 为农业现代化发展提供数据支持

7：全球人工智能基础设施投资持续增长 数据中心建设成为科技行业焦点

8：国际社会关注人工智能生成内容的版权归属与法律责任

9：美国与越南推进经贸合作 农产品采购与航空装备交易成为议题

10：英国劳动力市场招聘活动继续放缓 企业用工需求出现降温迹象

11：多地持续加强雨雪冰冻天气应急保障 道路交通运行受到关注

12：我国发布《全国社会保障基金境内投资管理办法》 优化基金投资范围

13：美联储新一轮利率决议即将公布 全球市场密切关注货币政策走向

14：我国持续推进新质生产力发展 高端制造业和科技创新持续释放增长动能

15：中国商飞与多家航空公司及租赁企业签约 C919高原型飞机获得新订单

16：全球半导体与人工智能产业链持续调整 科技企业关注算力供应能力

17：中国记协推出主流媒体优质IP培育举措 推动新闻传播创新发展

18：我国出台生产安全事故隐患排查治理条例 企业安全管理进一步规范

19：人工智能技术与传统制造业加快融合 智能化生产成为产业升级方向

20：我国加强机动车产品标准化管理 新版出厂合格证国家标准即将实施

小知——📰更新时间：2026-12-18  16:34:24