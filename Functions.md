# Functions

Besides chatting, nagonbot features some simple functions that are triggered when you talk about specific topics with it.

## Dictionary

Using words like 辞典, 辞書, 意味 and so on, will trigger the dictionary function.

After triggered, the bot asks you which word do you want to look up. After receiving the word, the bot runs a script that gets all the definitions of the word contained on [Weblio](https://www.weblio.jp/) and print them on the console.


## Weather

When using words like 天気, you'll trigger the weather function. This function collects the current state of the weather in Sao Paulo, Brazil and also the current temperature, using the site [Climatempo](https://www.climatempo.com.br/). I know this function is too specific for one location. I'd like to improve it to create a better experience for any location you run the bot from.

## Date and Time

Upon request, the bot will tell the time, weekday, date and so on based on your system's time.


## Age

If you ask the bot it's age, it will calculate it based around the estimated year in which seishounagon was born.