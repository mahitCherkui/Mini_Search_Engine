# Mini_Search_Engine
A search engine that only looks through a select few documents (my own news articles plus posts pulled from Reddit) and gives you the top matching results.

## How to run
You need Python 3 (I used 3.14 but any Python 3 should work). No libraries need to be installed.

```
python3 main.py
```
Type a word or a few words and press enter. Type `quit` (or `exit`) to stop.

To run the tests:
```
python3 test_search.py
```

To compare with stemming on and off:
```
python3 compare.py
```

To download fresh Reddit posts into the `data` folder (needs internet, takes about 30 seconds because of the waits between requests):
```
python3 reddit_scraper.py
```

## 1. Project idea
The program loads a bunch of text documents (short news articles and Reddit posts) and lets you search them by keyword. You type a query and it gives back the top matching documents ranked by how relevant they are. If you make a typo it suggests words that are close. It's like a really small version of Google but only for the files in the `data` folder.

## 2. Dataset
There are 90 documents in the `data/` folder:
- **15 articles I wrote myself** (`doc1.txt` to `doc15.txt`). They are about different topics (sports, weather, tech, the city, running, etc.) and some of them share words on purpose so the ranking can be tested.
- **75 Reddit posts** from r/news, r/technology and r/sports, 25 from each (`reddit_news_1.txt`, `reddit_technology_1.txt`, `reddit_sports_1.txt`, ...). These were downloaded with `reddit_scraper.py`.

Every file has the same format: the first line is the title and the rest is the text. A lot of Reddit posts are just a headline or a link with no text, so for those the scraper uses the title as the text too.

You don't have to download anything since the files are in the repo. You can run `reddit_scraper.py` to get the newest posts (it overwrites the old reddit files), or add your own `.txt` files to the folder and they will get loaded (first line = title). If you want a bigger dataset you could use the 20 Newsgroups dataset (http://qwone.com/~jason/20Newsgroups/) or a news headlines dataset from Kaggle, but I didn't use those.

## 3. Design
Files:
- `document.py` - `Document` class. Stores `doc_id`, `title`, `text`. Has `preview()` that returns the first 80 characters.
- `preprocess.py` - `preprocess(text)` makes the text lowercase, removes punctuation, splits into words, removes stop words and stems them (see improvements). Also has `stem(word)` and the `USE_STEMMING` switch.
- `search_index.py` - `SearchIndex` class.
  - `add_document(doc)` - preprocesses the title + text and adds every word to the inverted index.
  - `search(query, k)` - preprocesses the query, finds the documents that have all the words, scores them, and returns the top k. If a query word isn't in any document it saves close spellings in `index.suggestions`.
- `main.py` - `load_documents(folder)` reads the txt files into Document objects, `main()` builds the index and runs the search loop.
- `reddit_scraper.py` - downloads posts from Reddit's RSS feeds and saves each one as a `.txt` file in `data/`.
- `test_search.py` - unit tests.
- `compare.py` - runs some queries with stemming off and on.

How they work together: `main.py` loads the files -> makes `Document` objects -> `add_document()` for each one (which calls `preprocess()`) -> then in the loop every query goes to `search()` (which also calls `preprocess()` on the query so it matches the same way) -> results get printed, or a "Did you mean" suggestion if there were no results.

`reddit_scraper.py` is separate and only runs when you want new data:
- `get_posts(subreddit)` downloads `https://www.reddit.com/r/<subreddit>/.rss` and reads the title and text of each post out of the XML. If Reddit says "too many requests" (error 429) it waits 30 seconds and tries again, up to 3 times.
- `remove_tags(text)` strips the HTML tags out of the post text and turns things like `&amp;` back into `&`. It also cuts off the "submitted by ..." part Reddit adds at the end.
- `save_posts(subreddit, posts, folder)` writes each post to `reddit_<subreddit>_<number>.txt` with the title on the first line so `load_documents` can read it.
- `main()` does this for news, technology and sports, waiting 15 seconds between each one.

## 4. Libraries
- `string` - for `string.punctuation`
- `heapq` - for `nlargest` to get the top k results
- `difflib` - for `get_close_matches` to suggest spellings
- `os` - for reading the files in the data folder
- `unittest` - for the tests
- `urllib.request` / `urllib.error` - for downloading the Reddit feeds
- `xml.etree.ElementTree` - for reading the RSS (Atom XML) feeds
- `html` - for `unescape` to fix things like `&amp;`
- `time` - for waiting between Reddit requests

All of these come with Python so nothing to install.

## 5. Data structures
- **Dictionary (inverted index)** - this is the main one. It maps each word to another dictionary of `{doc_id: count}`. So for "basketball" (stemmed to "basketbal") it is `{7: 2, 8: 2}`. This means search doesn't have to look through every document, it just looks up the word. With all 90 documents there are 767 different words in the index.
- **Dictionary (documents)** - maps `doc_id` to its `Document` object so results can show titles.
- **Set** - for each query word I take the set of doc ids that contain it and do set intersection (`&`) to get the docs that have ALL the words.
- **Heap** - `heapq.nlargest(k, scores)` to get the top k results without sorting the whole list.
- **Tuple** - `(score, doc_id)` pairs for ranking. Tuples compare the score first, so if two docs have the same score the larger doc id goes first.
- **List** - stop words, the list of documents, the list of results and the spelling suggestions.

Algorithms: searching/lookup with hashing (dict), set intersection, a heap (priority queue) for picking the top k, and string similarity (difflib) for spelling suggestions. Ranking is basically counting.

## 6. Test cases
In `test_search.py`:
1. a word that is in only one document returns that document
2. a two word query only returns docs that have both words
3. search is case insensitive ("DOG" and "dog" give the same results)
4. an unknown word returns an empty list (no crash) and no suggestions when nothing is close
5. empty query, spaces only, or only stop words returns an empty list (no crash)
6. the doc that has the word more times is ranked first
7. `k` limits the number of results
8. preprocess removes punctuation, uppercase and stop words
9. stemming: "run" finds both "runner" and "running"
10. spelling: "bascetball" returns nothing but suggests "basketbal"
11. tie break: two docs with the same score come back larger doc id first
12. a data folder that doesn't exist returns an empty list instead of crashing

All 12 pass:
```
............
----------------------------------------------------------------------
Ran 12 tests in 0.001s

OK
```
(it also prints "this_folder_does_not_exist_xyz not found" because of test 12, that's expected)

## 7. Expectations / weaknesses
I expected it to work well for simple searches on a small set of docs. Expected weaknesses:
- it only matches exact words so "run" and "running" are different words (I tried to fix this, see below)
- ranking is just word count so longer documents could win just because they're longer
- all words have to be in the doc, so if you type one extra word that's not there you get nothing
- no spelling correction, "basketbal" finds nothing (I added suggestions for this, see below)
- apostrophes just get removed so "team's" becomes "teams"

## Results
Here is what I got running `main.py` with some searches (with stemming turned on, all 90 documents loaded):

```
==== Mini Search Engine ====
Loaded 90 documents
Type a search, or type quit to exit

Search: basketball
Top results:
1. Local High School Basketball Team Wins State Championship  (score: 2)
2. Basketball Star Signs New Contract  (score: 2)

Search: rain flooding
Top results:
1. Heavy Rain Causes Flooding In Several Towns  (score: 5)

Search: BATTERY
Top results:
1. Tech Company Releases New Phone With Longer Battery  (score: 2)
2. Electric Car Sales Keep Growing  (score: 1)

Search: bascetball
No results found.
Did you mean: basketbal?

Search: zebra
No results found.

Search: the
No results found.
```
(I cut out the preview lines so it's shorter)

Interpreting the results:
- "basketball" found the 2 basketball articles and nothing else, which is right. They both have a score of 2 because they both say basketball once in the title and once in the text so it's a tie.
- "rain flooding" only gave the flooding article even though the storm article also says "rain". That's because the storm article doesn't have "flooding" and the search needs all the words. Score is 5 because rain and flooding show up a bunch of times.
- "BATTERY" in caps still worked so case insensitive works. The phone article is first because it says battery twice (title + text), the electric car one only says it once.
- "bascetball" is a typo so there are no results, but it suggests "basketbal" (that's the stemmed version of basketball, which is how it's stored in the index).
- "zebra" isn't in any doc and nothing is close to it, so there's no suggestion. "the" is a stop word. Both return nothing and don't crash.

Note: the doc ids come from the order the files get loaded, which is alphabetical, so doc10.txt loads before doc2.txt, and all the `doc` files load before the `reddit` files. That's why the ids in compare.py don't match the file names.

## Improvements

### Stemming
The biggest problem I saw was that "run", "running" and "runner" were treated as totally different words. So searching "run" gave 0 results even though several documents are about running.

To fix it I wrote a simple stemmer (`stem()` in `preprocess.py`). It cuts off endings like -ing, -er, -ers, -ed, -es, -s and then fixes double letters (running -> runn -> run). It's applied to both the documents and the query so they match the same way. You can turn it off with `USE_STEMMING = False` in `preprocess.py`.

Output from `compare.py` with all 90 documents (numbers in brackets are doc ids):
```
===== stemming = False =====
running         4 results  [27, 9, 14, 5]
run             0 results  []
runner          1 results  [14]
basketball      2 results  [8, 7]
rain            2 results  [11, 3]
battery         2 results  [10, 15]
coding classes  1 results  [2]
electric cars   1 results  [15]
storm power     1 results  [3]

===== stemming = True =====
running         4 results  [14, 9, 27, 5]
run             4 results  [14, 9, 27, 5]
runner          4 results  [14, 9, 27, 5]
basketball      2 results  [8, 7]
rain            2 results  [11, 3]
battery         2 results  [10, 15]
coding classes  1 results  [2]
electric cars   1 results  [15]
storm power     1 results  [3]
```

With stemming, "run", "running" and "runner" all give the same 4 documents (the marathon article, the running/sleep study, the park with a running track, and a Reddit post about a building collapse that has "sending people running for cover" in it). Without it "run" gave nothing. The marathon article (14) also moved to first for "running" because it has "runner" and "running" which now count as the same word, which makes sense since it's the most about running. The other searches didn't change so it didn't break anything.

Doc 27 (the Reddit post) shows a downside of Reddit data: the post has no text so its title is used as the text too, which means every word in it gets counted twice.

Problems with my stemmer:
- "battery" and "batteries" still don't match (becomes "battery" and "batteri")
- some words get cut weird, like "lanes" -> "lan" or "smiled" -> "smil". It still works since the query gets cut the same way but it's not perfect
- a real stemmer like the Porter stemmer (in the nltk library) would be better

### Spelling suggestions
If a query word isn't in the index at all, `search()` uses `difflib.get_close_matches` to find up to 2 words in the index that are spelled similarly (at least 70% similar). `main.py` prints them as "Did you mean: ...?". It only suggests, it doesn't search for the suggested word automatically. Because the index stores stemmed words, the suggestion is the stemmed version (like "basketbal" instead of "basketball").

### More data from Reddit
15 documents was pretty small, so I added `reddit_scraper.py` to download real posts from r/news, r/technology and r/sports. That brought it up to 90 documents. I used the RSS feed instead of the Reddit API because it doesn't need an account or API key. Reddit limits how often you can ask, so the scraper waits between subreddits and retries if it gets told "too many requests".

### Other things I could do to make it better if I had more time
- use TF-IDF instead of just word count so common words matter less and long documents don't win just for being long
- give title words more points than words in the text (and don't count the title twice for Reddit posts with no text)
- if no doc has all the words, show docs that have some of them instead of nothing
- show the real word in spelling suggestions instead of the stemmed one, and maybe search for it automatically
- try it on a bigger dataset like 20 Newsgroups

## References
- Python docs for heapq: https://docs.python.org/3/library/heapq.html
- Python docs for sets: https://docs.python.org/3/tutorial/datastructures.html#sets
- Python docs for unittest: https://docs.python.org/3/library/unittest.html
- Python docs for difflib: https://docs.python.org/3/library/difflib.html
- Python docs for urllib.request: https://docs.python.org/3/library/urllib.request.html
- Python docs for xml.etree.ElementTree: https://docs.python.org/3/library/xml.etree.elementtree.html
- Inverted index: https://en.wikipedia.org/wiki/Inverted_index
- Stemming and the Porter stemmer: https://en.wikipedia.org/wiki/Stemming
- Stop words: https://en.wikipedia.org/wiki/Stop_word
- 20 Newsgroups dataset: http://qwone.com/~jason/20Newsgroups/
- Class notes on dictionaries, sets and heaps
