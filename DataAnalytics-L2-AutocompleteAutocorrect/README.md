# Level 2, Task 5: Autocomplete and Autocorrect Analytics

## Objective
Build and evaluate next-word autocomplete and spelling autocorrect tools on a real text corpus, and compare more than one approach for each.

## Dataset
- **Source:** Project Gutenberg books via NLTK (Emma, Persuasion, Sense and Sensibility, Alice in Wonderland, Moby Dick). The text is saved in data/corpus.txt.
- **Size:** About 600,000 words (601,936 words, 38,039 sentences, 21,695 unique words)
- **Key columns:** Plain text, split into sentences and words

## Approach
1. Preprocessing: lowercase, sentence split, tokenise, stop words removed for the frequency chart only
2. Autocomplete with unigram, bigram and trigram (with back-off) models, tested on unseen sentences
3. Autocorrect with pyspellchecker and my own Levenshtein corrector, tested on 30 misspelled words plus 30 correct controls
4. Precision and recall for both tools

## Key findings
- Best autocomplete method: trigram with back-off (recall@3 0.248, top-1 accuracy 0.141), ahead of bigram (0.229) and unigram (0.104)
- Best autocorrect method: pyspellchecker, which fixed 27 of 30 misspellings against 22 for my own Levenshtein corrector

## Results
| Autocorrect method | Precision | Recall |
| --- | --- | --- |
| pyspellchecker | 0.931 | 0.900 |
| Custom Levenshtein | 0.710 | 0.733 |

## Recommendations / conclusion
More context gives better word predictions, but even the best model finds the right word in the top 3 only about 25% of the time. For autocorrect, the size and quality of the vocabulary matters as much as the distance algorithm: my corrector, trained on old fiction, misses modern words. A better version would use a larger modern corpus, use the surrounding words to choose a correction, and try a neural language model.

## How to run
1. Place the dataset file in the `data` folder.
2. Open `Arohi_L2_T5.ipynb` in Jupyter Notebook.
3. Choose Kernel, then Restart & Run All.

## Tools
Python, pandas, NLTK, pyspellchecker, matplotlib, seaborn, Jupyter Notebook
