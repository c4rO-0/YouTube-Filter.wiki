[中文维基](https://github.com/c4rO-0/YouTube-Filter/wiki/%E4%B8%BB%E9%A1%B5) | [English Wiki](https://github.com/c4rO-0/YouTube-Filter/wiki) 

Welcome to the YouTube-Filter wiki!

---


# Guidance

- Developer [README](https://github.com/c4rO-0/YouTube-Filter/blob/master/README_en.md)
- User [wiki page (current page)](https://github.com/c4rO-0/YouTube-Filter/wiki) 
- Issues [Issues page](https://github.com/c4rO-0/YouTube-Filter/issues)

# Basic introduction
- You could get the latest news about your concerned videos by adding keyword slides in the [settings page](moz-extension://4b5ff6ac-d880-4121-98b2-3f6df36a6933/settings/optionsV6.html).

- By adding playlist, you could know the update in time. 

[[more introduction](https://github.com/c4rO-0/YouTube-Filter/wiki/Introduction)]

# basic rules

1. one keyword slide includes keywords and the channel name.
2. one keyword is at least. Separate multiple keywords with comma(,)
3. channel name is following the last keyword. Separate keywords and channel name with colon(;)

e.g. I want to know the videos about "Rick and Morty"

1. keyword slide

`Rick and Morty`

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

