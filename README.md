This project uses two basic NLP techniques in Python:
regex for identifying words ending in -ing or -ed
and sentiment analysis using VADER from NLTK library.
The program analyses a short piece of text, extracts selected words and calculates an overall sentiment score.

Testing the program on a quote by Noam Chomsky produced a highly positive sentiment score of 0.9437 despite the quote  expressing a critical viewpoint. This shows a possible limitation of sentiment analysis which is lexicon-based and does not understand context and irony. The presence of words VADER associates with positive sentiment seems to outweigh the overall critical stance of the text.
