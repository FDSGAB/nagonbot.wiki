# Introduction


## Data
In this section, some of the data files used in the project are explained more in depth.

### SpeechPatterns.csv

The SpeechPatterns.csv is a table like file which the setup uses to create the [kokoro.json](#kokorojson) file. It basically consists of a `entry` column to count the number of entries, a `tag` columns that specifies the topic which the sentences of the `value` column belong to. The `type` column is there just to differ which sentences the bot will receive and identify (pattern) and which sentences the bot will respond with (response).


### database.db

The database.db file contains the same table as the SpeechPatterns.csv file, however, since it is a database file, it's more difficult to be altered. In the most recent versions of nagonbot I decided to not use it since it is harder to read it when the program becomes a package. However, I believe a database file would be a great implementation if you made a chatbot like this that spoke more than one language. In that case you would not need a lot of .csv files to make a kokoro.json like file.

### kokoro.json

This is the most important data file because it is the data file used in the model creation and training. It contains every subject that I included in the bot place under the 'tag' tag and every pattern and response that the bot should look out for and answer accordingly.

Note that this is the same dataset structure used in the intents.json file in [Neural Nine](https://github.com/NeuralNine)'s chatbot project called [neuralintents](https://github.com/NeuralNine/neuralintents)


## Model


### words.pkl


### classes.pkl


### nagonmodel.h5