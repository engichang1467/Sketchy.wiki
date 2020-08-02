# Wikipedia API

## To get the definition

First, we need to fetch the API and convert it to JSON.

(WARNING: the URL that fetches the definition is very different from the URL for the links, so we need to keep both of those links)
```javascript
var word = 'apple'
const fetchFromAPI = await fetch(`https://en.wikipedia.org/w/api.php?action=query&list=search&prop=info&inprop=url&utf8=&format=json&origin=*&srlimit=20&srsearch=${word}`)
const convertToJSON = await fetchFromAPI.json()
```

You will see an object in JSON format like the example below.
```bash
>> console.log(convertToJSON)
{
    batchcomplete: "",
    continue: {
        sroffset: 20,
        continue: "-||info"
    },
    query: {
        searchinfo: {
            totalhits: 76674,
            suggestion: "apply",
            suggestionsnippet: "apply"
        },
        search: [
            {
                ns: 0,
                title: "Apple",
                pageid: 18978754,
                size: 76539,
                wordcount: 7784,
                snippet: "An <span class="searchmatch">apple</span> is an edible fruit produced by an <span class="searchmatch">apple</span> tree (Malus domestica). <span class="searchmatch">Apple</span> trees are cultivated worldwide and are the most widely grown species in",
                timestamp: "2020-07-31T15:58:15Z"
            },
            {
                ns: 0,
                title: "Apple Inc.",
                pageid: 856,
                size: 338093,
                wordcount: 32490,
                snippet: "Store, <span class="searchmatch">Apple</span> Music, <span class="searchmatch">Apple</span> TV+, iMessage, and iCloud. Other services include <span class="searchmatch">Apple</span> Store, Genius Bar, <span class="searchmatch">Apple</span>Care, <span class="searchmatch">Apple</span> Pay, <span class="searchmatch">Apple</span> Pay Cash, and <span class="searchmatch">Apple</span> Card",
                timestamp: "2020-08-02T18:56:48Z"
            },
            ...
        ]
    } 
}
```

Now, we want the definition of the word that we want, which we can find it in the ```snippet``` attribute from the first object in the ```search``` list.

To locate that, we need to go into the ```query``` object, and then go into the object list called ```search```. From there, we can simply pick the first object from the list, and find the ```snippet``` to get the definition. 
```javascript
const definition = convertToJSON['query']['search'][0]['snippet']
```

Once you do that, You should get the result like the one below.
```bash
>> console.log(definition)
"An <span class='searchmatch'>apple</span> is an edible fruit produced by an <span class='searchmatch'>apple</span> tree (Malus domestica). <span class='searchmatch'>Apple</span> trees are cultivated worldwide and are the most widely grown species in"
```

## To get the link

First, we need to fetch the API and convert it to JSON.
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

[How to build a Wikipedia Search App with JavaScript (ES6)](https://freshman.tech/wikipedia-javascript/)