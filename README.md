# Tweet Offensive Language Rating

A Python script that rates each tweet in a CSV file as not, mildly, moderately or highly offensive by counting how many words from a list of racial slurs it contains. It uses pandas to read the input files.

## How the rating works

1. The slur list is read from `slurs - Sheet 1.csv` (one slur per row, no header) and converted to lowercase.
2. The tweets are read from the `tweet` column of `tweets.csv`. Each tweet is converted to lowercase and every character that is not a letter or whitespace is removed.
3. Each tweet is split into words, and the script counts the words that exactly match an entry in the slur list.
4. The count sets the rating:

| Slur words found | Printed rating |
|---|---|
| 0 | Not profane |
| 1 | Mildly profane |
| 2 | Moderately profane |
| 3 or more | Highly profane |

## Files

| File | Contents |
|---|---|
| `tweets_analysis.py` | The script. Class `tweets_sentiment_analysis` loads both files, preprocesses them and prints one rating per tweet. |
| `tweets.csv` | Input tweets, one per row, in a column named `tweet`. |
| `slurs - Sheet 1.csv` | The list of racial slurs used for matching. |

## Requirements

- Python 3
- pandas (`pip install pandas`)

## How to run

From the repository folder:

```
python tweets_analysis.py
```

The script prints one rating per line, in the same order as the rows in `tweets.csv`.

To use other input files, change the two file names passed to `tweets_sentiment_analysis(...)` at the bottom of `tweets_analysis.py`, or call it from your own code:

```python
from tweets_analysis import tweets_sentiment_analysis

analysis = tweets_sentiment_analysis("my_slurs.csv", "my_tweets.csv")
analysis.analysis_all_tweets()
```

Importing the module also runs the analysis on the default files, because the call at the bottom of the script is not inside an `if __name__ == "__main__":` block.

## Limitations

- Matching is by exact whole word only. Spelling variants, plurals not in the list, and slurs joined to other words are not counted.
- Both files are loaded fully into memory.
- Results are printed, not saved to a file.
