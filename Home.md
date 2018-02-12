[中文维基](https://github.com/c4rO-0/YouTube-Filter/wiki/%E4%B8%BB%E9%A1%B5) | [English Wiki](https://github.com/c4rO-0/YouTube-Filter/wiki) 

Welcome to the YouTube-Filter wiki!

---


# Guidance

- Developer [README](https://github.com/c4rO-0/YouTube-Filter/blob/master/README_en.md)
- User [wiki page (current page)](https://github.com/c4rO-0/YouTube-Filter/wiki) 
- Issues [Issues page](https://github.com/c4rO-0/YouTube-Filter/issues)

# Basic introduction
- You could get the latest news about your concerned videos by adding keyword entries in the [settings page](moz-extension://4b5ff6ac-d880-4121-98b2-3f6df36a6933/settings/optionsV6.html).

- By adding playlist, you could know the update in time. 

[[more introduction](https://github.com/c4rO-0/YouTube-Filter/wiki/Introduction)]

# basic rules

1. one keyword entry includes keywords and the channel name.
2. one keyword is at least. Separate multiple keywords with comma(,)
3. channel name is following the last keyword. Separate keywords and channel name with colon(;)

e.g. I want to know the videos about "Rick and Morty"

1. keyword slide

`Rick and Morty`

This will show all the videos, whose titles includes "Rick and Morty".


2. keyword slide

`Rick and Morty,(Season 3)`

This will show all the videos, whose titles includes both "Rick and Morty" and "(Season 3)".

3. keyword slide

`Rick And Morty;Adult Swim`

This will show all the videos, whose titles includes both "Rick And Morty" in "Adult Swim" channnel.

[[More rules](https://github.com/c4rO-0/YouTube-Filter/wiki/Introduction)]

## Basic structure of program files
This extension is mainly coded by JavaScript. The files are divided into 5 parts.

**core** : public functions.

**settings** : the scrips and HTML for "settings" page.

**background** : searching keywords, sending message to tags.

**content** : the scripts for youtube.com/feed/subscriptions page.

**popup** : Who knows?

[[更多规则](https://github.com/c4rO-0/YouTube-Filter/wiki/Structure)]

