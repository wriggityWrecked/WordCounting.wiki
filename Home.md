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

Like any API that uses authentication, you'll need a token [link](hts://apps.twitter.com/app/) in order to generate a bearer token to requests search results. See the module::method tweet_requester::obtain_bearer_token for details, where the input is specified by Twitter [link]()(https://developer.twitter.com/en/docs/basics/authentication/overview/application-only#issuing-application-only-requests).

Once the bearer token is obtained, tweet data is requested with the following parameters:
    1. Twitter Handle
    2. Start Time
    3. End Time

while also requesting for extended tweets (full tweet text) and specifying the count to the max allowed value. After making a successful request, the tweets are stored in an ordered dictionary by unix timestamp (newest to oldest) mapped to the relevant tweet text. 

### [collections.Counter](https://docs.python.org/2/library/collections.html#collections.Counter)

It's tempting to just write a for loop

  * [matplotlib](https://matplotlib.org/api/)

### [NLTK](https://www.nltk.org/)

It's on the todo list to use the NLTK library for tokenization (no more custom parsing unless it can't handle hashtags or mentions), sentiment analysis, and a library of stop words

## Twitter API

# Outline
