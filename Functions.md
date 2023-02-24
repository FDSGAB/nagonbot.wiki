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

## BGM

### BGM function 

The BGM function is a little tricky, for that reason, it is not available in the pip install nagonbot setup. However it is being worked on.

It basically plays background music during the chatbot's usage upon request. And also stops upon request.

### BGMs used in nagonbot

The BGMs are taken from [dova-s](https://dova-s.jp/) which is a japanese site for copyright free music.

The songs available inside the bot are the following: 
- [お雑煮の香り.mp3](https://dova-s.jp/bgm/download17948.html)

- [monstruo.mp3](https://dova-s.jp/bgm/download15587.html)

- [new spring](https://dova-s.jp/bgm/download16181.html)

- [竜宮城](https://dova-s.jp/bgm/download16515.html)

- [低音忠実性](https://dova-s.jp/bgm/play16551.html)

## Voice

The voice function is pretty simple. It takes every string regarding nagonbot's speech and uses the Google Translate voice to read it, using the gTTS library.

In previous versions, the bot used the pytts3 library. However, for it to work, you would need the Japanese language installed in your machine. In order to avoid making this function useless to everyone without Japanese in their machines, I chose to bind this function to the user's internet connection instead.