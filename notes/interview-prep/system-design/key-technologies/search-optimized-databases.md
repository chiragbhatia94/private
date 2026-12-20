# Search Optimized Databases

These databases perform indexing, tokenization and stemming to make search queries fast & efficient.

They store inverted indices, i.e. stemmed and tokenized word to its link of docs

```json
{
  "word1": [doc1, doc2, doc3],
  "word2": [doc2, doc3, doc4],
  "word3": [doc1, doc3, doc4]
}
```

#### **Things you should know about search optimized databases**

1. **Inverted Indexes**
2. **Tokenization**: Convert piece of text into its individual words
3. **Stemming**: Stemming is the process of reducing words to their root form. This allows you to match different forms of the same word. For example, "running" and "runs" would both be reduced to "run".
4. **Fuzzy Search**: Fuzzy search is the ability to find results that are similar to a given search term. Most search optimized databases support fuzzy search out of the box as a configuration option. In short, this works by using algorithms that can tolerate slight misspellings or variations in the search term. This is achieved through techniques like edit distance calculation, which measures how many letters need to be changed, added, or removed to transform one word into another.
5. **Scaling**

Popular search database:

Elasticsearch

Postgres with GIN (good if you dont want to increase the design footprint)

Redis (not good)