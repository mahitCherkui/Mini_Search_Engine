# Mini Search Engine – Project Idea and Design

## 1. Project idea
Mini Search Engine is a small keyword search engine written in Python. It loads a folder of short text documents (news-style articles and Reddit posts), builds an index of every word in them, and lets the user type a search query in the terminal. It returns the top matching documents ranked by how relevant they are, kind of like a really small Google that only searches the files in the `data/` folder. If a query word has a typo, it suggests indexed words that are spelled similarly.

Goal: practice using the right data structures (dictionaries, sets, heaps) to make searching fast instead of reading every document for every query.

Example: typing `rain flooding` returns "Heavy Rain Causes Flooding In Several Towns" with a score of 5, because that is the only document that has both words. Typing `bascetball` returns nothing but prints "Did you mean: basketbal?".

## 2. Dataset
- 90 documents in total, stored in the `data/` folder.
- **15 articles I wrote myself**, stored as `data/doc1.txt` to `data/doc15.txt`. Topics: sports, weather, tech, the city, running, cars, etc. Some articles share words on purpose (for example two basketball articles, three running articles) so ranking can be tested.
- **75 Reddit posts**, 25 each from r/news, r/technology and r/sports, stored as `data/reddit_<subreddit>_<n>.txt`. These were downloaded with `reddit_scraper.py` from Reddit's public RSS feeds (no account or API key needed).
- Format: the first line of each file is the title, and the rest is the text. Many Reddit posts are only a headline or a link, so for those the title is also used as the text.
- Access: the files are included in the GitHub repo, so nothing needs to be downloaded. Running `python3 reddit_scraper.py` downloads the newest posts and overwrites the old Reddit files. Anyone can also add their own `.txt` files to `data/` and they get loaded automatically.
- Bigger optional dataset: the 20 Newsgroups dataset (http://qwone.com/~jason/20Newsgroups/), downloadable as a .tar.gz from that page, or a news headlines dataset from Kaggle. I did not use these, but the program would work with them if each article were saved as its own `.txt` file.

## 3. Software model / design

### Modules (packages) and classes
| File | Contains | Job |
|---|---|---|
| `document.py` | class `Document` | Holds one article or post |
| `preprocess.py` | `preprocess(text)`, `stem(word)`, `STOP_WORDS`, `USE_STEMMING` | Cleans text into a list of words |
| `search_index.py` | class `SearchIndex` | Builds the inverted index, runs searches and makes spelling suggestions |
| `main.py` | `load_documents(folder)`, `main()` | Loads files and runs the user search loop |
| `reddit_scraper.py` | `get_posts(subreddit)`, `remove_tags(text)`, `save_posts(...)`, `main()` | Downloads Reddit posts into `data/` |
| `test_search.py` | class `TestSearch` | Unit tests |
| `compare.py` | script | Compares results with stemming on vs off |

### Classes and methods
**Document**
- Attributes: `doc_id` (int), `title` (str), `text` (str)
- `__str__()` returns "id: title"
- `preview()` returns the first 80 characters of the text

**SearchIndex**
- Attributes: `index` (dict: word -> {doc_id: count}), `documents` (dict: doc_id -> Document), `suggestions` (list of close spellings from the last search)
- `add_document(doc)` preprocesses title + text and adds each word to the index, counting how many times it appears
- `num_docs()` returns how many documents are loaded
- `search(query, k=5)` preprocesses the query, finds documents containing ALL query words (set intersection), scores each one (total count of query words), and returns the top k as (Document, score) pairs. If a query word is not in the index, it returns an empty list and fills `suggestions` with up to 2 similar indexed words for each missing word.

**Functions**
- `preprocess(text)` lowercases, removes punctuation, splits into words, removes stop words, and stems each word (if `USE_STEMMING` is True)
- `stem(word)` cuts common endings (-ing, -ers, -er, -ed, -es, -s) and fixes double letters (running -> runn -> run)
- `load_documents(folder)` reads each `.txt` file in alphabetical order and creates a `Document` (first line = title). Returns an empty list if the folder doesn't exist.
- `main()` builds the index and runs the search loop until the user types `quit` or `exit`. When there are no results it prints the suggestions as "Did you mean: ...?"

**Reddit scraper functions**
- `get_posts(subreddit)` downloads `https://www.reddit.com/r/<subreddit>/.rss`, parses the Atom XML, and returns a list of (title, text) pairs. If Reddit answers with error 429 (too many requests) it waits 30 seconds and retries, up to 3 tries in total.
- `remove_tags(text)` removes HTML tags from the post text and turns entities like `&amp;` back into normal characters. The "submitted by ..." footer Reddit adds is cut off in `get_posts`.
- `save_posts(subreddit, posts, folder)` writes each post to `reddit_<subreddit>_<n>.txt` with the title on the first line, so `load_documents` can read it.
- `main()` scrapes r/news, r/technology and r/sports, waiting 15 seconds between them.

### Class diagram
```mermaid
classDiagram
    class Document {
        +int doc_id
        +str title
        +str text
        +__str__() str
        +preview() str
    }
    class SearchIndex {
        +dict index
        +dict documents
        +list suggestions
        +add_document(doc)
        +num_docs() int
        +search(query, k) list
    }
    class preprocess_module {
        +STOP_WORDS list
        +USE_STEMMING bool
        +preprocess(text) list
        +stem(word) str
    }
    class main_module {
        +load_documents(folder) list
        +main()
    }
    class reddit_scraper_module {
        +get_posts(subreddit) list
        +remove_tags(text) str
        +save_posts(subreddit, posts, folder) int
        +main()
    }
    SearchIndex "1" o-- "*" Document : stores
    SearchIndex ..> preprocess_module : uses
    main_module ..> Document : creates
    main_module ..> SearchIndex : builds
    reddit_scraper_module ..> main_module : writes files that load_documents reads
```

### How they interact
1. (Optional, run separately) `reddit_scraper.py` downloads posts and saves them as `.txt` files in `data/`.
2. `main()` calls `load_documents("data")`, which reads each file and creates `Document` objects.
3. For each document, `main()` calls `index.add_document(doc)`, which calls `preprocess()` and updates the inverted index.
4. In the loop, the user types a query, and `main()` calls `index.search(query, 5)`.
5. `search()` calls `preprocess()` on the query (so it is cleaned the same way as the documents), looks up each word in the index, intersects the sets of doc ids, scores them, and uses a heap to get the top 5. If a word is missing from the index, it uses `difflib` to find close spellings instead.
6. `main()` prints each result's title, score, and preview, or "No results found." plus any "Did you mean" suggestions.

```mermaid
sequenceDiagram
    participant User
    participant main
    participant SearchIndex
    participant preprocess
    main->>main: load_documents("data")
    loop each Document
        main->>SearchIndex: add_document(doc)
        SearchIndex->>preprocess: preprocess(title + text)
        preprocess-->>SearchIndex: list of words
    end
    User->>main: types query
    main->>SearchIndex: search(query, 5)
    SearchIndex->>preprocess: preprocess(query)
    preprocess-->>SearchIndex: query words
    alt every query word is in the index
        SearchIndex-->>main: top k (Document, score)
        main-->>User: prints titles, scores, previews
    else some word is missing
        SearchIndex-->>main: [] (suggestions saved)
        main-->>User: "No results found. Did you mean ...?"
    end
```

## 4. Libraries
All are part of Python's standard library, so nothing needs to be installed:
- `os` – lists and reads the files in the `data/` folder
- `string` – `string.punctuation`, used to remove punctuation
- `heapq` – `heapq.nlargest(k, scores)` to get the top k results
- `difflib` – `get_close_matches` for spelling suggestions
- `unittest` – for the test cases
- `urllib.request` / `urllib.error` – to download the Reddit RSS feeds and handle HTTP errors
- `xml.etree.ElementTree` – to parse the RSS (Atom XML) feeds
- `html` – `html.unescape` to turn `&amp;` and similar back into normal characters
- `time` – to wait between Reddit requests

## 5. Data structures
- **Dictionary (inverted index)** – the main structure. It maps each word to a dictionary of `{doc_id: count}`. Example: `"basketbal" -> {7: 2, 8: 2}` (the stemmed form of "basketball"). Looking up a word is O(1) on average, so search doesn't scan every document. With all 90 documents the index has 767 different words.
- **Dictionary (documents)** – maps `doc_id` to its `Document` object, so results can show titles.
- **Set** – for each query word, the set of doc ids that contain it. Set intersection (`&`) keeps only documents that contain all the words.
- **Heap (priority queue)** – `heapq.nlargest` picks the top k scores without sorting the whole list.
- **List** – stop words, the loaded documents, preprocessed words, the result list, and the spelling suggestions.
- **Tuple** – `(score, doc_id)` pairs for ranking, and `(Document, score)` pairs as results. Tuples compare the score first and then the doc id, so when two documents have the same score the larger doc id comes first.

## 6. Test cases (`test_search.py`)
Most tests use a small index of three docs: 1 "My dog likes to run in the park", 2 "The cat sleeps all day on the couch", 3 "A dog and a cat can be friends. The dog is loud". Some tests build their own tiny index.

| # | Test | Input | Expected |
|---|---|---|---|
| 1 | Word in only one doc | `couch` | only doc 2 |
| 2 | Multi-word query needs all words | `dog cat` | only doc 3 |
| 3 | Case insensitive | `DOG` vs `dog` | same results |
| 4 | Unknown word | `elephant` | empty list, no suggestions, no crash |
| 5 | Empty / blank / only stop words | `""`, `"   "`, `the and` | empty list |
| 6 | Ranking by count | `dog` | doc 3 first (says dog twice) |
| 7 | k limits results | `dog`, k=1 | exactly 1 result |
| 8 | Preprocessing | `"Hello, World! The END."` | `["hello", "world", "end"]` |
| 9 | Stemming | `run` with docs "runner" and "running" | both docs returned |
| 10 | Spelling suggestion | `bascetball` with a doc about basketball | empty list, `"basketbal"` in suggestions |
| 11 | Tie break | `apple` with "apple pie" (doc 1) and "apple tart" (doc 2) | same score, doc 2 first |
| 12 | Missing data folder | `load_documents("this_folder_does_not_exist_xyz")` | empty list, no crash |

Run them with `python3 test_search.py`. All 12 pass.

## 7. Expectations and weaknesses
I expect it to work well and fast for simple keyword searches on a small set of documents. The tests and sample searches (basketball, rain flooding, BATTERY, bascetball, zebra) gave correct results with all 90 documents loaded.

Expected weaknesses:
- **Simple ranking:** score is just word count, so longer documents can win just for being long. TF-IDF would fix this.
- **All words required:** one extra word that isn't in a document makes it return nothing, instead of showing partial matches.
- **Spelling suggestions are basic:** they only appear when a word isn't in the index at all, they show the stemmed word ("basketbal" instead of "basketball"), and they don't search for the suggestion automatically.
- **Basic stemmer:** "battery" and "batteries" still don't match, and some words get cut oddly ("lanes" -> "lan", "smiled" -> "smil"). A real stemmer like Porter (nltk) would be better.
- **Apostrophes:** "team's" becomes "teams".
- **No title boost:** title words count the same as body words. Reddit posts with no text use the title as the text, so their words get counted twice.
- **Reddit data:** Reddit can block or rate limit the scraper, and running it again replaces the saved posts, so search results can change.
- **Small dataset:** only 90 documents, so it hasn't been tested at a large scale.

Future improvements: TF-IDF ranking, extra weight for title words, partial matches when no document has every word, better spelling suggestions, and testing on 20 Newsgroups.
