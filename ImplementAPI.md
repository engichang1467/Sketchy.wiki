# API Implementation

## To get the definition

First, we need to fetch the dictionary API and convert it to JSON.

(WARNING: the URL that fetches the definition is very different from the URL for the links, so we need to keep both of those links)
```javascript
var word = 'apple'
const fetchFromAPI = await fetch(`https://api.dictionaryapi.dev/api/v2/entries/en/${word}`)
const convertToJSON = await fetchFromAPI.json()
```

You will see an object in JSON format like the example below.
```bash
>> console.log(convertToJSON)
[
    {
        word: "apple",
        phonetics: [
            {
                text: "/ˈæpəl/",
                audio: "https://lex-audio.useremarkable.com/mp3/apple_us_1.mp3"
            }
        ],
        meanings: [
            {
                partOfSpeech: "noun",
                definitions: [
                    {
                        definition: "The round fruit of a tree of the rose family, which typically has thin red or green skin and crisp flesh. Many varieties have been developed as dessert or cooking fruit or for making cider.",
                        example: "It could be something specific, Victoria plum skins or green apples."
                    },
                    {
                        definition: "The tree which bears apples.",
                        example: "The whole house is covered in Virginia creeper and among the trees are an apple tree, cedar, Japanese cedar and large cypress."
                    },
                    {
                        definition: "short for Big Apple",
                        example: "Five Points, where the action takes place, looks alien to anything currently considered Big in the Apple."
                    }
                ]
            }
        ]
    }
]
```

To access the definition, we need to go into the first object of the list, and then go into the object list called ```meanings```. From there, we go into the first object of another object list called ```definitions```, and pick the first object to get the definition in that ```definition``` part. 
```javascript
const definition = convertToJSON[0]['meanings'][0]['definitions'][0]["definition"]
```

Once you do that, You should get the result like the one below.
```bash
>> console.log(definition)
"The round fruit of a tree of the rose family, which typically has thin red or green skin and crisp flesh. Many varieties have been developed as dessert or cooking fruit or for making cider."
```

## To get the link

First, we need to fetch the Wiki API and convert it to JSON.
```javascript
var word = 'apple'
const fetchFromAPI = await fetch(`https://en.wikipedia.org/w/api.php?action=opensearch&format=json&search=${word}`)
const convertToJSON = await fetchFromAPI.json()
```

You will see a list like the one below.
```bash
>> console.log(convertToJSON)
[
    "apple",
    [
        "Apple",
        "Apple Inc.",
        "Apple TV",
        "Apple-designed processors",
        "Apple Watch",
        "Apple Maps",
        "Apple Park",
        "Apple Pay",
        "Apple Worldwide Developers Conference",
        "Apple Lisa"
    ],
    [
        "",
        "",
        "",
        "",
        "",
        "",
        "",
        "",
        "",
        ""
    ],
    [
        "https://en.wikipedia.org/wiki/Apple",
        "https://en.wikipedia.org/wiki/Apple_Inc.",
        "https://en.wikipedia.org/wiki/Apple_TV",
        "https://en.wikipedia.org/wiki/Apple-designed_processors",
        "https://en.wikipedia.org/wiki/Apple_Watch",
        "https://en.wikipedia.org/wiki/Apple_Maps",
        "https://en.wikipedia.org/wiki/Apple_Park",
        "https://en.wikipedia.org/wiki/Apple_Pay",
        "https://en.wikipedia.org/wiki/Apple_Worldwide_Developers_Conference",
        "https://en.wikipedia.org/wiki/Apple_Lisa"
    ]
]
```

Now, we want the wiki link of the word, which we can find it on the first link from the link array.

To locate that, we need to go to the fourth element of the array (the link array) and pick the first element from that array.

```javascript
    var link = convertToJSON[3][0]
```

Once you do that, you should get the result like below.
```bash
>> console.log(link)
https://en.wikipedia.org/wiki/Apple
```

## To find out more

[Web Scraped Google Dictionary API](https://stackoverflow.com/questions/22740789/how-to-use-to-google-dictionary-as-an-api)

[How to build a Wikipedia Search App with JavaScript (ES6)](https://freshman.tech/wikipedia-javascript/)