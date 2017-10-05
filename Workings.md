# The Workings

**API**

This app directly accesses the NYTimes API with my own API Key. This is a bad idea. What it SHOULD do is securely talk to a simple text-serving server that returns all the summaries in a convenient JSON object from static HTML pages, which are replaced every hour or so. That way:
* the server securely has the API KEY
* there's much less traffic to the NYT API
* other sources of text can be blended in (tweets, wikipedia entries, whatever)
* Those datasets too can be cached/saved locally and used offline. Text is cheap!

**Algorithm**

The hoary old travesty algorithm is actually the simplest variant of one I've used for years (for a good version, check out Sound Bite, the audio travesty generator).
It works like this:

* get some raw sequence of text (or sound)
* segment it
* create a corresponding symbol that describes that segment (in this case, just use it itself, but it may get more sophisticated)
* look up or make an entry in a dictionary to get an id for that symbol
* link that symbol in a list of "next symbols" for the previous symbol , or anchor if there was no previous symbol.
* now make this symbol the current one
* if done, link the last symbol back to the anchor.

When generating:
* Put the cursor on the anchor
* output the current symbol, choose the next one randomly from the list of next symbols.
* repeat until you hit an anchor again, or you feel like stopping.

# The Future?

These symbols can be much more sophisticated, because they could be using more context than just the last words, for instance, parts of speech, the famous GLOVE database, what sentence/paragraph/story it was found in, other metrics and rankings, for instance, how often has this word already been used. Also, if we can get a more or less real grammar in a tree, there could be a choice of sentence structure thats filled out with varying amounts of variation, that is
```
                   SEN
                    |
                  v-+-v
                 NP   VP
```
could replace NPs and VPs with various variations
