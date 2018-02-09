[中文维基](https://github.com/c4rO-0/YouTube-Filter/wiki/%E4%B8%BB%E9%A1%B5) | [English Wiki](https://github.com/c4rO-0/YouTube-Filter/wiki) 

Welcome to the YouTube-Filter wiki!

---


# Guidance

- Developer [README](https://github.com/c4rO-0/YouTube-Filter/blob/master/README_en.md)
- User [wiki page (current page)](https://github.com/c4rO-0/YouTube-Filter/wiki) 
- Issues [Issues page](https://github.com/c4rO-0/YouTube-Filter/issues)

# Basic introduction
- 通过在[settings页面](moz-extension://4b5ff6ac-d880-4121-98b2-3f6df36a6933/settings/optionsV6.html)添加关键词条, 可以更快的获取相关视频更新信息.

- 通过关注播放列表, 可以第一时间获取播放列表更新动态.

[[更多介绍](https://github.com/c4rO-0/YouTube-Filter/wiki/%E4%BB%8B%E7%BB%8D)]

# 基本规则

关键词条构建规则 : 
1. 关键词条由关键词和频道名构成. 
2. 关键词数量要大于1个, 关键词使用逗号","连接.
3. 频道名称为可填选项. 频道名在关键词条的最后一位,用分号";"与最后一个关键词连接.

例如, 我想关注"爸爸去哪"的相关视频.
1. 关键词条为

`爸爸去哪`

该种填法,会将Youtube上能搜索到含有"爸爸去哪"标题的视频全部展示出来.


2. 关键词为

`爸爸去哪,期完整版`

会将标题含有"爸爸去哪"和"期完整版"的视频展示出来.

3. 关键词为

`爸爸去哪,期完整版;湖南卫视芒果TV官方频道 China HunanTV Official Channel`

会将湖南卫视频道发布的标题含有"爸爸去哪"和"期完整版"的视频展示出来.

[[更多规则](https://github.com/c4rO-0/YouTube-Filter/wiki/%E8%A7%84%E5%88%99)]

## 基本程序结构
本插件使用javascript开发. 总共分为5部分.

**内核(core)** : 储存公用函数.

**设置页面(settings)** : 设置页面的脚本和html.

**后台运行(background)** : 查询网址, 过滤等指令执行的地方.

**content** : 在youtube订阅页面执行的脚本.

**图标弹窗(popup)** : 

[[更多规则](https://github.com/c4rO-0/YouTube-Filter/wiki/%E7%A8%8B%E5%BA%8F%E7%BB%93%E6%9E%84)]

