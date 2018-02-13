[中文维基](https://github.com/c4rO-0/YouTube-Filter/wiki/%E4%B8%BB%E9%A1%B5) | [English Wiki](https://github.com/c4rO-0/YouTube-Filter/wiki) 

Welcome to the YouTube-Filter wiki!

---


# Guidance

- Developer [README](https://github.com/c4rO-0/YouTube-Filter/blob/master/README_en.md)
- User [wiki page (current page)](https://github.com/c4rO-0/YouTube-Filter/wiki) 
- Issues [Issues page](https://github.com/c4rO-0/YouTube-Filter/issues)

# Basic introduction
- You could get the latest news about your concerned videos by adding keyword entries in the [settings page](moz-extension://4b5ff6ac-d880-4121-98b2-3f6df36a6933/settings/optionsV6.html).

e.g. I want to know the latest updated "Rick And Morty" on in "Adult Swim" channel, but I don't want to know other animes. Add "Rick And Morty;Adult Swim" in this extension, you could do that!

- By adding playlist, you could know the update in time. 

e.g. I want to know the latest update of "Music Videos" playlist created by "Mike Tompkins". Add "Music Videos;Mike Tompkins" in this extension, and check `playlist`.

[[more introduction](https://github.com/c4rO-0/YouTube-Filter/wiki/Introduction)]

# basic rules

1. one keyword entry includes any number of keywords and one channel name.
2. at least one keyword required. multiple keywords should be separated with comma(,)
3. channel name is following the last keyword. Separate keywords and channel name with colon(;)

e.g. I want to know the videos about "Rick and Morty"

1. keyword entry

`Rick and Morty`

This will show all the videos, whose titles includes "Rick and Morty".


2. keyword entry

`Rick and Morty,(Season 3)`

This will show all the videos, whose titles includes both "Rick and Morty" and "(Season 3)".

3. keyword entry

`Rick And Morty;Adult Swim`

This will show all the videos, whose titles includes "Rick And Morty" in "Adult Swim" channel.

[[More rules](https://github.com/c4rO-0/YouTube-Filter/wiki/Introduction)]

## Basic structure of program files
This extension is mainly coded in JavaScript. The files are divided into 5 parts.

**lib**: common classes and functions, include jQuery

**settings** : add and edit keywords

**background** : search keywords

**content** : run on youtube subscription page, to display results.(unfinished)

**popup** : popup a window to display results

[[更多规则](https://github.com/c4rO-0/YouTube-Filter/wiki/Structure)]

