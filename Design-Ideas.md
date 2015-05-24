0. Prerequisite: DB has enough words and sentence EN-JP mapping.

1. Given a string that represents an English sentence, say
"This is an example sentence to be translated to Japanese."

2. The string will be split "randomly" with several attempts, resulting into a list of character chunks. 

3. Iterate through the chunks, fetching English words and sentences that "could" be contained in teh input sentence.

4. Fetch the Japanese counter parts of teh fetched words and sentences.

5. Do some unknown crunching using input sentence, and the fetched words to get the output sentence.

Japanese to English, should work symmetrically.
However, In English words are separated by spaces, 
while in Japanese there is no separation between words.