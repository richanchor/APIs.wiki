Build Vimp data Categorization service. [Read more](https://github.com/Vinapo/Recommender/wiki/%5BVimp%5D-Build-Topic-Modeling-with-LDA-for-Vimp-data)

##Build LDA Model and get report
After building LDA Model (running all steps in [**Data needed**](https://github.com/Vinapo/Recommender/wiki/%5BVimp%5D-Build-Topic-Modeling-with-LDA-for-Vimp-data#data-needed)), we can get report files (.csv format). In each file, we have a report of topics included 4 fields:

```
Topic, Category Name, Score, Top keywords
```

Among them, field *Topic*, *Score* and *Top keywords* are given. Read and fill in field *Category Name* with the topic's meaning (review keywords carefully), then push them up server.

##Run service

Run the service by:

```bash
./bin/recsys/develop.sh -Xmx15G recsys.Daemon vimptopic --folder=/path/to/data/folder --numtopics=NumberOfTopics --report=/path/to/report/file
```

**folder:** The folder haves stopwords file, and a sub-folder, named /model, included model files.

**numtopics:** The number of topics

**report:** (optional) The report folder included the map between category index and category name. (filled files at the previous step)

**-Xmx15G:** Set a suitable amount RAM for loading all models.

##Request

###With json data

Using parameter **json** with 5 attribute: *meta_title*, *meta_description*, *media_type*, *text*, *link*

```
http://ra2v.richanchor.com/vimptopic/?f=text&json=%7B%22meta_description%22%3Anull%2C%22meta_title%22%3Anull%2C%22media_type%22%3A1%2C%22link%22%3A%22https%3A%2F%2Fwww.facebook.com%2Fequalvision%2Fphotos%2Fa.123857723909.106333.53290028909%2F10154022902253910%2F%3Ftype%3D3%22%2C%22text%22%3A%22Renaissance+%7C+Out+now+%E2%9A%AB%E2%9A%AA%5Cn%5Cnpolyphia.merchnow.com%22%7D
```

**Note:** request must be encoded by URLEncoder. If you need to test, you can use Advanced REST Client. ([A Chrome's extension](https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo?hl=en-US)). This extension supports Encode URL and is easy to use.

###With string input:

Let's specific some needed parameters:

**input:** string input

**type:** (*full*, *meta*, *text*, default = *full*) type of input

**num:** (-1 - 5, default = -1) specific media type. (if this param equals -1, query all media types)

```
http://ra2v.richanchor.com/vimptopic/?f=json&input=Lonestar%2C++Where+are+you+out+tonight%3F+This+feeling+I'm+trying+to+fight+It's+dark+and+I+think+that+I+would+give+anything+For+you+to+shine+down+on+me+How+far+you+are%3F++I+just+don't+know..&type=text&num=4
```

##Respond formats

There 2 respond formats:

###Text

Using parameter **f=text**

```
http://ra2v.richanchor.com/vimptopic/?f=text&json=%7B%22meta_description%22%3Anull%2C%22meta_title%22%3Anull%2C%22media_type%22%3A1%2C%22link%22%3A%22https%3A%2F%2Fwww.facebook.com%2Fequalvision%2Fphotos%2Fa.123857723909.106333.53290028909%2F10154022902253910%2F%3Ftype%3D3%22%2C%22text%22%3A%22Renaissance+%7C+Out+now+%E2%9A%AB%E2%9A%AA%5Cn%5Cnpolyphia.merchnow.com%22%7D
```

Result:

```
INPUT INFO:

	URL:https://www.facebook.com/equalvision/photos/a.123857723909.106333.53290028909/10154022902253910/?type=3
	Media type: 1
	Text: Renaissance | Out now ⚫⚪

polyphia.merchnow.com

PREDICTED TOPICS:

	Model: Type: text, media type: ALL:
		* Topic: 3 -  with probability 32.92%
		  Represented words: exhibition; author; musical; painting; william; production; films; jazz; library; george; irish; writing; writer; 
		* Topic: 19 -  with probability 19.27%
		  Represented words: vip; downtown; bunny; drinks; christmas; admission; brunch; booth; craft; pizza; brewing; irish; menu; 

	Model: Type: text, media type: 1:
		* Topic: 16 -  with probability 25.45%
		  Represented words: beer; wine; patrick's; egg; holiday; drink; vip; coffee; bunny; christmas; drinks; hunt; restaurant; 
		* Topic: 11 -  with probability 22.20%
		  Represented words: museum; exhibition; gallery; artists; painting; century; works; images; arts; born; modern; paintings; ancient; 

	Model: Type: full, media type: ALL:
		* Topic: 7 - Gastronomy  with probability 25.74%
		  Represented words: restaurants; marathon; monster; dining; drinks; brunch; expo; admission; cafe; brewing; booth; parking; chef; 
		* Topic: 27 - Writing with probability 28.78%
		  Represented words: exhibition; library; william; jazz; kate; merle; richard; prince; broadway; haggard; documentary; mary; writer; 

	Model: Type: full, media type: 1:
		* Topic: 26 - Museum with probability 26.99%
		  Represented words: museum; exhibition; gallery; artists; painting; century; works; images; earth; science; arts; ancient; library; 

```

###json:

Using parameter **f=json**

```
http://ra2v.richanchor.com/vimptopic/?f=json&json=%7B%22meta_description%22%3Anull%2C%22meta_title%22%3Anull%2C%22media_type%22%3A1%2C%22link%22%3A%22https%3A%2F%2Fwww.facebook.com%2Fequalvision%2Fphotos%2Fa.123857723909.106333.53290028909%2F10154022902253910%2F%3Ftype%3D3%22%2C%22text%22%3A%22Renaissance+%7C+Out+now+%E2%9A%AB%E2%9A%AA%5Cn%5Cnpolyphia.merchnow.com%22%7D
```

Result:

```
[{"modelType":"text","mediaType":0,"predicts":[{"topicIndex":3,"topicName":"","probability":0.32619130874198704,"representedWords":"exhibition; author; musical; painting; william; production; films; jazz; library; george; irish; writing; writer; "},{"topicIndex":19,"topicName":"","probability":0.17890224887994818,"representedWords":"vip; downtown; bunny; drinks; christmas; admission; brunch; booth; craft; pizza; brewing; irish; menu; "}]},{"modelType":"text","mediaType":1,"predicts":[{"topicIndex":16,"topicName":"","probability":0.22742819348503868,"representedWords":"beer; wine; patrick's; egg; holiday; drink; vip; coffee; bunny; christmas; drinks; hunt; restaurant; "},{"topicIndex":11,"topicName":"","probability":0.21344063871241176,"representedWords":"museum; exhibition; gallery; artists; painting; century; works; images; arts; born; modern; paintings; ancient; "}]},{"modelType":"full","mediaType":0,"predicts":[{"topicIndex":7,"topicName":"Gastronomy ","probability":0.25742930170015904,"representedWords":"restaurants; marathon; monster; dining; drinks; brunch; expo; admission; cafe; brewing; booth; parking; chef; "},{"topicIndex":27,"topicName":"Writing","probability":0.2908022712067733,"representedWords":"exhibition; library; william; jazz; kate; merle; richard; prince; broadway; haggard; documentary; mary; writer; "}]},{"modelType":"full","mediaType":1,"predicts":[{"topicIndex":26,"topicName":"Museum","probability":0.2389045955379818,"representedWords":"museum; exhibition; gallery; artists; painting; century; works; images; earth; science; arts; ancient; library; "},{"topicIndex":27,"topicName":"Playing","probability":0.12795121474765486,"representedWords":"dance; concert; vip; doors; song; listen; theatre; radio; records; tix; songs; guest; july; "}]}]
```
##FUTURE WORK

* Improve performance

* Use **TF-IDF** to build keywords for input

* Online learning