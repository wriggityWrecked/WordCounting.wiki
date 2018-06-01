# Motivation

Twitter is a widely used medium by a variety of sources: initially I wanted to characterize the platform use by interesting individuals (namely the current president of the United States). Briefly reading natural language processing articles I realized I needed to do the following:

1. Obtain relevant text to analyze (in this case tweets, but could be from anywhere)
2. Process the text by removing unnecessary punctuation, stop words, and and HTML formatting
3. Count the words in a useful context, i.e., include positive and negative word counts
4. Plot the results in an easy to view format
5. Automatically publish / blog results at a certain time interval

Below I'll outline the process for (attempting) to solve each problem. 

# Outline

## Content (Text) to analyze

I've wrote some web-scrapers in the past, but wanted to use Twitter's free search API [link](https://developer.twitter.com/en/docs/tweets/search/api-reference/get-search-tweets.html) with the Python requests library. This was pretty easy to use, especially since the output text was utf-8 JSON. 

Like any API that uses authentication, you'll need a token [link](hts://apps.twitter.com/app/) in order to generate a bearer token to requests search results. See the module::method tweet_requester::obtain_bearer_token for details, where the input is specified by Twitter [link](https://developer.twitter.com/en/docs/basics/authentication/overview/application-only#issuing-application-only-requests).

Once the bearer token is obtained, tweet data is requested with the following parameters:
    1. Twitter Handle
    2. Start Time
    3. End Time

while also requesting for extended tweets (full tweet text) and specifying the count to the max allowed value. After making a successful request, the tweets are stored in an ordered dictionary by unix timestamp (newest to oldest) mapped to the relevant tweet text. 

## Processing Text

After obtaining the text, it's time to do something with it. First, whitespace is stripped and everything is converted to lowercase. Then, because tweeters use the HTML ampersand, that is stripped out before filtering any punctuation (a punctuation filter will strip out the ampersand, leaving 'amp' as a result). Finally, after filtering punctuation we now have something to count. 

Future work: 
1. Use [NLTK's](https://www.nltk.org/) tokenizer to process text
2. Before stripping data, use NLTK's sentiment analyzer to score a tweet

## Counting and stats

It's tempting to write a for loop and count yourself, but there's always a handy library to help: [collections.Counter](https://docs.python.org/2/library/collections.html#collections.Counter). Once a tweet's text is counted, the stop words are removed by simply deleting dictionary keys if they are present. Now we have something to analyze as far as word counting is concerned and the collection methods (addition, subtraction, etc) are handy for processing text incrementally. 

In addition to counting words, positive and negative words are counted as well

Other stats generated are the following
* average time between tweets
* average words per tweet (excluding stop words)
* percentage of positive words (of total words excluding stop words)
* percentage of negative words (of total words excluding stop words)

## Data Presentation

  * [matplotlib](https://matplotlib.org/api/)


It's on the todo list to use the NLTK library for tokenization (no more custom parsing unless it can't handle hashtags or mentions), sentiment analysis, and a library of stop words


# Outline
